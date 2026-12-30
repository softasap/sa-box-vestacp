sa-sa-box-vestacp
=================

> ## ⛔ DISCONTINUED / OBSOLETE — role kept for reference only
>
> **This role is considered discontinued by the owner as of 2026-12-30.**
> It provisions VestaCP by fetching the installer from
> `vestacp.com/pub/vst-install.sh` and running it — a delivery channel and
> installer that are frozen in a pre-2022 state and cannot install VestaCP
> on any platform in the current test matrix. Do **not** use this role for
> new provisioning.
>
> ### Evidence (verified live 2026-12-30)
>
> | Question | Finding |
> |----------|---------|
> | Legacy payload | `get_url http://vestacp.com/pub/vst-install.sh` → shell it with the classic `--apache/--nginx/--mysql/...` flags, gated on `/root/.vestainstalled` |
> | vestacp.com status | Site alive (HTTP 200), but `/pub/` installers are **stale pre-revival artifacts**: wrapper header claims only *RHEL/CentOS 5–7, Debian 7–8, Ubuntu 12.04–18.04*; served `vst-install-ubuntu.sh` still installs `apache2.2-common`/`mod_rpaf`/Softaculous and has **no branch for any release ≥ 20.04**; served `vst-install-debian.sh` branches only for **Debian 8/9** and has **no GitHub-package fallback** |
> | Upstream repo | `serghey-rodin/vesta` **moved (301) to `outroll/vesta`**, not archived. Commit history: trickle 2021–2022, sporadic 2024–2025, then a **revival Jul–Oct 2026** culminating 2026-10-22 ("debian 12@13 installer", "Installer for ubuntu 20.04 and 22.04", "add alternative for ubuntu 24", Softaculous removed, php85 fixes) |
> | Package repos | `apt.vestacp.com` still serves only **focal / buster / xenial**; **noble, jammy, bookworm, trixie all 404**. The revived repo installers acknowledge this: for Ubuntu 22.04/24.04 and Debian 12+ they default `VESTA_SOURCE=github` — an explicitly "alternative"/fallback delivery, not the apt channel |
> | Ubuntu 24.04 | **FAIL** — served installer has no 24.04 handling and points apt at `apt.vestacp.com/noble/` (404) |
> | Debian 13 | **FAIL** — served installer has no release-13 branch; `apt.vestacp.com/trixie` (404) |
> | Rocky 9 | **FAIL** — wrapper routes anything non-Debian/Ubuntu to the RHEL script, whose software selection only handles `release == 7`; no el9 Vesta packages exist |
> | Alpine 3.19 | **FAIL** — wrapper has no Alpine route (falls to the RHEL script); `vestacp.com/pub` has no Alpine installer at all |
> | Viable matrix platforms | **None** — the role's actual payload path cannot install on any matrix platform |
>
> ### What a modern equivalent would look like (rewrite, not a port)
>
> Two honest options, both **new roles** rather than a resurrection of this
> one — neither has been built here:
>
> 1. **HestiaCP (recommended)** — the actively maintained community fork of
>    VestaCP: latest release **1.10.11 (2026-12-17)**, officially supporting
>    **Debian 12/13 and Ubuntu 22.04/24.04/26.04 LTS** (verified live from
>    `hst-install.sh`). A `sa-box-hestiacp` role would wrap
>    `https://raw.githubusercontent.com/hestiacp/hestiacp/main/install/hst-install.sh`
>    with the same option-to-flag mapping this role used, and would run on
>    the debian-family matrix targets (Rocky/Alpine remain unsupported by
>    the panel itself).
> 2. **Vesta revival bet** — `outroll/vesta` revived in late 2026 and its
>    repo-master installers target Ubuntu 20.04/22.04/24.04 and Debian
>    12/13, but via GitHub-hosted packages instead of the dead apt channel,
>    with changed defaults (Apache off on Debian 12+/Ubuntu 24.04, Softaculous
>    gone). That path is months old, unproven at package level, and the
>    vestacp.com delivery this role depends on has not been updated to it —
>    track `outroll/vesta` before betting a role on it.
>
> ------------------------------------------------------------------------

[![Build Status](https://travis-ci.org/softasap/sa-box-vestacp.svg?branch=master)](https://travis-ci.org/softasap/sa-box-vestacp)

Example of usage:

Simple

```YAML

     - {
         role: "sa-box-vestacp"
       }


```

Advanced

```YAML

     - {
         role: "sa-box-vestacp",
         vesta_hostname: "{{ inventory_hostname }}",
         vesta_email: "override@domain.local",
         vesta_password: "overrideme",
         option_apache: yes,
         option_nginx: yes,
         option_phpfpm: yes,
         option_vsftpd: yes,
         option_proftpd: no,
         option_named: yes,
         option_mysql: yes,
         option_postgresql: no,
         option_mongodb: no,
         option_exim: yes,
         option_dovecot: yes,
         option_clamav: yes,
         option_spamassassin: yes,
         option_iptables: yes,
         option_fail2ban: yes,
         option_softaculous: yes,
         option_quota: no,
         vesta_lang: en
       }


```



Usage with ansible galaxy workflow
----------------------------------

If you installed the `sa-box-vestacp` role using the command


`
   ansible-galaxy install softasap.sa-box-vestacp
`

the role will be available in the folder `library/softasap.sa-box-vestacp`
Please adjust the path accordingly.

```YAML

     - {
         role: "softasap.sa-box-vestacp"
       }

```




Copyright and license
---------------------

Code is dual licensed under the [BSD 3 clause] (https://opensource.org/licenses/BSD-3-Clause) and the [MIT License] (http://opensource.org/licenses/MIT). Choose the one that suits you best.

Reach us:

Subscribe for roles updates at [FB] (https://www.facebook.com/SoftAsap/)

Join gitter discussion channel at [Gitter](https://gitter.im/softasap)

Discover other roles at  http://www.softasap.com/roles/registry_generated.html

visit our blog at http://www.softasap.com/blog/archive.html 
