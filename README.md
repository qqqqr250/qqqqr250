<p align="center">
  <img src="assets/banner.png" alt="OldDeb — tiny, plain & old-hardware-friendly Linux" width="100%">
</p>

<p align="center">
  <a href="https://qqqqr250.github.io/olddeb/"><b>Website</b></a> ·
  <a href="https://github.com/qqqqr250/olddeb/releases/latest">Download</a> ·
  <a href="https://github.com/qqqqr250/olddeb">Source</a> ·
  <a href="https://github.com/qqqqr250/olddeb/discussions">Discussions</a>
</p>

---

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/qqqqr250/olddeb">OldDeb</a></h3>
      <p><b>Debian 12 CLI-first live system for old PCs, with an optional desktop.</b></p>
      <p>BIOS ISO with installer and persistence, raw disk images and rootfs
      tarballs for i386 and amd64 — all CLI first, with the deshell desktop a
      single <code>startx</code> away. Debian bookworm, kernel 6.1, dhcpcd,
      zram and earlyoom for low-RAM machines.</p>
      <p><code>Shell</code> · <code>MIT</code> · <a href="https://github.com/qqqqr250/olddeb/releases/tag/v12.2">v12.2 release</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/qqqqr250/deshell">deshell</a></h3>
      <p><b>Panel, launcher, notifications and tray for any X11 WM.</b></p>
      <p>Python 3 + GTK3, one-command install, no sudo. A small desktop shell
      for minimal window managers that would otherwise have nothing — and the
      desktop you get from <code>startx</code> in OldDeb.</p>
      <p><code>Python</code> · <code>MIT</code> · <a href="https://github.com/qqqqr250/deshell">repository</a></p>
    </td>
  </tr>
</table>

## OldDeb components

| Repository | Purpose |
|---|---|
| [olddeb-build](https://github.com/qqqqr250/olddeb-build) | live-build configuration, chroot hooks and build scripts behind the ISOs, images and tarballs |
| [olddeb-verification](https://github.com/qqqqr250/olddeb-verification) | QEMU boot, disk, persistence, desktop and Ventoy evidence, including the v12.2 images |

<sub>OldDeb is released under the [MIT License](https://opensource.org/licenses/MIT). Debian 12 LTS support ends June 2028.</sub>
