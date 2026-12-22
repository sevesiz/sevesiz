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

### Building

<a href="https://github.com/lootless/lootless">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lootless/lootless/main/.github/assets/hero-dark.png">
    <img src="https://raw.githubusercontent.com/lootless/lootless/main/.github/assets/hero-light.png" alt="Lootless. Get breached. Lose nothing. A secure-by-default web framework and isolation layer for Node.js." width="100%">
  </picture>
</a>

**[Lootless](https://github.com/lootless/lootless)** is what I'm building now. It assumes something will get popped
and makes sure the attacker finds nothing worth taking. The RCEs below are exactly what it exists to contain.

### Disclosures

| project | severity | cvss | advisory |
|:--|:--|:--|:--|
| **Mercurius**<br>unauthenticated RCE when `jit` is enabled | <img src="assets/sev/critical.png" height="22" alt="Critical"> | 9.8 | [GHSA-f28r-xfwq-677h](https://github.com/mercurius-js/mercurius/security/advisories/GHSA-f28r-xfwq-677h) |
| **Budibase**<br>host code execution via templated email subjects | <img src="assets/sev/critical.png" height="22" alt="Critical"> | 9.0 | [GHSA-j922-9xgc-6rpq](https://github.com/Budibase/budibase/security/advisories/GHSA-j922-9xgc-6rpq) |
| **cozzle**<br>a repo's git config could run commands through lazy fetch from an `ext::` remote | <img src="assets/sev/high.png" height="22" alt="High"> | 7.8 | [GHSA-7f95-45pv-6fqm](https://github.com/teamBuzzle/cozzle/security/advisories/GHSA-7f95-45pv-6fqm) |
| **cozzle**<br>a filter driver with an empty name wasn't blanked, so its clean command ran | <img src="assets/sev/high.png" height="22" alt="High"> | 7.8 | [GHSA-r4r8-xp5w-ch76](https://github.com/teamBuzzle/cozzle/security/advisories/GHSA-r4r8-xp5w-ch76) |
| **Mercurius**<br>WebSocket subscriptions skipped GraphQL validation and the `onlyPersisted` allowlist | <img src="assets/sev/medium.png" height="22" alt="Medium"> | 6.5 | [GHSA-33qf-r9mm-7cfv](https://github.com/mercurius-js/mercurius/security/advisories/GHSA-33qf-r9mm-7cfv) |
| **cozzle**<br>auto-fetch sent stored credentials through a proxy the repo's config named | <img src="assets/sev/medium.png" height="22" alt="Medium"> | 5.5 | [GHSA-jph7-jch9-9pvg](https://github.com/teamBuzzle/cozzle/security/advisories/GHSA-jph7-jch9-9pvg) |
| **fail2ban**<br>ReDoS in an unreleased filter regex | <img src="assets/sev/low.png" height="22" alt="Low"> | | [GHSA-wmr3-vx6j-2mwx](https://github.com/fail2ban/fail2ban/security/advisories/GHSA-wmr3-vx6j-2mwx) |

<sub>CVSS as listed in each advisory.</sub>

### Upstream

<table>
  <tr><th align="left">project</th><th align="left">change</th><th align="left">type</th><th align="left">ref</th></tr>
  <tr><td valign="top"><b>Linux&nbsp;kernel</b></td><td>NC-SI no longer trusts the NIC's channel count (driver hang, oops)</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://git.kernel.org/netdev/net/c/c37dc36c4bfb">c37dc36</a></td></tr>
  <tr><td rowspan="2" valign="top"><b>Fastify</b></td><td>route contexts share one hidden class (monomorphic hot path)</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/fastify/fastify/pull/7356">#7356</a></td></tr>
  <tr><td><code>request.url</code> isn't the matched route: don't gate auth on it</td><td><img src="assets/type/docs.png" height="22" alt="Docs"></td><td><a href="https://github.com/fastify/fastify/pull/7338">#7338</a></td></tr>
  <tr><td rowspan="5" valign="top"><b><a href="https://github.com/mirusu400/Lanius">Lanius</a></b></td><td>unsaved captures are kept when the engine is killed</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/31">#31</a></td></tr>
  <tr><td>Fuzzer results show up ~2x sooner (O(n²) → O(n))</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/32">#32</a></td></tr>
  <tr><td>diffs run in a Web Worker (Myers' O(ND)), no more freezes</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/33">#33</a></td></tr>
  <tr><td>WAL checkpoint on exit, so a copied project keeps its latest captures</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/34">#34</a></td></tr>
  <tr><td>exit stops the project off the main thread (1.2 s freeze → 45 ms)</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/35">#35</a></td></tr>
</table>

<sub>Both Fastify changes were backported to 5.x. Lanius is a desktop GUI around mitmproxy; I use it all the time.</sub>

Also tied 5th of 495 at a Korean bug bounty contest (2026 Dongnam Bug Bounty).

Found a bug in something I made? [Tell me](mailto:security@7xz.dev). I'll honestly be
more excited than annoyed.

<br>

<sub>
<a href="https://7xz.dev">7xz.dev</a> &nbsp;·&nbsp; say hi at <a href="mailto:me@7xz.dev">me@7xz.dev</a> &nbsp;·&nbsp; report bugs to <a href="mailto:security@7xz.dev">security@7xz.dev</a><br>
PGP <code>BCE8 E488 62A6 9E2F C936&nbsp;&nbsp;726C 939B 5F60 57DF 5E19</code>
</sub>
