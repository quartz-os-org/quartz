# quartz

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

| Repository | Role | Status |
| --- | --- | --- |
| [quartz-system](https://github.com/quartz-os-org/quartz-system) | Reference OS source, image definitions, and Scheme build entry point | Reference VM |
| [quartz-deploy](https://github.com/quartz-os-org/quartz-deploy) | Base release staging, trial boots, and rollback | VM prototype |
| [slate](https://github.com/quartz-os-org/slate) | GTK installer and shared installation plan | Live VM preview |
| [quartz-contract](https://github.com/quartz-os-org/quartz-contract) | Published ABI specifications and conformance tests | Planned |
| [mica](https://github.com/quartz-os-org/quartz-libc) | Native C library, runtime, and headers | Design |
| [libquartz](https://github.com/quartz-os-org/libquartz) | App-facing C library for OS services | Service, session, and gem registry APIs |
| [quartz-core](https://github.com/quartz-os-org/quartz-core) | System policy, native services, and provider adapters | Design |
| [garnet](https://github.com/quartz-os-org/garnet) | Linux init and process supervisor | Design |
| [corundum](https://github.com/quartz-os-org/quartz-security) | Launch confinement, permission grants, and access brokering | Design |
| [gem](https://github.com/quartz-os-org/gem) | Bundle format, Lisp application metadata, and installation | Local install and signed remote preview |
| [vein](https://github.com/quartz-os-org/vein) | Read-only gem repository service | [Signed catalog](https://nightash.net/quartz/gems/index.json) |
| [quartz-cli](https://github.com/quartz-os-org/quartz-cli) | Scheme shell and system command entry points | Planned |
| [tinyscheme](https://github.com/quartz-os-org/tinyscheme) | Interpreter selected for the native quartz shell | Upstream mirror |
| [agate](https://github.com/quartz-os-org/agate) | Native core utilities in one package | Design |
| [gnome-shell](https://github.com/quartz-os-org/gnome-shell) | Reference desktop shell | Upstream fork |
| [mutter](https://github.com/quartz-os-org/mutter) | Reference desktop compositor | Upstream fork |

The installable subsystem projects are
[Wine](https://github.com/quartz-os-org/wine-subsystem),
[Proton](https://github.com/quartz-os-org/proton-subsystem),
[Waydroid](https://github.com/quartz-os-org/waydroid-subsystem), and
[Bash](https://github.com/quartz-os-org/bash-subsystem). Each owns its
quartz integration. The system manager installs subsystem releases and
registers them for launch. Images may ship selected versions preinstalled.

Start with the build instructions in `quartz-system` and the Btrfs VM
guide in `quartz-deploy`. Each component lives in its own repository.
The reference system assembles pinned component revisions into an image.

The GNOME preview includes offline app provisioning. Console and Files are
available from vein. The [GCC preview](https://github.com/quartz-os-org/gcc)
is available as an optional gem. Slate opens from a gem in the live GNOME
session. The physical disk installer, remaining core GNOME app gems, and
installable GNOME ISO are in development.

Keep `main` on the desktop forks in sync with upstream using GitHub's
**Sync fork** action. Put quartz changes on separate branches and pin a
tested Shell and Mutter pair in the reference image.

[An Open Letter on Linux Compatibility](https://parallel-minds0.github.io/An-Open-Letter-on-Linux-Compatibility/)
