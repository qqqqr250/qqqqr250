<p align="center">
  <img src="assets/banner.png" alt="MOTH OS — tiny, plain & old-hardware-friendly Linux" width="100%">
</p>

<p align="center">
  <a href="[https://qqqqr250.github.io/moth-os/](http://moth.nl0.net/)"><b>Website</b></a> ·
  <a href="https://github.com/qqqqr250/moth-os/releases/latest">Download</a> ·
  <a href="https://github.com/qqqqr250/moth-os">Source</a> ·
  <a href="https://github.com/qqqqr250/moth-os/discussions">Discussions</a>
</p>

---

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/qqqqr250/moth-os">MOTH OS</a></h3>
      <p><b>Debian 12 CLI-first live system for old PCs, with an optional desktop.</b></p>
      <p>BIOS ISO with installer and persistence, raw disk images and rootfs
      tarballs for i386 and amd64 — all CLI first, with the deshell desktop a
      single <code>startx</code> away. Debian bookworm, kernel 6.1, dhcpcd,
      zram and earlyoom for low-RAM machines. MOTH OS 13 continues the OldDeb
      12 line with a new look, the <code>mothctl</code> control center,
      Dim / Low-Power mode and a glow command palette.</p>
      <p><code>Shell</code> · <code>MIT</code> · <a href="https://github.com/qqqqr250/moth-os/releases/latest">v13.0.0 release</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/qqqqr250/deshell">deshell</a></h3>
      <p><b>Panel, launcher, notifications and tray for any X11 WM.</b></p>
      <p>Python 3 + GTK3, one-command install, no sudo. A small desktop shell
      for minimal window managers that would otherwise have nothing — and the
      desktop you get from <code>startx</code> in MOTH OS.</p>
      <p><code>Python</code> · <code>MIT</code> · <a href="https://github.com/qqqqr250/deshell">repository</a></p>
    </td>
  </tr>
</table>

## MOTH OS components

| Repository | Purpose |
|---|---|
| [moth-os](https://github.com/qqqqr250/moth-os) | releases, documentation and the MOTH OS website |
| [moth-os-build](https://github.com/qqqqr250/moth-os-build) | live-build configuration, chroot hooks and build scripts behind the ISOs, images and tarballs |
| [moth-verification](https://github.com/qqqqr250/moth-verification) | QEMU boot, disk, persistence, desktop and Ventoy evidence, including the v12.x and v13.0.0 images |
| [olddeb](https://github.com/qqqqr250/olddeb) | legacy URL mirror keeping the old apt repository and website URL reachable for OldDeb 12 systems |

<sub>MOTH OS is released under the <a href="https://opensource.org/licenses/MIT">MIT License</a>. Debian 12 LTS support ends June 2028.</sub>
