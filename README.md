# quartz

## GitHub organizations

| Organization | What it hosts |
| --- | --- |
| [quartz-system](https://github.com/quartz-system) | OS source, system tools, gem tooling, and documentation |
| [quartz-os-upstream](https://github.com/quartz-os-upstream) | Upstream source mirrors and forks |
| [quartz-os-gems](https://github.com/quartz-os-gems) | Packaging recipes for official and community gems |

Read the [developer documentation](https://docs.quartz-os.org/) or browse its
[Markdown source](https://github.com/quartz-system/quartz-docs).

The quartz operating system is built on Linux around a stable native userspace. Its
compatibility goal is to keep applications built against published and
tested interfaces running for ten years. The desktop, libc, init, and system
services ship in an atomic base. Applications can ship as AppImage-style
`.gem` files with their own Lisp configuration.

The x86-64 reference VM has a GNOME preview and a verified A/B boot and
rollback workflow on Btrfs. Weston remains available for development.
The first native ABI milestone runs the same archived executable across
two garnet-based releases. It exercises service supervision through
libquartz and quartz-core.

## Base and system tools

The quartz-owned base components and system tools live under
[quartz-system](https://github.com/quartz-system).

| Repository | Role | Status |
| --- | --- | --- |
| [quartz-system](https://github.com/quartz-system/quartz-system) | Reference OS source, image definitions, and Scheme build entry point | Reference VM |
| [quartz-deploy](https://github.com/quartz-system/quartz-deploy) | Base release staging, trial boots, and rollback | VM prototype |
| [slate](https://github.com/quartz-system/slate) | GTK installer and shared installation plan | Live VM preview |
| [quartz-contract](https://github.com/quartz-system/quartz-contract) | Published ABI specifications and conformance tests | Planned |
| [mica](https://github.com/quartz-system/quartz-libc) | Native C library, runtime, and headers | Design |
| [libquartz](https://github.com/quartz-system/libquartz) | App-facing C library for OS services | Service, session, and gem registry APIs |
| [quartz-core](https://github.com/quartz-system/quartz-core) | System policy, native services, and provider adapters | Design |
| [garnet](https://github.com/quartz-system/garnet) | Linux init and process supervisor | Design |
| [corundum](https://github.com/quartz-system/quartz-security) | Launch confinement, permission grants, and access brokering | Design |
| [quartz-cli](https://github.com/quartz-system/quartz-cli) | Scheme shell and system command entry points | Planned |
| [agate](https://github.com/quartz-system/agate) | Native core utilities in one package | Design |

The installable subsystem projects are
[Wine](https://github.com/quartz-system/wine-subsystem),
[Proton](https://github.com/quartz-system/proton-subsystem),
[Waydroid](https://github.com/quartz-system/waydroid-subsystem), and
[Bash](https://github.com/quartz-system/bash-subsystem). Each owns its
quartz integration. The system manager installs subsystem releases and
registers them for launch. Images may ship selected versions preinstalled.

Start with the build instructions in `quartz-system` and the Btrfs VM
guide in `quartz-deploy`. Each component lives in its own repository.
The reference system assembles pinned component revisions into an image.

## Upstream sources

[quartz-os-upstream](https://github.com/quartz-os-upstream) hosts source
mirrors including [GNOME Shell](https://github.com/quartz-os-upstream/gnome-shell),
[Mutter](https://github.com/quartz-os-upstream/mutter),
[TinyScheme](https://github.com/quartz-os-upstream/tinyscheme), and
[GCC](https://github.com/quartz-os-upstream/gcc). The reference build
pins upstream revisions and keeps its patch series in quartz-system.

## Gem distribution

[quartz-os-gems](https://github.com/quartz-os-gems) is the home for
packaging recipes for official and community gems. [gem](https://github.com/quartz-system/gem)
owns the bundle format and client. [vein](https://github.com/quartz-system/vein)
serves the [lode catalog](https://nightash.net/quartz/gems/index.json).
The GNOME preview includes offline app provisioning. GCC is an optional
gem, and Slate opens as a gem in the installer session.

Keep `main` on the desktop forks in sync with upstream using GitHub's
**Sync fork** action. Put quartz changes on separate branches and pin a
tested Shell and Mutter pair in the reference image.

[An Open Letter on Linux Compatibility](https://parallel-minds0.github.io/An-Open-Letter-on-Linux-Compatibility/)
