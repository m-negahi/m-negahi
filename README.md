<h1>Morteza Negahi</h1>

<p><strong>Backend Engineer</strong> &nbsp; · &nbsp; <img src="./assets/laravel.svg" height="22" align="center" alt="">&nbsp;Laravel contributor &nbsp; · &nbsp; <a href="https://github.com/spirket"><img src="./assets/spirket.png" height="22" align="center" alt="">&nbsp;Spirket maintainer</a></p>

<p>I build open-source tools for Persian-speaking developers in <img src="./assets/php.svg" height="22" align="center" alt="">&nbsp;PHP, <img src="./assets/go.svg" height="22" align="center" alt="">&nbsp;Go and <img src="./assets/rust.svg" height="22" align="center" alt="">&nbsp;Rust. My work on Laravel focuses on how databases handle pagination, transactions and money.</p>

<p><a href="#packages">Packages</a> &nbsp; &nbsp; <a href="#laravel">Laravel contributions</a> &nbsp; &nbsp; <a href="#stack">Tech stack</a> &nbsp; &nbsp; <a href="mailto:morteza.negahi.bu@gmail.com">Email</a></p>

<a name="packages"></a>
<a href="https://spirket.github.io"><img src="./assets/cover.png" width="100%" alt="Spirket — explore open-source Laravel packages"></a>

<p><strong>Laravel packages</strong> &nbsp; · &nbsp; <a href="https://spirket.github.io">Documentation ↗</a> &nbsp; · &nbsp; <a href="https://github.com/spirket">Repositories ↗</a></p>

<p><img src="./assets/calendar.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-jalali">Jalali</a></strong> &nbsp; Validate Persian dates and use them in model fields and queries.</p>

<p><img src="./assets/link.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-sluggable-fa">Sluggable FA</a></strong> &nbsp; Generate unique URLs from Persian titles in Persian script or Finglish.</p>

<p><img src="./assets/sms.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-payamak">Payamak</a></strong> &nbsp; Send SMS through 16 Iranian providers with failover.</p>

<p><img src="./assets/pay.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-pardakht">Pardakht</a></strong> &nbsp; Integrate 24 payment gateways and 8 buy now, pay later services.</p>

<p><img src="./assets/transfer.svg" height="25" align="center" alt=""> &nbsp; <strong><a href="https://github.com/spirket/laravel-card-to-card">Card to Card</a></strong> &nbsp; Match bank deposit messages to card transfers in PHP.</p>

<a name="laravel"></a>
<h2><img src="./assets/laravel.svg" height="26" align="center" alt=""> &nbsp;Laravel contributions</h2>

<p><strong>My merged pull requests</strong></p>
<ul>
<li><a href="https://github.com/laravel/framework/pull/63096">Framework #63096</a> · I fixed a pagination bug where an <code>orWhere</code> clause could trap readers on the same results. Six matching posts now appear once each across three pages.</li>
<li><a href="https://github.com/laravel/passport/pull/1727">Passport #1727</a> · I fixed a Laravel 11 session error by converting a string lifetime to an integer before passing it to Carbon.</li>
</ul>

<p><strong>Framework reports</strong> &nbsp; · &nbsp; 28 December 2026</p>
<p>I filed <a href="https://github.com/laravel/go-framework/issues?q=is%3Aissue+author%3Am-negahi+created%3A2026-12-01..2026-12-28"><img src="./assets/go.svg" height="22" align="center" alt="">&nbsp;22 Go reports</a> and <a href="https://github.com/laravel/rust-framework/issues?q=is%3Aissue+author%3Am-negahi+created%3A2026-12-01..2026-12-28"><img src="./assets/rust.svg" height="22" align="center" alt="">&nbsp;15 Rust reports</a>. The Laravel team merged <strong>11 PRs covering 15 reports</strong>, plus 7 ports and one documentation update.</p>

<table>
<tr><th align="left">Selected reports</th><th>Go</th><th>Rust</th></tr>
<tr><td><a href="https://github.com/laravel/go-framework/issues/777">An upsert could overwrite a different row</a></td><td><a href="https://github.com/laravel/go-framework/pull/826">#826</a></td><td><a href="https://github.com/laravel/rust-framework/pull/1428">#1428</a></td></tr>
<tr><td><a href="https://github.com/laravel/go-framework/issues/790">A transaction retry could lose a model update</a></td><td><a href="https://github.com/laravel/go-framework/pull/823">#823</a></td><td><a href="https://github.com/laravel/rust-framework/pull/1426">#1426</a></td></tr>
<tr><td><a href="https://github.com/laravel/rust-framework/issues/1302">Distinct eager loads returned duplicate models</a></td><td><a href="https://github.com/laravel/go-framework/pull/815">#815</a></td><td><a href="https://github.com/laravel/rust-framework/pull/1417">#1417</a></td></tr>
</table>

<details>
<summary>Explore all 19 upstream PRs linked to my reports</summary>
<ul>
<li>Go <a href="https://github.com/laravel/go-framework/issues/789">#789</a> → <a href="https://github.com/laravel/go-framework/pull/820">Write model values changed in place #820</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/804">#804</a> → <a href="https://github.com/laravel/go-framework/pull/822">Apply relationship limits to each parent when filtering and counting #822</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/790">#790</a> → <a href="https://github.com/laravel/go-framework/pull/823">Put a model's fields back when its transaction rolls back #823</a> · <a href="https://github.com/laravel/rust-framework/pull/1426">Rust port #1426</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/777">#777</a> → <a href="https://github.com/laravel/go-framework/pull/826">Fail MySQL upserts that match another unique index #826</a> · <a href="https://github.com/laravel/rust-framework/pull/1428">Rust port #1428</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/788">#788</a>, <a href="https://github.com/laravel/go-framework/issues/775">#775</a> → <a href="https://github.com/laravel/go-framework/pull/827">Create missing and null parents when updating a JSON path #827</a> · <a href="https://github.com/laravel/rust-framework/pull/1425">Rust port #1425</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/908">#908</a>, <a href="https://github.com/laravel/go-framework/issues/907">#907</a>, <a href="https://github.com/laravel/go-framework/issues/906">#906</a> → <a href="https://github.com/laravel/go-framework/pull/973">Keep decimal amounts numeric in calculations and comparisons #973</a> · <a href="https://github.com/laravel/rust-framework/pull/1588">Rust port of #907 only · #1588</a></li>
<li>Go <a href="https://github.com/laravel/go-framework/issues/776">#776</a> → <a href="https://github.com/laravel/go-framework/pull/999">Document the errors InsertOrIgnore may hide #999</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1351">#1351</a> → <a href="https://github.com/laravel/rust-framework/pull/1392">Deny tool calls waiting for approval when a new message arrives #1392</a> · <a href="https://github.com/laravel/go-framework/pull/800">Go port #800</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1373">#1373</a> → <a href="https://github.com/laravel/rust-framework/pull/1393">Store a step's tool calls together with their results #1393</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1360">#1360</a> → <a href="https://github.com/laravel/rust-framework/pull/1397">Check approval on the repaired tool call #1397</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1302">#1302</a>, <a href="https://github.com/laravel/rust-framework/issues/1301">#1301</a> → <a href="https://github.com/laravel/rust-framework/pull/1417">Read each joined model once in distinct eager limits and aggregates #1417</a> · <a href="https://github.com/laravel/go-framework/pull/815">Go port #815</a></li>
<li>Rust <a href="https://github.com/laravel/rust-framework/issues/1477">#1477</a> → <a href="https://github.com/laravel/rust-framework/pull/1508">Explain that tool approval is confirmation, not authorization #1508</a> · <a href="https://github.com/laravel/go-framework/pull/919">Go port #919</a></li>
</ul>
</details>

<a name="stack"></a>
<h2><img src="./assets/stack.svg" height="27" align="center" alt=""> &nbsp;Tech stack</h2>

<p><strong>Languages</strong> &nbsp; &nbsp; <img src="./assets/php.svg" height="22" align="center" alt="">&nbsp;PHP &nbsp; &nbsp; <img src="./assets/go.svg" height="22" align="center" alt="">&nbsp;Go &nbsp; &nbsp; <img src="./assets/rust.svg" height="22" align="center" alt="">&nbsp;Rust</p>

<p><strong>Backend</strong> &nbsp; &nbsp; <img src="./assets/laravel.svg" height="22" align="center" alt="">&nbsp;Laravel &nbsp; &nbsp; <img src="./assets/gin.png" height="22" align="center" alt="">&nbsp;Gin &nbsp; &nbsp; <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/echo-logo-dark.svg"><img src="./assets/echo-logo-light.svg" height="24" align="center" alt="Echo"></picture> &nbsp; &nbsp; <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/fiber-dark.svg"><img src="./assets/fiber.svg" height="24" align="center" alt="Fiber"></picture> &nbsp; &nbsp; <img src="./assets/fastapi.svg" height="22" align="center" alt="">&nbsp;FastAPI</p>

<p><strong>Databases</strong> &nbsp; &nbsp; <img src="./assets/postgresql.svg" height="22" align="center" alt="">&nbsp;PostgreSQL &nbsp; &nbsp; <img src="./assets/mongodb.svg" height="22" align="center" alt="">&nbsp;MongoDB</p>

<p><strong>Frontend</strong> &nbsp; &nbsp; <img src="./assets/nextjs.svg" height="22" align="center" alt="">&nbsp;Next.js &nbsp; &nbsp; <img src="./assets/nuxtjs.svg" height="22" align="center" alt="">&nbsp;Nuxt.js &nbsp; &nbsp; <img src="./assets/tailwindcss.svg" height="22" align="center" alt="">&nbsp;Tailwind CSS</p>

<p><strong>Delivery</strong> &nbsp; &nbsp; <img src="./assets/linux.svg" height="22" align="center" alt="">&nbsp;Linux &nbsp; &nbsp; <img src="./assets/docker.svg" height="22" align="center" alt="">&nbsp;Docker &nbsp; &nbsp; <img src="./assets/kubernetes.svg" height="22" align="center" alt="">&nbsp;Kubernetes &nbsp; &nbsp; <img src="./assets/git.svg" height="22" align="center" alt="">&nbsp;Git &nbsp; &nbsp; <img src="./assets/ci.svg" height="22" align="center" alt="">&nbsp;CI/CD</p>

