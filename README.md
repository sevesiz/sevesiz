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
| **Mercurius**<br>WebSocket subscriptions skipped GraphQL validation and the `onlyPersisted` allowlist | <img src="assets/sev/medium.png" height="22" alt="Medium"> | 6.5 | [GHSA-33qf-r9mm-7cfv](https://github.com/mercurius-js/mercurius/security/advisories/GHSA-33qf-r9mm-7cfv) |
| **fail2ban**<br>ReDoS in an unreleased filter regex | <img src="assets/sev/low.png" height="22" alt="Low"> | | [GHSA-wmr3-vx6j-2mwx](https://github.com/fail2ban/fail2ban/security/advisories/GHSA-wmr3-vx6j-2mwx) |

<sub>CVSS as listed in each advisory.</sub>

### Upstream

| project | type | ref |
|:--|:--|:--|
| **Linux kernel**<br>NC-SI trusted the NIC's channel count, so a bad value hung the driver or oopsed the kernel | <img src="assets/type/fix.png" height="22" alt="Fix"> | [c37dc36](https://git.kernel.org/netdev/net/c/c37dc36c4bfb) |
| **Fastify**<br>route contexts now share one hidden class, so hot-path reads stop going megamorphic | <img src="assets/type/perf.png" height="22" alt="Perf"> | [#7356](https://github.com/fastify/fastify/pull/7356) |
| **Fastify**<br>`request.url` isn't the route you hit (`/%61dmin` → `/admin`), so don't gate auth on it | <img src="assets/type/docs.png" height="22" alt="Docs"> | [#7338](https://github.com/fastify/fastify/pull/7338) |

<sub>Both Fastify changes were backported to 5.x.</sub>

### Lanius

> [!TIP]
> **Tool I recommend:** [Lanius](https://github.com/mirusu400/Lanius), a desktop GUI around mitmproxy.
> I use it all the time, and it's been genuinely useful.

| contribution | type | ref |
|:--|:--|:--|
| captures still in memory get saved before the engine is killed, so closing or updating no longer drops them | <img src="assets/type/fix.png" height="22" alt="Fix"> | [#31](https://github.com/mirusu400/Lanius/pull/31) |
| the Fuzzer tab reads a run once instead of once per result (O(n²)), so all results show up about 2x sooner | <img src="assets/type/perf.png" height="22" alt="Perf"> | [#32](https://github.com/mirusu400/Lanius/pull/32) |
| diffs run in a Web Worker with Myers' O(ND), so comparing two responses no longer freezes the proxy | <img src="assets/type/perf.png" height="22" alt="Perf"> | [#33](https://github.com/mirusu400/Lanius/pull/33) |

Also tied 5th of 495 at a Korean bug bounty contest (2026 Dongnam Bug Bounty).

Found a bug in something I made? [Tell me](mailto:security@7xz.dev). I'll honestly be
more excited than annoyed.

<br>

<sub>
<a href="https://7xz.dev">7xz.dev</a> &nbsp;·&nbsp; say hi at <a href="mailto:me@7xz.dev">me@7xz.dev</a> &nbsp;·&nbsp; report bugs to <a href="mailto:security@7xz.dev">security@7xz.dev</a><br>
PGP <code>BCE8 E488 62A6 9E2F C936&nbsp;&nbsp;726C 939B 5F60 57DF 5E19</code>
</sub>
