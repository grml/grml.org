+++
title = 'Release Notes: Grml 2026.12 - codename Farbspeckdrum'

[params]
release_version = '2026.12'
release_packages_date = 2026-12-10
download_page = 'download'
kernel_version = '7.3.6'
+++

<a href="/screenshots/"><img align="right" style="margin-left: 20px; border: 0" src="/screenshots/grml_2026.12.jpg" alt="*" /></a>

[Download Now]({{< indirect_ref download_page >}})

### About

Grml is a Debian-based live system focusing on the needs of system administrators.
The {{< param release_version >}} release provides fresh software packages from Debian testing/forky.
As usual it also incorporates up to date hardware support and fixes known bugs from previous Grml releases.

About [the codename]({{< ref "faq#releasename" >}}).

### Important changes

* This release is based on Debian testing/forky as of December 2026.
* [tmux](https://github.com/tmux/tmux/) replaced GNU Screen on the Linux Console terminals `tty2-4`. The status lines look slightly different from our GNU Screen configuration, but you should feel right at home.

### New and removed features

* [cloud-init](https://cloud-init.io/) is included and enabled by default. In discoverable Cloud environments, `cloud-init` will run and apply the Cloud-provided configuration on boot. This is known to work at least on Proxmox VE and libvirt hosts. Feedback is very welcome.
* New software since the Grml 2026.09 release is included.

Further noteworthy changes are:

#### [grml-live](https://github.com/grml/grml-live/) - build system for creating Grml (based) Linux live systems:

* The previously separate sources packages `grml-network` and `grml-quickconfig` were merged into the grml-live configuration space, allowing for easier customization.
* The `testcd` boot option was repaired.
* GNU GRUB configuration was [improved](https://bugs.debian.org/1152061) to fix boot from `grml-rescueboot`.
* APT sources now specify the exact timestamp in the `snapshot.debian.org` URLs, fixing [grml#290](https://github.com/grml/grml/issues/290).
* `/etc/os-release` now identifies Grml as "Grml Live Linux" instead of Debian
* Fixed the `vnc` boot option, which was broken since 2025.12

Detailed changes: [grml-live from d37c392 to v0.58.0](https://github.com/grml/grml-live/compare/d37c392310b4760fe848a9739089ee4949598298..v0.58.0)

### Bits & bolts

* Linux kernel **{{< param kernel_version >}}**
* `grml-terminalserver` too switched from syslinux to GNU GRUB for booting
* Fixed [17 issues](https://github.com/search?q=org%3Agrml+closed%3A2026-09-03..2026-12-10+reason%3Acompleted&type=issues&ref=advsearch) and merged [94 PRs](https://github.com/search?q=org%3Agrml+closed%3A2026-09-03..2026-12-10&type=pullrequests&ref=advsearch).

### Packages

Software Packages are taken from Debian testing/forky, as of {{< format_date_long release_packages_date >}}. Full package lists with versions are available in the [Debian section](/files/#debian).

Grml software is also available directly from their GitHub release pages, for example [grml2usb](https://github.com/grml/grml2usb/releases).

The following packages have been added (excluding e.g. `lib*`, `fonts*`, `*-{base,bin,common,core,data}`, `{gcc,cpp}-*`, `perl*`, `python*`, `ruby*` and kernel image):

* `clustershell`: a distributed shell. Thanks to Martin Karresand for the suggestion via email.
* [iotop-c](https://tracker.debian.org/pkg/iotop-c) as a replacement for [iotop](https://tracker.debian.org/news/1831258/iotop-removed-from-testing/). Possibly also faster to start up from the Live image.
* `gsettings-desktop-schemas`, `user-session-migration`: dependency of gtk3 (firefox, usbview, etc.)

The following packages have been removed/replaced (excluding `lib*`, `fonts*`, `*-{base,bin,common,core,data}`, `{gcc,cpp}-*`, `perl*`, `python*`, `ruby*` and kernel image):

* `restic`: [removed from Debian testing](https://tracker.debian.org/news/1821922/restic-removed-from-testing/)
* `pxelinux`, `syslinux`, `syslinux-utils`: previously were used by grml-terminalserver, which now uses GRUB to boot
* `tmate`: removed as the tmate servers have been shut down

### Known issues

Please visit the [known bugs](/bugs/known/) web page.

### Download Grml {{< param release_version >}}

Grml {{< param release_version >}} can be downloaded from [the download page]({{< indirect_ref download_page >}}).

In 2026.04 ISOLINUX was replaced with GRUB 2 for BIOS boot.
When using `grml2usb` to install Grml to USB media, make sure to use at least version 0.20.14.

### Feedback

Your comments, bug reports, patches, and suggestions will help fixing bugs and improving future releases.
If you find a problem with the release, please check [the known bugs list](/bugs/known/) and report problems using information on [grml.org/bugs/](/bugs/).
We also welcome feature requests and any kind of constructive feedback.
If you want to reach out to the Grml team, please visit our [contact webpage](/contact/).

The next stable Grml release is scheduled in the first half of 2027.

The Grml team is available also for **commercial support and services**.
If you are interested in our consulting services, need a special feature in Grml or a custom branded Grml version with your company logo, please reach out to business (at) grml.org

### Thanks
{{< anchor thanks >}}

Many thanks in this release go to (alphabetically)

[Antoine Beaupré](https://github.com/anarcat),
[Christopher Bock](https://github.com/crpb),
[Dr. András Korn](https://github.com/akorn),
Holger Wansing,
Martin Karresand,
[Sora de Sousa Pereira](https://github.com/HeySora),
and
[Tom Hoover](https://github.com/tomhoover),
for their contributions. ❤️

Once again [netcup](https://www.netcup.com/) contributed financially, this time specifically to this release. Thank you, [netcup](https://www.netcup.com/) ❤️

We also want to thank our [individual sponsors](https://github.com/sponsors/grml) donating through GitHub.
If you like what we are doing, please join in!

No new sponsors joined in for this release.

Thanks to everyone who contributed to Grml and this release, stay healthy and happy Grml-ing! ❤️🧡💛💚💙💜

### More Information

You can find out more about Grml on [our website](/), [IRC channel](/contact/#irc), and the [wiki](https://github.com/grml/grml/wiki).

To sign up for future Grml announcements, please subscribe to [Grml's announcement list](http://ml.grml.org/postorius/lists/grml-announce.ml.grml.org) or follow our [blog](https://blog.grml.org/).
