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

<a href="https://github.com/sevesiz/muntin">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/sevesiz/muntin/main/docs/banner-dark.png">
    <img src="https://raw.githubusercontent.com/sevesiz/muntin/main/docs/banner-light.png" alt="Muntin: every Claude Code session in one window" width="100%">
  </picture>
</a>

**[Muntin](https://github.com/sevesiz/muntin)** is the other one: a Windows window for the Claude Code CLI.
Every session in one list, up to 16 on screen, and what each one and its agents are doing.

### Disclosures

<table>
  <tr><th align="left">project</th><th align="left">issue</th><th align="left">severity</th><th align="left">cvss</th><th align="left">advisory</th></tr>
  <tr><td valign="top"><b>Mercurius</b></td><td>unauthenticated RCE when <code>jit</code> is enabled</td><td><img src="assets/sev/critical.png" height="22" alt="Critical"></td><td>9.8</td><td><a href="https://github.com/mercurius-js/mercurius/security/advisories/GHSA-f28r-xfwq-677h">GHSA&#8209;f28r&#8209;xfwq&#8209;677h</a></td></tr>
  <tr><td valign="top"><b>Budibase</b></td><td>host code execution via templated email subjects</td><td><img src="assets/sev/critical.png" height="22" alt="Critical"></td><td>9.0</td><td><a href="https://github.com/Budibase/budibase/security/advisories/GHSA-j922-9xgc-6rpq">GHSA&#8209;j922&#8209;9xgc&#8209;6rpq</a></td></tr>
  <tr><td rowspan="2" valign="top"><b>cozzle</b></td><td>a repo's git config could run commands through lazy fetch from an <code>ext::</code> remote</td><td rowspan="2"><img src="assets/sev/high.png" height="22" alt="High"></td><td rowspan="2">7.8</td><td><a href="https://github.com/teamBuzzle/cozzle/security/advisories/GHSA-7f95-45pv-6fqm">GHSA&#8209;7f95&#8209;45pv&#8209;6fqm</a></td></tr>
  <tr><td>a filter driver with an empty name wasn't blanked, so its clean command ran</td><td><a href="https://github.com/teamBuzzle/cozzle/security/advisories/GHSA-r4r8-xp5w-ch76">GHSA&#8209;r4r8&#8209;xp5w&#8209;ch76</a></td></tr>
  <tr><td valign="top"><b>Mercurius</b></td><td>WebSocket subscriptions skipped GraphQL validation and the <code>onlyPersisted</code> allowlist</td><td><img src="assets/sev/medium.png" height="22" alt="Medium"></td><td>6.5</td><td><a href="https://github.com/mercurius-js/mercurius/security/advisories/GHSA-33qf-r9mm-7cfv">GHSA&#8209;33qf&#8209;r9mm&#8209;7cfv</a></td></tr>
  <tr><td valign="top"><b>Astro</b></td><td>JSON objects carrying an <code>astro:jsx</code> key rendered as HTML elements (XSS)</td><td><img src="assets/sev/medium.png" height="22" alt="Medium"></td><td>6.1</td><td><a href="https://github.com/withastro/astro/security/advisories/GHSA-vc6h-vqwg-c3rj">GHSA&#8209;vc6h&#8209;vqwg&#8209;c3rj</a></td></tr>
  <tr><td valign="top"><b>cozzle</b></td><td>auto-fetch sent stored credentials through a proxy the repo's config named</td><td><img src="assets/sev/medium.png" height="22" alt="Medium"></td><td>5.5</td><td><a href="https://github.com/teamBuzzle/cozzle/security/advisories/GHSA-jph7-jch9-9pvg">GHSA&#8209;jph7&#8209;jch9&#8209;9pvg</a></td></tr>
  <tr><td valign="top"><b>fail2ban</b></td><td>ReDoS in an unreleased filter regex</td><td><img src="assets/sev/low.png" height="22" alt="Low"></td><td></td><td><a href="https://github.com/fail2ban/fail2ban/security/advisories/GHSA-wmr3-vx6j-2mwx">GHSA&#8209;wmr3&#8209;vx6j&#8209;2mwx</a></td></tr>
</table>

<sub>CVSS as listed in each advisory.</sub>

### Upstream

<table>
  <tr><th align="left">project</th><th align="left">change</th><th align="left">type</th><th align="left">ref</th></tr>
  <tr><td valign="top"><b>Linux&nbsp;kernel</b></td><td>NC-SI no longer trusts the NIC's channel count (driver hang, oops)</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://git.kernel.org/netdev/net/c/c37dc36c4bfb">c37dc36</a></td></tr>
  <tr><td rowspan="3" valign="top"><b>Fastify</b></td><td>route contexts share one hidden class (monomorphic hot path)</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/fastify/fastify/pull/7356">#7356</a></td></tr>
  <tr><td><code>request.url</code> isn't the matched route: don't gate auth on it</td><td><img src="assets/type/docs.png" height="22" alt="Docs"></td><td><a href="https://github.com/fastify/fastify/pull/7338">#7338</a></td></tr>
  <tr><td>a 2xx with no matching response schema fails closed (500), not raw <code>JSON.stringify</code></td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/fastify/fastify/pull/7389">#7389</a></td></tr>
</table>

<details><summary><b><a href="https://github.com/mirusu400/Lanius">Lanius</a></b>: 17 merged PRs (captures, Fuzzer, deletes, Clear History, Brotli, media streaming, Intercept, Match &amp; Replace, HAR, plugins)</summary>
<br>

<table>
  <tr><th align="left">change</th><th align="left">type</th><th align="left">ref</th></tr>
  <tr><td>unsaved captures are kept when the engine is killed</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/31">#31</a></td></tr>
  <tr><td>Fuzzer results show up ~2x sooner (O(n²) → O(n))</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/32">#32</a></td></tr>
  <tr><td>diffs run in a Web Worker (Myers' O(ND)), no more freezes</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/33">#33</a></td></tr>
  <tr><td>checkpoint on exit, so a copy keeps the latest captures</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/34">#34</a></td></tr>
  <tr><td>exit stops the project off the main thread (1.2 s freeze → 45 ms)</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/35">#35</a></td></tr>
  <tr><td>a delete reports done even when its space can't be reclaimed</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/36">#36</a></td></tr>
  <tr><td>deletes free space in steps (30 s proxy stall → none)</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/37">#37</a></td></tr>
  <tr><td>the Proxy tab resyncs when stream events are lost</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/39">#39</a></td></tr>
  <tr><td>package plugins can use <code>from . import</code></td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/40">#40</a></td></tr>
  <tr><td>a reopened plugin tab is told its new context</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/41">#41</a></td></tr>
  <tr><td>Brotli bodies over ~100 KB are decoded, so search and Match &amp; Replace see them</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/43">#43</a></td></tr>
  <tr><td>Clear History without per-flow triggers (37 s → 0.6 s on 100k flows)</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/44">#44</a></td></tr>
  <tr><td>large media is passed to the client as it arrives (first byte 9.5 s → 0.04 s)</td><td><img src="assets/type/perf.png" height="22" alt="Perf"></td><td><a href="https://github.com/mirusu400/Lanius/pull/45">#45</a></td></tr>
  <tr><td>the Fuzzer keeps CRLF in request bodies, so multipart uploads work</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/48">#48</a></td></tr>
  <tr><td>editing a header in Intercept leaves the body bytes alone</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/49">#49</a></td></tr>
  <tr><td>Match &amp; Replace leaves data no rule matched alone</td><td><img src="assets/type/fix.png" height="22" alt="Fix"></td><td><a href="https://github.com/mirusu400/Lanius/pull/50">#50</a></td></tr>
  <tr><td>HAR 1.2 import and export for HTTP history</td><td><img src="assets/type/feat.png" height="22" alt="Feat"></td><td><a href="https://github.com/mirusu400/Lanius/pull/55">#55</a></td></tr>
</table>
</details>

<sub>Fastify #7356 and #7338 were backported to 5.x; #7389 is semver-major, so it ships in the next major. Lanius is a desktop GUI around mitmproxy; I use it all the time.</sub>

Also tied 5th of 495 at a Korean bug bounty contest (2026 Dongnam Bug Bounty).

Found a bug in something I made? [Tell me](mailto:security@7xz.dev). I'll honestly be
more excited than annoyed.

<br>

<sub>
<a href="https://7xz.dev">7xz.dev</a> &nbsp;·&nbsp; say hi at <a href="mailto:me@7xz.dev">me@7xz.dev</a> &nbsp;·&nbsp; report bugs to <a href="mailto:security@7xz.dev">security@7xz.dev</a><br>
PGP <code>BCE8 E488 62A6 9E2F C936&nbsp;&nbsp;726C 939B 5F60 57DF 5E19</code>
</sub>
