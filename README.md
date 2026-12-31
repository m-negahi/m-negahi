<h1>Morteza Negahi</h1>

<img align="right" width="25%" src="./assets/distributed-systems.svg" alt="">

<p><strong>Technical Lead | Software Architecture &amp; Distributed Systems</strong></p>

<p>Go, Rust &amp; PHP · <a href="https://github.com/laravel/framework/pull/63096">Laravel</a> &amp; <a href="https://github.com/vuejs/core/pull/16898">Vue Core</a> contributor · <a href="https://github.com/spirket">Spirket</a> maintainer</p>

<p>I design and build platforms for <strong>fintech, influencer marketing and e-commerce</strong>:</p>

<ul>
  <li><strong>Fintech:</strong> gold trading with live prices, digital currency exchange, lending and installment credit, payments and digital wallets</li>
  <li><strong>Influencer marketing:</strong> platforms that connect brands with creators, and tools that verify ad placements</li>
  <li><strong>E-commerce:</strong> online stores for electronics and gold jewelry</li>
</ul>

<p>I have <strong>10+ years in software engineering</strong>, including several years leading teams and helping AI-native companies grow. I guide architecture across nine products and services. At <a href="https://spirket.github.io/">Spirket</a>, I maintain open-source packages for Laravel, React and Vue.</p>

<p>
  <a href="https://www.linkedin.com/in/morteza-negahi-ab6627179/"><img src="./assets/linkedin.svg" alt="LinkedIn" height="28" align="absmiddle"></a>
  <a href="https://spirket.github.io/"><img src="./assets/spirket-docs.svg" alt="Spirket" height="28" align="absmiddle"></a>
  <a href="https://dev.to/mnegahi"><img src="./assets/dev.svg" alt="DEV" height="28" align="absmiddle"></a>
  <a href="https://medium.com/@morteza.negahi"><img src="./assets/medium.svg" alt="Medium" height="28" align="absmiddle"></a>
  <a href="mailto:morteza.negahi@gmail.com">morteza.negahi@gmail.com</a>
</p>

<p><a href="#user-content--open-source-contributions">Contributions</a> &nbsp;·&nbsp; <a href="#user-content--featured-projects">Projects</a> &nbsp;·&nbsp; <a href="#user-content--writing--documentation">Writing</a> &nbsp;·&nbsp; <a href="#user-content--tech-stack">Stack</a></p>

<h2><img src="./assets/contribute.svg" height="25" align="absmiddle" alt=""> Open Source Contributions</h2>

<p><img src="./assets/merge.svg" height="20" align="absmiddle" alt=""> <strong>My merged Laravel pull requests</strong></p>

<p><img src="./assets/laravel.svg" height="20" align="absmiddle" alt=""> <strong><a href="https://github.com/laravel/framework/pull/63096">Framework #63096</a></strong> — I fixed a bug that made <code>cursorPaginate()</code> repeat rows in queries with <code>orWhere</code>.</p>

<p><img src="./assets/php.svg" height="22" align="absmiddle" alt=""> <strong><a href="https://github.com/laravel/passport/pull/1727">Passport #1727</a></strong> — I fixed a Laravel 11 type error when the configured session lifetime was a string. Released in <a href="https://github.com/laravel/passport/releases/tag/v12.0.1">Passport v12.0.1</a>.</p>

<details>
<summary>How six posts could trap a reader on the second page</summary>

<p>With two posts per page, the query returned <code>[1, 2]</code>, then <code>[1, 3]</code> over and over. The cursor condition applied only to the last branch of the <code>OR</code>. I grouped the filters so the cursor applies to both.</p>

<pre><code>WHERE (title = ? OR body = ?) AND id &gt; ?</code></pre>

<p>The reader now sees <code>[1, 2]</code>, <code>[3, 4]</code> and <code>[5, 6]</code>. <a href="https://github.com/laravel/framework/pull/63096/files">Code and regression tests</a> · <a href="https://github.com/laravel/framework/pulls?q=is%3Apr+author%3Am-negahi">My other framework PRs</a></p>
</details>

<h3>Vue</h3>

<p><img src="./assets/merge.svg" height="20" align="absmiddle" alt=""> <strong><a href="https://github.com/vuejs/core/pull/16898">Vue core #16898</a></strong> — A custom array iterator now receives the value passed to <code>next(value)</code> after <code>reactive()</code> wraps the array. Before, it got <code>undefined</code>.</p>

<h3><img src="./assets/rust.svg" height="21" align="absmiddle" alt=""> Livewire Rust</h3>

<p>The <a href="https://github.com/sdbruder/livewire-rust/releases/tag/v0.1.23"><strong>v0.1.23 release notes</strong></a> credit me for reporting two bugs and contributing regression tests. Both fixes shipped in that release.</p>

<p><img src="./assets/merge.svg" height="20" align="absmiddle" alt=""> <strong><a href="https://github.com/sdbruder/livewire-rust/pull/3">Nested components #3</a></strong> — A child component without an explicit key now keeps its state when the parent updates.<br>
<img src="./assets/merge.svg" height="20" align="absmiddle" alt=""> <strong><a href="https://github.com/sdbruder/livewire-rust/pull/4">Query strings #4</a></strong> — Pages now read their own query string instead of the referring page’s. Text fields keep values like <code>2024</code> and <code>true</code> as strings.</p>

<h3>Laravel Go &amp; Rust</h3>

<p>Between December 1 and 29, 2026, the Laravel team merged <strong>24 PRs linked to my reports</strong>. Sixteen fixes shipped in v0.6.0 and v0.7.0 across <a href="https://github.com/laravel/go-framework/blob/v0.7.0/CHANGELOG.md">Laravel Go</a> and <a href="https://github.com/laravel/rust-framework/blob/v0.7.0/CHANGELOG.md">Laravel Rust</a>. Three PRs updated the docs, and the five merged on December 29 aren’t in a release yet.</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/reports-dark.svg">
    <img src="./assets/reports-light.svg" width="370" alt="I filed 39 reports from December 1 to 29, 2026, 23 in Laravel Go and 16 in Laravel Rust.">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/merged-dark.svg">
    <img src="./assets/merged-light.svg" width="370" alt="The Laravel team merged 24 linked pull requests from December 1 to 29, 2026, 13 in Go and 11 in Rust.">
  </picture>
</p>

<p><img src="./assets/db.svg" height="21" align="absmiddle" alt=""> <strong><a href="https://github.com/laravel/go-framework/issues/790">A transaction retry skipped an order update</a></strong> — The database rolled back, but the model still thought the order was paid. On retry it skipped the write. <a href="https://github.com/laravel/go-framework/pull/823">Go fix</a> · <a href="https://github.com/laravel/rust-framework/pull/1426">Rust fix</a></p>

<p><img src="./assets/ai.svg" height="21" align="absmiddle" alt=""> <strong><a href="https://github.com/laravel/rust-framework/issues/1373">Stopping an AI stream broke the next turn</a></strong> — The conversation stored a tool call without its result. The <a href="https://github.com/laravel/rust-framework/pull/1393">Rust fix</a> stores the pair together.</p>

<p><img src="./assets/ai.svg" height="21" align="absmiddle" alt=""> <strong><a href="https://github.com/laravel/go-framework/issues/1042">A refund went missing from the conversation</a></strong> — The refund succeeded, but closing the tab while the receipt was still sending left the agent with no record of it on the next turn. <a href="https://github.com/laravel/go-framework/pull/1064">Go fix</a> · <a href="https://github.com/laravel/rust-framework/pull/1661">Rust fix</a></p>

<details>
<summary>Match each report to the merged PRs</summary>

<p><a href="https://github.com/laravel/go-framework/issues?q=is%3Aissue+author%3Am-negahi+created%3A2026-12-01..2026-12-29">Go reports</a> · <a href="https://github.com/laravel/rust-framework/issues?q=is%3Aissue+author%3Am-negahi+created%3A2026-12-01..2026-12-29">Rust reports</a>. Each list also shows one duplicate, which I left out of the count.</p>

<table>
  <tr><th align="left">Issue reports</th><th><img src="./assets/go-wordmark.svg" height="21" align="absmiddle" alt=""> Go PR</th><th><img src="./assets/rust.svg" height="19" align="absmiddle" alt=""> Rust PR</th></tr>
  <tr><td>In-place model changes · Go <a href="https://github.com/laravel/go-framework/issues/789">#789</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/820">#820</a></td><td align="center">—</td></tr>
  <tr><td>Per-parent relationship limits · Go <a href="https://github.com/laravel/go-framework/issues/804">#804</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/822">#822</a></td><td align="center">—</td></tr>
  <tr><td>Transaction retries after rollback · Go <a href="https://github.com/laravel/go-framework/issues/790">#790</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/823">#823</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1426">#1426</a></td></tr>
  <tr><td>Conflicting unique indexes on upsert · Go <a href="https://github.com/laravel/go-framework/issues/777">#777</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/826">#826</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1428">#1428</a></td></tr>
  <tr><td>Nested JSON updates · Go <a href="https://github.com/laravel/go-framework/issues/788">#788</a>, <a href="https://github.com/laravel/go-framework/issues/775">#775</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/827">#827</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1425">#1425</a></td></tr>
  <tr><td>Decimal arithmetic and comparisons · Go <a href="https://github.com/laravel/go-framework/issues/908">#908</a>, <a href="https://github.com/laravel/go-framework/issues/907">#907</a>, <a href="https://github.com/laravel/go-framework/issues/906">#906</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/973">#973</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1588">#1588</a></td></tr>
  <tr><td>InsertOrIgnore documentation · Go <a href="https://github.com/laravel/go-framework/issues/776">#776</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/999">#999</a></td><td align="center">—</td></tr>
  <tr><td>Pending tool approvals · Rust <a href="https://github.com/laravel/rust-framework/issues/1351">#1351</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/800">#800</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1392">#1392</a></td></tr>
  <tr><td>Interrupted AI streams · Rust <a href="https://github.com/laravel/rust-framework/issues/1373">#1373</a></td><td align="center">—</td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1393">#1393</a></td></tr>
  <tr><td>Repaired tool calls · Rust <a href="https://github.com/laravel/rust-framework/issues/1360">#1360</a></td><td align="center">—</td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1397">#1397</a></td></tr>
  <tr><td>Distinct models after a join · Rust <a href="https://github.com/laravel/rust-framework/issues/1302">#1302</a>, <a href="https://github.com/laravel/rust-framework/issues/1301">#1301</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/815">#815</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1417">#1417</a></td></tr>
  <tr><td>Tool authorization guide · Rust <a href="https://github.com/laravel/rust-framework/issues/1477">#1477</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/919">#919</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1508">#1508</a></td></tr>
  <tr><td>Completed tool results after a disconnect · Go <a href="https://github.com/laravel/go-framework/issues/1042">#1042</a>, Rust <a href="https://github.com/laravel/rust-framework/issues/1637">#1637</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/1064">#1064</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1661">#1661</a></td></tr>
  <tr><td>Failover after a tool call · Go <a href="https://github.com/laravel/go-framework/issues/1045">#1045</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/1068">#1068</a></td><td align="center">—</td></tr>
  <tr><td>Approvals inside sub-agents · Rust <a href="https://github.com/laravel/rust-framework/issues/1635">#1635</a></td><td align="center"><a href="https://github.com/laravel/go-framework/pull/1078">#1078</a></td><td align="center"><a href="https://github.com/laravel/rust-framework/pull/1659">#1659</a></td></tr>
</table>

<p>Rust #1588 addresses the SQLite case in Go #907. The Go change covers all three decimal reports.</p>
</details>

<h3><img src="./assets/git.svg" height="21" align="absmiddle" alt=""> In review</h3>

<p><img src="./assets/go-wordmark.svg" height="24" align="absmiddle" alt=""> <strong><a href="https://github.com/golang/go/pull/84466">Go standard library · net/http</a></strong> — The <code>FileServerFS</code> example returned HTTP 500 for files without an extension. My patch wraps only directories so regular files keep their <code>Seek</code> method. <a href="https://go-review.googlesource.com/c/go/+/876890">Gerrit review</a></p>

<p><img src="./assets/go-wordmark.svg" height="24" align="absmiddle" alt=""> <strong><a href="https://github.com/golang/go/pull/84483">Go standard library · encoding/json/jsontext</a></strong> — <code>Token.Float32</code> rounded some large integers twice and returned the neighboring <code>float32</code>. My patch rounds once. <a href="https://github.com/golang/go/issues/84502">Report</a> · <a href="https://go-review.googlesource.com/c/go/+/878221">Gerrit review</a></p>

<h2><img src="./assets/box.svg" height="26" align="absmiddle" alt=""> Featured projects</h2>

<p><a href="https://github.com/spirket"><img src="./assets/spirket.png" height="22" align="absmiddle" alt=""> <strong>Spirket</strong></a> &nbsp;·&nbsp; MIT-licensed tools for Laravel and JavaScript, with interactive examples and bilingual guides.</p>

<h3>Laravel · PHP, Go and Rust</h3>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/laravel-pardakht"><img src="./assets/cover-pardakht.png" alt="A payment that times out stays unknown until a second check verifies it"></a><br>
      <strong><a href="https://github.com/spirket/laravel-pardakht">Pardakht</a></strong><br>
      One API for 24 payment gateways and 8 buy now, pay later services.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/laravel-payamak"><img src="./assets/cover-payamak.png" alt="A message declined by one provider is sent by the next"></a><br>
      <strong><a href="https://github.com/spirket/laravel-payamak">Payamak</a></strong><br>
      Send SMS through 16 providers with automatic failover.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/laravel-jalali"><img src="./assets/cover-jalali.png" alt="A Persian calendar showing Dey 1405"></a><br>
      <strong><a href="https://github.com/spirket/laravel-jalali">Jalali</a></strong><br>
      Query a Persian calendar month using an index on a Gregorian date column.
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/laravel-card-to-card"><img src="./assets/cover-card-to-card.png" alt="A bank deposit message marks an order as paid"></a><br>
      <strong><a href="https://github.com/spirket/laravel-card-to-card">Card to Card</a></strong><br>
      Match transfers to orders using the shop’s bank deposit messages.
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/laravel-sluggable-fa"><img src="./assets/cover-sluggable-fa.png" alt="A Persian title turned into a Persian slug and a Finglish slug"></a><br>
      <strong><a href="https://github.com/spirket/laravel-sluggable-fa">Sluggable FA</a></strong><br>
      Turn Persian titles into stable URLs in Persian or Latin script.
    </td>
    <td width="33%" align="center">
      <strong><a href="https://spirket.github.io/packages/">All packages and guides</a></strong><br>
      In English and Persian
    </td>
  </tr>
</table>

<h3>JavaScript · React and Vue</h3>

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/toast-fly"><img src="https://spirket.github.io/package-media/toast-fly.png" alt="Three stacked Toast Fly notifications"></a><br>
      <strong><a href="https://github.com/spirket/toast-fly">Toast Fly</a></strong><br>
      Notifications with promise updates, confirmation buttons and RTL support.<br>
      <a href="https://spirket.github.io/toast-fly/">Website</a> · <a href="https://www.npmjs.com/package/@spirket/toast-fly">npm</a> · <a href="https://spirket.github.io/toast-fly/#play">Playground</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/datewheel"><img src="https://spirket.github.io/package-media/datewheel.png" alt="A Datewheel calendar with a date range selected"></a><br>
      <strong><a href="https://github.com/spirket/datewheel">Datewheel</a></strong><br>
      Date, time and range pickers with calendar grids and scrolling wheels.<br>
      <a href="https://spirket.github.io/datewheel/">Website</a> · <a href="https://www.npmjs.com/package/@spirket/datewheel">npm</a> · <a href="https://spirket.github.io/datewheel/#play">Playground</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/tour"><img src="./assets/cover-tour.png" alt="A Tour step pointing at a search box on a map"></a><br>
      <strong><a href="https://github.com/spirket/tour">Tour</a></strong><br>
      Product tours that move on when the user clicks the target or a Next button.<br>
      <a href="https://spirket.github.io/tour/">Website</a> · <a href="https://www.npmjs.com/package/@spirket/tour">npm</a> · <a href="https://spirket.github.io/tour/#play">Playground</a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/cardface"><img src="https://spirket.github.io/package-media/cardface-cover.png" alt="Two bank cards drawn from their numbers"></a><br>
      <strong><a href="https://github.com/spirket/cardface">Cardface</a></strong><br>
      Bank cards for payment forms. The network and bank appear as the user types.<br>
      <a href="https://spirket.github.io/cardface/">Website</a> · <a href="https://www.npmjs.com/package/@spirket/cardface">npm</a> · <a href="https://spirket.github.io/cardface/#try">Playground</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/spirket/flow"><img src="https://spirket.github.io/package-media/flow-cover.png" alt="A flowchart with one decision and two outcomes"></a><br>
      <strong><a href="https://github.com/spirket/flow">Flow</a></strong><br>
      Flowcharts and org charts from your data, with automatic layout and search.<br>
      <a href="https://spirket.github.io/flow/">Website</a> · <a href="https://www.npmjs.com/package/@spirket/flow">npm</a> · <a href="https://spirket.github.io/flow/#play">Playground</a>
    </td>
    <td width="33%" align="center">
      <strong>Next.js and Nuxt guides</strong><br>
      Toast Fly · <a href="https://spirket.github.io/toast-fly/nextjs/">Next.js</a> · <a href="https://spirket.github.io/toast-fly/nuxt/">Nuxt</a><br>
      Datewheel · <a href="https://spirket.github.io/datewheel/nextjs/">Next.js</a> · <a href="https://spirket.github.io/datewheel/nuxt/">Nuxt</a><br>
      Tour · <a href="https://spirket.github.io/tour/nextjs/">Next.js</a> · <a href="https://spirket.github.io/tour/nuxt/">Nuxt</a><br>
      Cardface · <a href="https://spirket.github.io/cardface/docs/#nextjs">Next.js</a> · <a href="https://spirket.github.io/cardface/docs/#nuxt">Nuxt</a><br>
      Flow · <a href="https://spirket.github.io/flow/docs/#nextjs">Next.js</a> · <a href="https://spirket.github.io/flow/docs/#nuxt">Nuxt</a>
    </td>
  </tr>
</table>

<details>
<summary>Design note · When is it safe to retry a payment or a text message?</summary>

<p>Suppose a customer pays, but the gateway never answers the verification request. A cashier sees a timeout. Should they ask the customer to pay again?</p>

<p><a href="https://github.com/spirket/laravel-pardakht#lost-answers"><strong>Pardakht</strong></a> records the outcome as <code>unknown</code>. A background job can verify the original payment again. If the gateway still can’t confirm the outcome, the order needs a manual check.</p>

<p><a href="https://github.com/spirket/laravel-payamak#failover"><strong>Payamak</strong></a> can switch providers when one refuses a message. After a timeout, the first provider may already have sent it. By default, Payamak checks the delivery status where possible and stops if the outcome is uncertain.</p>

<p><strong>For the design review</strong> — What evidence do we have that the first attempt failed? A timeout tells us only what the caller saw.</p>
</details>

<p><img src="./assets/chart.svg" height="22" align="absmiddle" alt=""> <strong><a href="https://github.com/m-negahi/gold-priceboard">Gold PriceBoard</a></strong> &nbsp;·&nbsp; A live dashboard and API for gold and silver prices. It compares quotes across sources, flags stale prices and falls back to PostgreSQL if the Redis feed stalls.</p>

<details>
<summary>Retired projects</summary>
<p><strong>Next.js Modular Middleware</strong> is deprecated. <a href="https://github.com/m-negahi/nextjs-modular-middleware#migration">Migrate to native Next.js Proxy or Middleware</a>.</p>
</details>

<h2><img src="./assets/book.svg" height="25" align="absmiddle" alt=""> Writing &amp; documentation</h2>

<p><a href="https://dev.to/mnegahi"><img src="./assets/dev.svg" alt="DEV" height="24" align="absmiddle"></a> &nbsp; <a href="https://dev.to/mnegahi/four-ways-jalali-dates-go-wrong-in-laravel-php-go-and-rust-1o9h">Four ways Jalali dates go wrong in Laravel</a></p>
<p><a href="https://medium.com/@morteza.negahi"><img src="./assets/medium.svg" alt="Medium" height="24" align="absmiddle"></a> &nbsp; <a href="https://medium.com/@morteza.negahi/jalali-dates-in-laravel-go-and-laravel-rust-aee1c1e9609a">Jalali dates in Laravel Go and Rust</a> · <a href="https://medium.com/@morteza.negahi/change-csrf-missmatch-message-in-laravel-11-c44659f76a7d">Custom CSRF error messages in Laravel 11</a></p>
<p><a href="https://laravel-news.com/@m-negahi"><img src="./assets/laravel-news.svg" alt="Laravel News" height="24" align="absmiddle"></a> &nbsp; <a href="https://laravel-news.com/community/laravel-jalali-persian-shamsi-dates-for-laravel-php-go-and-rust-20743">Introducing Laravel Jalali</a> · Community post</p>
<p><a href="https://spirket.github.io/"><img src="./assets/spirket-docs.svg" alt="Spirket" height="24" align="absmiddle"></a> &nbsp; <a href="https://spirket.github.io/packages/">Package documentation and installation guides</a></p>

<h2><img src="./assets/stack.svg" height="26" align="absmiddle" alt=""> Tech stack</h2>

<table>
  <tr>
    <th width="280" align="center"><img src="./assets/php.svg" height="32" alt=""><br><a href="https://github.com/laravel/framework">Laravel<br>PHP</a></th>
    <th width="280" align="center"><img src="./assets/go-wordmark.svg" height="32" alt=""><br><a href="https://github.com/laravel/go-framework">Laravel<br>Go</a></th>
    <th width="280" align="center"><img src="./assets/rust.svg" height="32" alt=""><br><a href="https://github.com/laravel/rust-framework">Laravel<br>Rust</a></th>
  </tr>
  <tr>
    <td align="center">Composer<br>PHPUnit<br>PHPStan<br>Pint</td>
    <td align="center">go mod<br>go test<br>go vet<br>gofmt</td>
    <td align="center">Cargo<br>cargo test<br>Clippy<br>rustfmt</td>
  </tr>
</table>

<p>See how I use these tools in <a href="https://github.com/spirket/laravel-jalali/blob/main/.github/workflows/tests.yml">Jalali’s CI workflow</a>.</p>

<p><img src="./assets/db.svg" height="20" align="absmiddle" alt=""> <strong>Data</strong> &nbsp; PostgreSQL · MySQL · SQLite · MongoDB · Redis · InfluxDB</p>
<p><img src="./assets/ai.svg" height="20" align="absmiddle" alt=""> <strong>AI</strong> &nbsp; Laravel AI SDK · Tool calling · Streaming · Conversation history</p>
<p><img src="./assets/docker.svg" height="21" align="absmiddle" alt=""> <strong>Infrastructure</strong> &nbsp; Linux · Docker · Kubernetes · GitHub Actions</p>

<details>
<summary>Other frameworks and frontend tools</summary>

<p><img src="./assets/go-wordmark.svg" height="24" align="absmiddle" alt=""> <strong>Go</strong> &nbsp; Gin · Echo · Fiber</p>
<p><img src="./assets/fastapi.svg" height="20" align="absmiddle" alt=""> <strong>Python</strong> &nbsp; FastAPI</p>
<p><img src="./assets/tailwindcss.svg" height="20" align="absmiddle" alt=""> <strong>Frontend</strong> &nbsp; Next.js · Nuxt.js · React · Tailwind CSS</p>
</details>
