# Session finding: tmpfs-backed PVC lifecycle

## Context

Reviewed commit `63f29f07d6` (`fix(kube): preserve memory emptyDir data`),
PR https://github.com/podman-container-tools/podman/pull/29754, and issues
#29555 and #29670.

The commit keeps memory-backed emptyDir volumes mounted by attaching them to
the infra container. This preserves their contents across the cleanup of a
one-shot init container before application containers start.

## Finding to review

A Kubernetes PVC referencing a Podman named volume configured with
`type=tmpfs` could encounter the same data-loss mechanism. The current fix
selects `KubeVolumeTypeEmptyDirTmpfs`; it does not add an infra-container
reference for PVCs backed by named tmpfs volumes.

Potential sequence:

1. An init container acquires the only backing-volume mount reference.
2. It writes data to the tmpfs.
3. Init-container cleanup releases the last reference, unmounting the tmpfs.
4. An application container acquires a new reference and mounts a fresh,
   empty tmpfs at the same volume path.

Reproduced on 2026-09-16 with the current fix; see verification below.
Whether this should be treated as a kube-play bug or expected named-tmpfs-volume
behavior still needs review.

## Important distinctions

- `Volume.mount()` and `Volume.unmount()` manage the backing volume mount,
  not the bind mount into the container's mount namespace.
- `MountCount` counts requests to keep that backing mount available. It is
  not a kernel bind-mount count and can include non-container callers.
- Ordinary disk-backed emptyDir volumes need no backing mount. Their mount
  and unmount methods are no-ops, and the directory contents remain until
  volume removal.
- A PVC references a named volume; it does not guarantee persistent storage.
- If a named volume bind-mounts a directory on an externally mounted tmpfs,
  libpod manages its own attachment, not the original external tmpfs mount.
  This differs from a named volume configured with `type=tmpfs`, for which
  libpod creates and unmounts the backing tmpfs itself.

## Code references

- `pkg/domain/infra/abi/play.go`: current infra-container attachment for
  `KubeVolumeTypeEmptyDirTmpfs`.
- `pkg/specgen/generate/kube/volume.go`: PVC-to-named-volume mapping.
- `pkg/specgen/generate/kube/kube.go`: named-volume versus memory-emptyDir
  container attachment generation.
- `libpod/volume_internal.go`: `needsMount()` and reboot state reset.
- `libpod/volume_internal_common.go`: backing mount reference counting;
  mount on transition from zero and unmount on transition to zero.
- `libpod/container_internal.go`: acquisition and release of named-volume
  references during container storage preparation and cleanup.
- `libpod/runtime_volume_common.go`: independent volume backing directory
  creation and forced unmount during volume removal.

## Follow-up

The rootless reproduction is complete. Rootful behavior remains untested.
The observed missing file agrees with the zero-reference unmount code path;
the integration test asserts filesystem type and data visibility rather than
recording the internal counter transitions.

If broader lifetime semantics are desired, consider an explicit policy that
keeps the backing tmpfs mounted until volume removal. That would require
handling mount state/reference accounting, failed setup, cleanup, and reboot
recovery; merely skipping unmount at zero is insufficient because the next
mount currently treats zero as meaning unmounted.

Related lifecycle proposal:
https://github.com/podman-container-tools/podman/issues/24930#issuecomment-2596251116

## Verification: 2026-09-16

Added a table-driven integration test beside the memory-backed emptyDir tests
in `test/e2e/play_kube_test.go`: `with PVC volume shared from init container`.
It precreates a named volume, references it through a PVC in the pod YAML,
and checks that the application can read the file written by a one-shot init
container. Entries cover disk backing and `--opt type=tmpfs` backing. The
successful path also checks that pod removal leaves the PVC volume intact,
then explicitly removes it. Suite cleanup handles failures.

Built Podman with `make podman`; the tested binary reports
`63f29f07d6c9c96e4be2d818b6cd04f471cd2b71-dirty`.

```bash
OCI_RUNTIME=/usr/local/bin/crun make localintegration \
  FOCUS_FILE=play_kube_test.go \
  FOCUS='with (PVC volume shared from init container|memory backed emptyDir volume shared from init container)' \
  GINKGO_PARALLEL=n GINKGO_FLAKE_ATTEMPTS=0
```

Rootless results: **2 passed, 1 failed**.

- Memory-backed emptyDir init-to-app control: PASS.
- Disk-backed PVC init-to-app control: PASS.
- Tmpfs-backed PVC init-to-app regression: FAIL. `kube play` succeeds,
  application `stat -f -c %T /test-pvc` reports `tmpfs`, but reading
  `/test-pvc/file` fails with `No such file or directory`.

Log: `/tmp/podman-pvc-integration-current.log` (temporary local artifact).
The default `/usr/bin/crun` rejected the OCI version during an earlier attempt;
that attempt did not test data preservation. Use `/usr/local/bin/crun` here.

Code explanation: `VolumeFromPersistentVolumeClaim()` returns
`KubeVolumeTypeNamed`, whereas the current infra-holder loop in `play.go`
selects only `KubeVolumeTypeEmptyDirTmpfs`. Thus the PVC volume has no infra
reference to retain its backing mount across init cleanup.

The new regression asserts preservation and is deliberately left failing
against the current implementation. No production behavior was changed.
Formatting and `git diff --check` pass; full PR validation was not run.

## Pod stop/start verification: 2026-09-16

Added `memory backed emptyDir init data after pod stop and start` beside the
existing tests, with default and image-backed infra entries. Both verify the
init-written file before stopping, confirm that the one-shot init container
has been removed, stop/start the same pod, check the filesystem is still tmpfs,
and confirm the init container remains absent. Pod removal also removes the
anonymous volume.

Observed rootless behavior with the current fix:

- Default infra (`infra_image=""`): the file and its original contents survive.
- Image-backed infra (`infra_image=INFRA_IMAGE` in the test): the file is gone
  and the removed init container does not recreate it.

This corrects the earlier conversational claim that pod stop necessarily
unmounts this tmpfs. The default infra container uses `createInitRootfs()`
(`libpod/container_internal_common.go`), which sets `config.Rootfs`.
`cleanupStorage()` (`libpod/container_internal.go`) returns early for a
nonempty `config.Rootfs`, before the named-volume unmount loop. Consequently,
that path does not release the infra volume reference. The image-backed infra
container follows the normal named-volume cleanup path.

The tests characterize current behavior, including data loss for image-backed
infra; they do not endorse data loss as the desired contract. The surviving
reference on the default-rootfs path also merits separate accounting review.

```bash
OCI_RUNTIME=/usr/local/bin/crun make localintegration \
  FOCUS_FILE=play_kube_test.go \
  FOCUS='(memory backed emptyDir init data after pod stop and start|with memory backed emptyDir volume shared from init container)' \
  GINKGO_PARALLEL=n GINKGO_FLAKE_ATTEMPTS=0
```

Result: **3 passed, 0 failed** (both stop/start entries plus the existing
init-to-app emptyDir control). Log: `/tmp/podman-emptydir-stop-start.log`.
The separate tmpfs-PVC regression remains failing as recorded above.
Rootful and remote runs were not performed. Formatting and diff checks pass.
