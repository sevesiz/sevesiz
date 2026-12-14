<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Advisory: Side effects may include remote code execution." width="100%">
</picture>

# hey, I'm Sihyeon Park

I run sevesiz, my own small company, and it's my handle too.

I make things, then try to break them. Mostly web apps and
Windows desktop stuff. The rest of the time I'm reading other
people's code, looking for the one line that lets me log in
as admin.

- building: full-stack web, native Windows apps, small dev tools
- breaking: pentesting (web, API, mobile), code review, bug bounties
- messing around: ML experiments that may or may not work

### Disclosures

| project | severity | cvss | advisory |
|:--|:--|:--|:--|
| **Mercurius**<br>unauthenticated RCE when `jit` is enabled | <img src="assets/sev/critical.png" height="22" alt="Critical"> | 9.8 | [GHSA-f28r-xfwq-677h](https://github.com/mercurius-js/mercurius/security/advisories/GHSA-f28r-xfwq-677h) |
| **Budibase**<br>host code execution via templated email subjects | <img src="assets/sev/critical.png" height="22" alt="Critical"> | 9.0 | [GHSA-j922-9xgc-6rpq](https://github.com/Budibase/budibase/security/advisories/GHSA-j922-9xgc-6rpq) |
| **fail2ban**<br>ReDoS in an unreleased filter regex | <img src="assets/sev/low.png" height="22" alt="Low"> | | [GHSA-wmr3-vx6j-2mwx](https://github.com/fail2ban/fail2ban/security/advisories/GHSA-wmr3-vx6j-2mwx) |

<sub>CVSS as listed in each advisory.</sub>

### Upstream

| project | type | ref |
|:--|:--|:--|
| **Fastify**<br>keep route contexts on a single hidden class so per-request reads stay fast | `perf` | [#7356](https://github.com/fastify/fastify/pull/7356) |
| **Fastify**<br>`request.url` isn't the route you hit (`/%61dmin` → `/admin`), so don't gate auth on it | `docs` | [#7338](https://github.com/fastify/fastify/pull/7338) |
| **Linux kernel**<br>small fix in NC-SI | `fix` | [c37dc36](https://git.kernel.org/netdev/net/c/c37dc36c4bfb) |

Also tied 5th of 495 at a Korean bug bounty contest (2026 Dongnam Bug Bounty).

Found a bug in something I made? [Tell me](mailto:security@7xz.dev). I'll honestly be
more excited than annoyed.

<br>

<sub>
<a href="https://7xz.dev">7xz.dev</a> &nbsp;·&nbsp; say hi at <a href="mailto:me@7xz.dev">me@7xz.dev</a> &nbsp;·&nbsp; report bugs to <a href="mailto:security@7xz.dev">security@7xz.dev</a><br>
PGP <code>BCE8 E488 62A6 9E2F C936&nbsp;&nbsp;726C 939B 5F60 57DF 5E19</code>
</sub>
