<p align="center">
  <a href="https://www.chromasurf.com/open-source"><img src="assets/nerves_container-icon.svg" width="112" height="112" alt="nerves_container"></a>
</p>

# nerves_container

Project site: [chromasurf.com/open-source](https://www.chromasurf.com/open-source)

> [!NOTE]
> **Built into Nerves since v1.15.0.** As of
> [Nerves v1.15.0](https://github.com/nerves-project/nerves/releases/tag/v1.15.0),
> Apple's `container` CLI is supported out of the box on macOS and selected automatically when available. On Nerves ≥ 1.15.0, you do not need this library.
>
> We keep `nerves_container` available for older Nerves versions. It is tested on macOS 26 and macOS 15.7 (on macOS 15, see the networking note below).

`nerves_container` is a Nerves build runner that uses [Apple's `container` CLI](https://github.com/apple/container) instead of Docker to build Nerves systems on macOS. It mirrors Nerves' stock `Nerves.Artifact.BuildRunners.Docker` – same build steps, same mounts, and the official `ghcr.io/nerves-project/nerves_system_br` image – while running each step in a native arm64 Linux VM managed by Apple's container tooling, without Docker Desktop.

## Usage

Add the dependency and select the runner in your Nerves system's `mix.exs` on macOS only, so Linux build servers, CI, and Windows keep the default Nerves runner untouched:

```elixir
# mix.exs
defp nerves_package do
  [
    type: :system,
    build_runner: if(match?({:unix, :darwin}, :os.type()), do: NervesContainer.BuildRunner),
    # ...
  ]
end

defp deps do
  [
    {:nerves_container, github: "chromasurf/nerves_container", runtime: false},
    # ...
  ]
end
```

On macOS, `NervesContainer.BuildRunner.available?/0` performs the remaining host checks at runtime: Apple Silicon machines with the `container` CLI build with Apple containers, while Intel Macs or Macs without the CLI fall back to `Docker`. Only the OS check lives in `mix.exs`, because project configuration is evaluated before dependency code can be loaded.

Build as usual:

```bash
mix deps.get
mix compile              # full Buildroot build inside the container
mix nerves.artifact      # package the artifact (lands in ~/.nerves/dl)
mix nerves.system.shell  # interactive shell, e.g. for make menuconfig
mix nerves.clean <app>   # delete build volumes and cached artifact
```

The container system service starts automatically if it is not already running.

## Requirements

- Apple Silicon Mac
- Nerves **< 1.15.0** (on Nerves ≥ 1.15.0, Apple container support is built in)
- [`container`](https://github.com/apple/container) ≥ 1.0.0 (`brew install container`; tested on macOS 26 and macOS 15.7)
- `nerves_system_br` ≥ 1.28.0 in the system being built
- Matching host and target Erlang/OTP major versions (standard Nerves requirement; for example, `nerves_system_br` 1.34.0 targets OTP 29)

## Resources

Each `container run` boots its own VM. Because Apple's defaults (4 CPUs and 1 GB RAM) are too small for Buildroot, this runner allocates all host cores and half of host RAM (minimum 8G) by default, with the build directory stored in a sparse 128G EXT4 volume. Override these defaults in `build_runner_config`:

```elixir
build_runner_config: [
  cpus: 8,
  memory: "24G",     # or :host to allocate all host RAM (e.g. WebKit builds)
  volume_size: "256G",
  # custom image, same shape as the Docker runner's :docker key
  container: {"Containerfile", "my_system:0.1.0"}
]
```

Virtualization.framework only faults memory pages in as the VM actually uses them, so setting a high memory ceiling carries little overhead.

You can also override these settings via environment variables, which take precedence over `build_runner_config`: `NERVES_CONTAINER_CPUS`, `NERVES_CONTAINER_MEMORY`, and `NERVES_CONTAINER_VOLUME_SIZE`.

An existing `docker: {...}` key from the stock Docker runner is honoured as an image fallback, so cross-platform systems do not need to declare the same image twice. When both are set, `container:` takes precedence.

## How it works

The default build image is `ghcr.io/nerves-project/nerves_system_br:<version>`, with the version taken from the system's `nerves_system_br` dependency. It is multi-arch, pulls automatically on first use, and runs natively as arm64 on Apple Silicon. You can override it via `build_runner_config` as shown above.

Like the Docker build runner, a build runs four sequential containers sharing a named volume (`<app>-<id>`, with the ID stored in `ARTIFACT_DIR/.container_id`):

1. `create-build.sh <defconfig> /home/nerves/project`
2. `make [make_args]`
3. `make system NERVES_ARTIFACT_NAME=<name>`
4. `cp <name>.tar.gz /nerves/dl/` (writes the artifact back to the host via the bind-mounted download cache)

Differences from the Docker runner are dictated by `apple/container` behaviour:

- **Platform volume:** GNU tar cannot create symlinks over `apple/container`'s virtiofs ([apple/container#1209](https://github.com/apple/container/issues/1209)), and `create-build.sh` extracts the symlink-heavy Buildroot tarball into `/nerves/env/platform`. That path therefore uses a second named EXT4 volume (`<app>-<id>-platform`). The host `nerves_system_br` sources are bind-mounted read-only at `/nerves/env/platform-src` and rsynced into the volume before each build, preserving the extracted `buildroot*` tree.
- **Volume ownership:** Fresh EXT4 volumes are root-owned because Apple's container runtime does not copy mount-point ownership from the image like Docker does. A short root prep step chowns both volumes to the image's `nerves` user and removes `lost+found`.
- **Explicit resources:** `--cpus` and `--memory` are always passed explicitly.
- **Readable logs:** VM boot progress is suppressed with `--progress none` to keep `build.log` clean.

## Stopping and inspecting

Build containers are ephemeral (`--rm`): one VM per build step, removed when the step finishes. The only long-lived component is the container system service (`apiserver` and network helper via `launchd`), which the runner starts on demand:

```bash
container system status   # check whether the service is running
container system stop     # stop it; the runner restarts it when needed
```

If you abort a build with Ctrl-C, the active build VM may stay running:

```bash
container list            # list leftover build containers
container stop <id>       # stop one
```

Disk usage lives in the named volumes. Run `mix nerves.clean <app>` in the system project to delete the build volumes and artifact cache, or manage them directly with `container volume list` and `container volume delete <name>`. Leftover containers lock their volumes, so remove them first with `container list --all` and `container delete <id>`.

Known build failures – such as a volume locked by a leftover container, a full disk, missing container networking, a stopped service, or an OOM-killed compiler – print a hint below the error.

## macOS 15 networking

On macOS 15, the network helper assumes the container subnet is `192.168.64.0/24` instead of querying vmnet (the `allocationOnly` code path; macOS 26 handles this properly). If your Mac's shared vmnet network uses a different subnet – check `ifconfig bridge100` – containers end up on the wrong subnet with no network access.

Point the helper at the actual subnet and recreate the default network (no `sudo` required):

```bash
container system stop
printf '[network]\nsubnet = "<bridge100-subnet>/24"\n' >> ~/.config/container/config.toml
rm -rf ~/Library/Application\ Support/com.apple.container/networks/default
container system start
```

Container IPs then share that subnet with other vmnet VMs (such as UTM). Because the rotating allocator can occasionally assign an IP already held by another VM, avoid running container builds concurrently with VMs on low IPs.

## Troubleshooting

- **Build OOM-killed:** Raise `memory:` (WebKit systems typically need 16G or more). Buildroot resumes where it stopped when you run `mix compile` again.
- **`Major version mismatch between host and target Erlang/OTP`:** Standard Nerves check unrelated to this runner. Switch your host OTP version (for example, `mise use erlang@29 elixir@1.20-otp-29`).
- **`ERROR: Elixir/Mix is required to generate fwup.conf`:** The official build image includes Erlang but not Elixir. Generate `fwup.conf` on the host with `mix generate_fwup_conf` and commit it, as the Chromasurf systems do.
- **Reclaiming disk space or leftover VMs:** See *Stopping and inspecting* above.

## License

`nerves_container` is released under the Apache-2.0 license.
