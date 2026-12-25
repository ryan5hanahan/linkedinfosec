---
title: Crosscut Linux: a security workstation built on Fedora
date: 2026-12-24
summary: I've published the source for Crosscut, a Fedora-based security workstation with a reviewed tool catalog, a reproducible build, and a desktop that boots with nothing listening on the network.
linkedin: I've published the source for Crosscut Linux, a Fedora-based security workstation. A reviewed catalog of 919 tools, a reproducible build, and an appliance that boots with zero network listeners. Here's what's in it and what isn't finished yet.
---

I've published the source for [Crosscut](https://github.com/ryan5hanahan/Crosscut), a security workstation distribution built on Fedora 45. It covers the same ground as Kali, built the Fedora way: RPM packages, dnf, systemd, and a build you can reproduce from a clean clone.

This is an early release from a solo maintainer. The repository is public under the MIT license. There are no prebuilt images to download yet, so today you build it yourself. I'd rather say that up front than have you go looking for an ISO.

## Why build another one

I love Debian. But I've become used to working with RHEL products, and Fedora is a solid basis for a desktop. I wanted a security distribution along the lines of Kali, Slingshot, or Parrot, with an RPM ecosystem underneath it. Maybe that's petty. Maybe it's picky.

I also wanted greater control over my tools, and I wanted to be able to reproduce the whole thing at will. And I wanted to include some labs and tools that aren't as common in other distributions.

## What's in the repository

**A reviewed tool catalog.** One file, `tools.tsv`, lists 919 tools. It is generated from pinned copies of the Kali, Parrot, ProjectDiscovery, SANS, and Fedora Security Lab tool lists, and the build fails if any entry is inconsistent. Each tool is either shipped from Fedora's own packages, built from source, fetched with consent because its license forbids redistribution, or deliberately skipped. About 390 are installed in the appliance today.

**Packages.** Seven configuration and branding RPMs, plus 84 tools built from source so far, built natively for both aarch64 and x86_64.

**Image builders.** Scripts that produce an aarch64 Xfce disk appliance for UTM or QEMU, and an x86_64 live ISO.

**Three small tools that ship in the image:**

- `crosscut-extras` installs licensed tools such as Burp Suite, Nessus, and Maltego on request. It shows you the vendor and license, asks for typed consent, and verifies a pinned checksum or signing key before anything runs. If verification fails, it stops.
- `crosscut-lab` starts a deliberately vulnerable practice target, OWASP Juice Shop or DVWA, in a rootless container.
- `crosscut-stack` stands up Timesketch, Wazuh, or Elastic on demand for incident response work, and tears it down when you're finished.

## Quiet by default

The booted appliance has zero listeners on any non-loopback interface. SSH is off. The firewall drops inbound traffic by default. About 45 server daemons that arrive as dependencies of the tools are masked, so they stay installed but cannot start until you ask for them.

Masking turned out to matter. Disabling those services was not enough, because packages ship their own defaults and some of them won. I found that out by booting the image and watching an IPsec daemon come up listening anyway.

Crash reporting, usage counting, connectivity pings, and browser telemetry are turned off as well. A security workstation should not phone home.

## What isn't done

- **SELinux is off in the appliance.** The build environment I have can't label the filesystem, and an unlabeled image won't boot enforcing. Fixing this needs a different builder. It is the largest gap and the first thing I'd want closed before recommending this for sensitive work.
- **No signed releases.** Packages and images from a local build are unsigned. Signing comes with the first proper release.
- **The long tail.** Roughly 450 catalogued tools still need packaging.
- **The live ISO** needs its network posture re-verified after the next rebuild.

The [README](https://github.com/ryan5hanahan/Crosscut#readme) goes through each design decision and the reason behind it, including the ones that only became clear after something failed to boot.

## If you want to try it

You need an Apple Silicon Mac with podman, or an Intel machine with Docker, and some patience for the first build. The quick start is in the repository. The default login is `crosscut` / `crosscut`. Change it on first boot.

Issues and corrections are welcome on [GitHub](https://github.com/ryan5hanahan/Crosscut/issues).
