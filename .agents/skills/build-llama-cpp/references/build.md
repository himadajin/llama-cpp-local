# Build options

See the [README](../../../../README.md#checkout-and-build) for prerequisites and the default build.

## Build parallelism

To limit build parallelism, run `CMAKE_BUILD_PARALLEL_LEVEL=4 task release:build`.

## AMD GPU build on Linux

Install the [ROCm SDK](https://github.com/ROCm/TheRock/blob/main/RELEASES.md#installing-multi-arch-tarballs) for your GPU, including the HIP compiler, hipBLAS, and rocBLAS. On WSL2, start from a shell with working [ROCDXG support](https://rocm.docs.amd.com/projects/rocm-cli/en/latest/install/wsl.html).
Task uses `ROCM_PATH` when set, then `local/rocm` if it exists, then `/opt/rocm`.
For a project-local SDK extracted to `local/rocm-10.2.0/`, create the link once:

```sh
ln -s rocm-10.2.0 local/rocm
```

The commands below target the Radeon RX 9070 XT (`gfx1201`). Use the architecture of your GPU if it differs.

```sh
task release:hip GPU_TARGETS=gfx1201
task server:list-devices BACKEND=hip
task server:lfm25-jp BACKEND=hip
```

HIP artifacts go to `build-linux-hip/`. Pass `BACKEND=hip` to the build, clean, and server tasks to select them. Run `release:hip` again after switching SDKs so the build and server tasks use the same SDK.

To isolate a HIP build, use the separate configure and build tasks with the same `BUILD_DIR`. `release:hip` always writes to `build-linux-hip/`. For the RX 9070 XT, run:

```sh
build_dir=$(mktemp -d)
task release:configure BACKEND=hip GPU_TARGETS=gfx1201 BUILD_DIR="$build_dir"
task release:build BACKEND=hip BUILD_DIR="$build_dir"
task server:list-devices BACKEND=hip BUILD_DIR="$build_dir"
```
