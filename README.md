<h1>Morteza Negahi</h1>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/focus-dark.svg">
  <img align="right" width="345" src="./assets/focus-light.svg" alt="Tech focus — Laravel (Rust, Go, PHP) 60%, databases 30%, AI 10%">
</picture>

<p><strong>Backend Engineer · Laravel Contributor</strong></p>

<p>I maintain <a href="https://github.com/spirket">Spirket</a>, a collection of open-source Laravel packages for PHP, Go and Rust.</p>

<p>I build payment and messaging tools for Iranian applications. My work on Laravel focuses on pagination, transaction retries and decimal precision.</p>

<p><a href="#packages">Featured Projects</a> &nbsp; &nbsp; <a href="#open-source">Open Source Contributions</a> &nbsp; &nbsp; <a href="#stack">Tech Stack</a> &nbsp; &nbsp; <a href="https://laravel-news.com/@m-negahi">Laravel News</a> &nbsp; &nbsp; <a href="mailto:morteza.negahi.bu@gmail.com">Email</a></p>

<br clear="both">

<a name="packages"></a>
<h2><img src="./assets/spirket.png" height="27" align="center" alt=""> &nbsp;Featured Projects</h2>
<a href="https://spirket.github.io"><img src="./assets/cover.png" width="100%" alt="Spirket — explore open-source Laravel packages"></a>

<p><img src="./assets/pay.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-pardakht">Pardakht</a></strong> &nbsp; Integrate 24 payment gateways and 8 buy now, pay later services.</p>

<p><img src="./assets/calendar.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-jalali">Jalali</a></strong> &nbsp; Validate Persian dates and use them in model fields and queries. <a href="https://laravel-news.com/community/laravel-jalali-persian-shamsi-dates-for-laravel-php-go-and-rust-20743">My Laravel News post ↗</a></p>

<p><img src="./assets/sms.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-payamak">Payamak</a></strong> &nbsp; Send SMS through 16 Iranian providers with failover.</p>

<details>
<summary>More from Spirket · Sluggable FA and Card to Card</summary>
<p><img src="./assets/link.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-sluggable-fa">Sluggable FA</a></strong> &nbsp; Generate unique URLs from Persian titles in Persian script or Finglish.</p>
<p><img src="./assets/transfer.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-card-to-card">Card to Card</a></strong> &nbsp; Match bank deposit messages to card transfers in PHP.</p>
</details>

<p><a href="https://spirket.github.io">Documentation ↗</a> &nbsp; · &nbsp; <a href="https://github.com/spirket">All repositories ↗</a></p>

<a name="open-source"></a>
<h2><img src="./assets/contribute.svg" height="26" align="center" alt=""> &nbsp;Open Source Contributions</h2>

<p>I fixed a pagination bug in Laravel and a session lifetime error in Passport. Both pull requests were merged.</p>
<ul>
<li><img src="./assets/laravel.svg" height="20" align="center" alt=""> <strong><a href="https://github.com/laravel/framework/pull/63096">Framework #63096</a></strong> · Queries with <code>orWhere</code> could repeat the same records across pages.</li>
<li><img src="./assets/php.svg" height="20" align="center" alt=""> <strong><a href="https://github.com/laravel/passport/pull/1727">Passport #1727</a></strong> · A session lifetime supplied as a string could cause a type error in Carbon.</li>
</ul>

<p><strong>Laravel Go &amp; Rust</strong> · As of December 28, 2026, the Laravel team had merged 19 PRs linked to my reports, including seven ports and one documentation update.</p>

<p>For example, I reported that an upsert could overwrite a different row in <a href="https://github.com/laravel/go-framework/issues/777">Go issue #777</a>. The team fixed it in <a href="https://github.com/laravel/go-framework/pull/826">Go #826</a> and ported the fix to <a href="https://github.com/laravel/rust-framework/pull/1428">Rust #1428</a>.</p>

<details>
<summary><img src="./assets/laravel.svg" height="20" align="center" alt=""> &nbsp; Laravel Framework · 3 pull requests · 1 merged</summary>
<p>With six matches and a page size of two, <code>cursorPaginate()</code> returned <code>[1, 2]</code>, then <code>[1, 3]</code> repeatedly. My <a href="https://github.com/laravel/framework/pull/63096">merged fix</a> lets the query reach all six records.</p>
<p>Two other proposals closed without merging.</p>
<ul><li><a href="https://github.com/laravel/framework/pull/63132">#63132</a> · Preserve numeric values in JSON updates on MySQL and MariaDB.</li>
<li><a href="https://github.com/laravel/framework/pull/50558">#50558</a> · Allow selected IP addresses to bypass throttling.</li></ul>
</details>

<details>
<summary><img src="./assets/go-wordmark.svg" height="20" align="center" alt=""> &nbsp; Laravel Go · 22 reports · 11 linked PRs</summary>
<p><a href="https://github.com/laravel/go-framework/issues?q=is%3Aissue+author%3Am-negahi+created%3A2026-12-01..2026-12-28">All Go reports</a> · Nine reports led to six merged fixes in Go and four ports to Rust. A separate PR updated the documentation.</p>
<ul>
<li>Go <a href="https://github.com/laravel/go-framework/issues/789">#789</a> → <a href="https://github.com/laravel/go-framework/pull/820">Write model values changed in place #820</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/804">#804</a> → <a href="https://github.com/laravel/go-framework/pull/822">Apply relationship limits to each parent when filtering and counting #822</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/790">#790</a> → <a href="https://github.com/laravel/go-framework/pull/823">Put a model's fields back when its transaction rolls back #823</a> · <a href="https://github.com/laravel/rust-framework/pull/1426">Rust port #1426</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/777">#777</a> → <a href="https://github.com/laravel/go-framework/pull/826">Fail MySQL upserts that match another unique index #826</a> · <a href="https://github.com/laravel/rust-framework/pull/1428">Rust port #1428</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/788">#788</a>, <a href="https://github.com/laravel/go-framework/issues/775">#775</a> → <a href="https://github.com/laravel/go-framework/pull/827">Create missing and null parents when updating a JSON path #827</a> · <a href="https://github.com/laravel/rust-framework/pull/1425">Rust port #1425</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/908">#908</a>, <a href="https://github.com/laravel/go-framework/issues/907">#907</a>, <a href="https://github.com/laravel/go-framework/issues/906">#906</a> → <a href="https://github.com/laravel/go-framework/pull/973">Keep decimal amounts numeric in calculations and comparisons #973</a> · <a href="https://github.com/laravel/rust-framework/pull/1588">Rust port of #907 only · #1588</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/776">#776</a> → <a href="https://github.com/laravel/go-framework/pull/999">Document the errors InsertOrIgnore may hide #999</a></li>
</ul>
</details>

<details>
<summary><img src="./assets/rust.svg" height="20" align="center" alt=""> &nbsp; Laravel Rust · 15 reports · 8 linked PRs</summary>
<p><a href="https://github.com/laravel/rust-framework/issues?q=is%3Aissue+author%3Am-negahi+created%3A2026-12-01..2026-12-28">All Rust reports</a> · Six reports led to five merged PRs in Rust and three ports to Go.</p>
<ul>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1351">#1351</a> → <a href="https://github.com/laravel/rust-framework/pull/1392">Deny tool calls waiting for approval when a new message arrives #1392</a> · <a href="https://github.com/laravel/go-framework/pull/800">Go port #800</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1373">#1373</a> → <a href="https://github.com/laravel/rust-framework/pull/1393">Store a step's tool calls together with their results #1393</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1360">#1360</a> → <a href="https://github.com/laravel/rust-framework/pull/1397">Check approval on the repaired tool call #1397</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1302">#1302</a>, <a href="https://github.com/laravel/rust-framework/issues/1301">#1301</a> → <a href="https://github.com/laravel/rust-framework/pull/1417">Read each joined model once in distinct eager limits and aggregates #1417</a> · <a href="https://github.com/laravel/go-framework/pull/815">Go port #815</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1477">#1477</a> → <a href="https://github.com/laravel/rust-framework/pull/1508">Explain that tool approval is confirmation, not authorization #1508</a> · <a href="https://github.com/laravel/go-framework/pull/919">Go port #919</a></li>
</ul>
</details>

<a name="stack"></a>
<h2><img src="./assets/stack.svg" height="27" align="center" alt=""> &nbsp;Tech Stack</h2>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg">
  <img width="100%" src="./assets/stack-light.svg" alt="Languages — PHP, Go, Rust. Frameworks — Laravel, Gin, Echo, Fiber, FastAPI. Databases — PostgreSQL, MongoDB. Frontend — Next.js, Nuxt.js, Tailwind CSS. DevOps — Linux, Docker, Kubernetes, Git, CI/CD. AI — AI tools, Laravel AI SDK">
</picture>

<details>
<summary>Explore my work by technical area</summary>
<table>
<tr><th align="left">Area</th><th align="left">Selected work</th></tr>
<tr><td>Database reliability</td><td><a href="https://github.com/laravel/go-framework/issues/906">Decimal arithmetic in MariaDB</a> · <a href="https://github.com/laravel/go-framework/issues/908">PostgreSQL numeric comparisons</a></td></tr>
<tr><td>AI integrations</td><td><a href="https://github.com/laravel/rust-framework/issues/1373">Conversation history after an interrupted stream</a> · <a href="https://github.com/laravel/rust-framework/pull/1393">Laravel’s merged fix</a></td></tr>
<tr><td>Localization</td><td><a href="https://github.com/spirket/laravel-jalali">Jalali dates</a> · <a href="https://github.com/spirket/laravel-sluggable-fa">Persian URL slugs</a></td></tr>
</table>
</details>
