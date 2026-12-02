# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.2] - 2026-12-02

### Fixed
- **Local Google Fonts blocked as mixed content.** The copy is made from cron,
  where WordPress behind LiteSpeed or a proxy does not know the site uses
  HTTPS, so the stylesheet and the fonts inside it were saved with http://
  addresses and emedemuro.es lost its fonts. The stylesheet is now linked
  without a scheme and the fonts are referenced relative to it; copies saved
  with http:// are made again.

## [2.1.1] - 2026-11-12

### Fixed
- **Scripts from unrecognised services never loaded, even after "Accept
  all".** The blocker tagged them `data-category="unknown"`, a category the
  banner never offers, so they stayed `text/plain` for good. Trustindex
  reviews on patriciamartinezpsicoterapia.com were an empty box. Such scripts
  are now released with marketing, as images and iframes already were.

## [2.1.0] - 2026-11-11

### Added
- **Same style for every button.** Data protection guidance asks that
  accepting cookies is not made more prominent than refusing them. A new
  setting under the banner colours, on by default, gives Accept all, Reject
  and Manage preferences the primary button style in both the banner and the
  preferences modal. It can be turned off per site.

## [2.0.1] - 2026-11-04

### Fixed
- **PHP warnings on every page.** The front-end configuration still read the
  flat `banner_*` keys that 1.5.0 moved into per-language texts, so sites
  upgraded from earlier versions printed "Undefined array key banner_title"
  (and six more) wherever `display_errors` was on. The texts now come from the
  banner's default language.

## [2.0.0] - 2026-11-03

A major version because of what the plugin now does, not because anything
was removed: no setting, shortcode, hook or filter changed incompatibly.
Since 1.10 it classifies cookies by origin and type, places the declaration on
the policy page by itself, issues a Kit Digital compliance certificate, serves
Google Fonts locally, holds back trackers injected after load, keeps the
consent log working behind caches and proxies, learns the real cookies from
visits, checks itself weekly, alerts by email and reports to the agency.

### Fixed
- **Banner text could be unreadable.** Colours are taken from the site's
  theme, and emedemuro.es showed its body text in #bababa on white (1.9:1).
  Text colours are now adjusted to at least 4.5:1 against their background,
  keeping their hue, and primary button backgrounds are darkened under their
  text; colours that already pass are left as they are.
- **The cookie table headings were always Spanish** (and "Duracion" without its
  accent). They follow the banner's language.
- **The blocker served large pages unprocessed.** A rewrite pass that hit PCRE's
  backtrack limit returned nothing and the page went out with every script it
  should have held. The limit is raised for the rewrite and restored after.

### Changed
- The banner's two MutationObservers watched every change on the page for the
  whole visit. One now stops when the banner appears, the other is scoped to
  the banner and stops when its icons are in place.

### Added
- Tests for the consent log's handling of anonymous input (categories,
  client address behind Cloudflare and proxies) and for the contrast fix.

### Known limitations
- Most of the administration screens are still in English with partial
  translations; the visitor-facing text is fully translated.
- IAB TCF v2.3 and Google CMP certification are not supported. They are needed
  only by sites that run AdSense, Ad Manager or AdMob in the EEA; Google
  Analytics and Google Ads work with the Consent Mode v2 signals the plugin
  sends.

## [1.14.0] - 2026-11-03

The declaration used to be as good as the last time someone looked at it.
The scanner fetches pages from the server and never runs JavaScript, so it
missed every cookie a script writes, and nothing ran it again or told anyone
when a site changed.

### Added
- **Cookies reported by real visits.** After consent, at most once a week per
  browser and ten seconds after the accepted scripts have run, the browser
  sends the names of the cookies and `localStorage`/`sessionStorage` keys it
  holds for the site. Names only: anything shaped like a value is refused on
  the server. Anonymous endpoint, rate-limited per visitor address, capped at
  60 names a report; can be switched off.
- **Found cookies join the declaration.** Recognised cookies the built-in
  declarations do not cover are added to the policy table and the banner under
  their category; storage keys are declared as such. Unclassified ones are
  left out until classified. Adding one raises the policy revision, so
  visitors are asked again.
- **Weekly check** (`piensa_cookie_consent_weekly_check`): runs the server
  scan, re-runs the certificate's compliance checks, and emails the alert
  address once about every new unclassified cookie or third-party host, and
  when the checks newly fail. A visitor reporting an unclassified cookie
  brings a check forward to within the hour.
- **Agency monitoring.** `GET /wp-json/piensa-cookie-consent/v1/status`
  answers with the version, the compliance result and checks, unclassified
  cookies and hosts and the consent counts, to requests carrying the site's
  token in `X-PCC-Token`. An optional webhook receives the same JSON after
  every check, signed in `X-PCC-Signature` (HMAC-SHA256 with the token).
- **Monitoring page** for the alert email, the webhook, the token, the last
  and next check, and running the check on demand.

## [1.13.0] - 2026-11-03

From an audit of the plugin against a live site (emedemuro.es) and the AEPD
cookie guidance. Every item below is a way a site could install trackers or
lose its proof of consent without anyone noticing.

### Fixed
- **Google Fonts reached Google before consent.** fonts.googleapis.com was
  listed as a technical host and never blocked; Bricks loads its fonts from
  there on every page. Stylesheets and `@import`s are now replaced with copies
  downloaded once into the uploads folder, and `dns-prefetch`/`preconnect`
  hints to Google are removed. A stylesheet not cached yet is removed from the
  page and fetched by a background job, rather than left to reach Google.
- **Scripts injected after load went straight through.** The blocker only
  rewrites the HTML the server sends. A new inline script, first in `<head>`,
  guards `appendChild`, `insertBefore` and `append`: scripts, iframes and
  pixels on hosts the blocker would hold are neutralised the same way and
  released when their category is accepted.
- **`_ga` survived a refusal on `www.` sites.** It lives on the registrable
  domain; deletion tried only the host. Deletion now covers the host and every
  parent domain the browser accepts cookies for.
- **The consent log stopped recording on cached pages.** Its nonce was cached
  into the HTML and expired; every request after that was a silent 403. The
  anonymous endpoint no longer uses one: a rate limit, a consent-id format
  check, a whitelist of categories, the server's own time and same-site URLs
  do that job.
- **Behind Cloudflare or a proxy the log stopped after 20 consents an hour**,
  because every visitor shared the proxy's address. The limit now applies to
  the real visitor address, with a much higher ceiling per connecting address.
- **The declaration used the request's Host header**, so a forged header could
  reach the published policy and the deletion rules. It uses the site address.

### Changed
- Consent Mode defaults include `wait_for_update: 500` and
  `ads_data_redaction`; `url_passthrough` follows a setting. A returning
  visitor's stored choice is sent as an `update` immediately, before any tag,
  instead of after DOMContentLoaded.
- The policy revision rises by itself when the set of declared cookies
  changes, so visitors are asked again. Rewording a description does not count
  as a change.

## [1.12.0] - 2026-11-03

Follows the Kit Digital correction request for emedemuro.es: the plugin was
fixed in 1.11.0, but the site still had to prove it, and the policy page still
did not show the declaration.

### Added
- **Kit Digital compliance certificate** (Piensa Cookie Consent → Certificado
  Kit Digital). Ten checks against the live site — banner shown in Spain,
  refusing as easy as accepting, prior blocking and Consent Mode defaults,
  policy published (fetched as a visitor gets it), cookies defined by origin
  and type, every declared cookie with origin, purpose and duration, nothing
  detected left unclassified, consent withdrawal, consent log and privacy
  policy — with the evidence for each. The form keeps the file data
  (beneficiary, NIF, agreement, voucher, procedure, digitising agent,
  requirement) and generates a printable document with a SHA-256 fingerprint,
  to save as PDF and upload under "Ampliación de documentación".
- **The declaration is placed on the policy page by itself** when the page
  lacks it: after a leftover CookieYes `.cky-banner-element` link, closing its
  paragraph, or else right after the first `<h1>`. It works on the finished
  HTML because Bricks' text element never passes through `the_content`.
  Builder canvases are skipped so the generated markup is never saved into
  the page.
- `Piensa_Cookie_Consent_Consent_Log::count_by_choice()`.

### Fixed
- **The policy came out in English for administrators with an English
  profile**, inside page builders, on Spanish sites. It is now always rendered
  in the banner's default language.
- Leftover CookieYes "Configurar consentimiento" links were dead text; they
  now open the preferences panel.

## [1.11.0] - 2026-11-03

Found when a Kit Digital review asked a site to define its cookies "by origin
and type (first-party, third-party, technical, analytics, advertising)".

### Fixed
- **The preferences panel did not say whose each cookie was.** It listed
  name, domain, purpose and duration, but not origin. It now has an Origin
  column.
- **Google Analytics cookies were labelled first-party** in the policy table,
  because `_ga` is stored on the site's own domain. Origin now follows who
  manages the cookie: a declared cookie with a `provider` (Google, Meta,
  Stripe) is third-party wherever it is stored.
- **Button labels were cut with an ellipsis** in the banner and the
  preferences panel ("Gestionar prefer…"). Buttons now grow to fit their
  label and wrap to a new row instead, the box layout is wider, and phones
  show one button per row.

### Added
- The `[piensa_cookie_consent_policy]` shortcode opens with the definitions
  the review asks for: cookies by origin (first-party, third-party) and by
  purpose (technical, analytics, advertising).
- A `provider` key for declared cookies, and `origin` / `origin_label` on
  every cookie returned by `get_cookie_definitions()`.

## [1.10.0] - 2026-10-13

Found when a Kit Digital review rejected a shop for setting non-technical
cookies before consent.

### Fixed
- **WooCommerce's order attribution set seven cookies before the visitor had
  answered the banner, and kept them after Reject.** Order attribution, on by
  default since WooCommerce 8.5, loads Sourcebuster.js, which writes
  `sbjs_migrations`, `sbjs_current`, `sbjs_current_add`, `sbjs_first`,
  `sbjs_first_add`, `sbjs_udata` and `sbjs_session` on the first page view.
  They come from the site's own domain, and the blocker works by third-party
  host, so nothing ever held them back. WooCommerce only ties them to consent
  when the separate WP Consent API plugin is installed. Now the
  `wc_order_attribution_allow_tracking` filter starts every page with
  attribution off — the same answer for every visitor, so pages stay safe to
  cache — and a small script after WooCommerce's turns it on through
  `wc_order_attribution.setOrderTracking()` once the visitor has accepted
  marketing cookies, or off again, deleting the cookies, when they withdraw.
  Where no banner is shown, WooCommerce is left alone.
- **Google Analytics cookies were missing from the policy table** whenever
  the tag was added without one of the two plugins the declaration checked
  for. A tag in the header, a snippet or a theme option sets the same cookies.
  They are now declared whenever the blocker has recorded a Google Analytics
  host.

### Added
- WooCommerce's cookies in the declaration the visitor reads — the policy
  table, the preferences panel and the list cleared on withdrawal: the cart
  and session cookies as necessary, the attribution cookies as marketing, and
  `__stripe_mid` / `__stripe_sid` as necessary when the Stripe gateway is
  active.
- The scanner recognises `sbjs_*` as marketing and WooCommerce's cart and
  session cookies as necessary, instead of listing them as unknown.
- `piensa_cookie_consent_cookie_definitions` filter, to add or change the
  cookies declared to the visitor.
- Tests for the integration: attribution off while the banner is in charge and
  left alone where it is not, the bridge listening for both consent events,
  and every declared cookie carrying a name, domain, purpose and duration.

## [1.9.3] - 2026-09-30

Found while looking into why updates were not appearing: they never could
have.

### Fixed
- **Every site has been silently rejecting every update, since signature
  checking was added.** "Require a valid signature" defaults to on, and no
  site has ever had a public key to check one against — the field defaults
  to empty, and nothing filled it in. `verify_signature()` has nothing to
  verify without a key, so it always returned false, and `check_updates()`
  always stopped there. Every version this project has shipped reached a
  production site only because it was installed by hand; the update mechanism
  itself has not delivered one. The matching public key is built into the
  plugin now, the same way the manifest address already was, so verification
  works without any per-site configuration — while a site is still free to
  turn signature checking off, or supply its own key instead.

### Added
- **Automatic updates.** This plugin now answers WordPress's own
  `auto_update_plugin` filter for itself, so once a site's update check finds
  a new, verified release, WordPress installs it without anyone clicking
  Update — the same as switching on "Enable auto-updates" from the Plugins
  list, done once from here rather than on every site. A new setting,
  defaulting on, controls it; nothing here bypasses the checksum or signature
  check, or a host's own decision to disable automatic updates entirely.
- Six tests: the built-in key verifying a real signature made with the private
  half now held only as a repository secret, a tampered signature still being
  rejected, signature checking still being switchable off, and the auto-update
  filter answering only for this plugin's own update object.

## [1.9.2] - 2026-09-29

### Fixed
- **"Check Again" on Dashboard → Updates did nothing for six hours.**
  WordPress's own link there points at `update-core.php?force-check=1`, meant
  to bypass every cache in the chain and show what is really available right
  now. This plugin's own six-hour cache sat in front of that regardless of how
  `check_updates()` got invoked, so clicking the button showed the same stale
  verdict it showed before — indistinguishable, to the person clicking it, from
  the button doing nothing at all. `force-check` now bypasses the cache and
  makes a fresh request; an ordinary check goes on being cached as before.

## [1.9.1] - 2026-09-29

### Added
- Retention periods for `_ga`, `_gid`, `_fbp` and `fr` are now checked daily
  against Cookiedatabase.org, the shared database Complianz and other consent
  tools already read from, and shown instead of the plugin's own hardcoded
  figure when an answer comes back. A failed lookup of any kind leaves the
  built-in figure in place. Off by default is not an option that makes sense
  here — there is a filter, `piensa_cookie_consent_sync_retention`, to turn it
  off for a site that would rather not make the outbound request.
- Diagnostics reports when this last ran, for the same reason the update
  channel does: a sync that never fires is silent, and looks exactly like one
  with nothing new to report.
- Twelve tests of the sync's failure modes: a network error, a malformed
  response, a server error, a cookie the database has never heard of. Each one
  must leave the built-in figure standing rather than showing nothing.

### Note
Investigated whether Cookiedatabase.org's API could also resolve newly
discovered *hosts* automatically, which would have caught something like the
Stripe blocking incident in 1.9.0 without a manual list entry. It cannot: the
public API resolves by cookie *name*, with no reverse lookup from a hostname to
a service. This release only keeps the retention text of cookies already
declared by name from going stale; it does not change how unrecognised hosts
are categorised.

## [1.9.0] - 2026-09-28

Found on a live shop: the checkout could not take a payment.

### Fixed
- **Payment scripts were being blocked.** `js.stripe.com` was served as
  `type="text/plain"` on the checkout, the cart and every product page, because
  the category map had only `analytics` and `marketing` in it — so a payment
  gateway fell through to "unrecognised third party" and was treated as
  marketing. Stripe's script is what draws the card fields, so the shop could
  not take money from anybody who had not accepted marketing cookies. Nothing
  about it looks like an error: the page renders, the banner behaves, and the
  orders simply do not arrive.
- **reCAPTCHA was being blocked** along with it, and with it the protection on
  every contact form. It is served from the same hosts as Google Maps, which are
  categorised as marketing, so the host alone could not tell them apart. It is
  now recognised by its path.

### Added
- A `necessary` category, listing payment gateways and fraud checks: Stripe,
  PayPal, Redsys, Paycomet, Addon Payments, Adyen, Braintree, Checkout.com,
  Klarna, Mollie, Square, SumUp, Worldpay, Amazon Pay, Google Pay, Apple Pay,
  Revolut, Cloudflare Turnstile, hCaptcha and Friendly Captcha. These are never
  blocked, and deliberately not a setting: the allowed-domains list is editable,
  and a checkout that breaks because of a tidy-up in a settings screen is not a
  good trade.
- `piensa_cookie_consent_essential_hosts`, for a gateway the plugin has not
  heard of.
- Eighteen more hosts in the technical list that seeds a new install's allowed
  domains — Font Awesome kits, Adobe Fonts, Bunny Fonts, bootstrapcdn mirrors,
  DataTables, Tailwind, video.js, Plyr and the WordPress.com image and asset
  hosts. All serve assets and set no cookies.

## [1.8.1] - 2026-09-28

### Added
- `piensa_cookie_consent_allowed_domains` and
  `piensa_cookie_consent_blocked_domains`, filters over the two domain lists.
  They were a per-site setting only, so an agency reaching the same conclusion
  about the same host across thirty sites had to open thirty settings screens.
  The decision now fits in one must-use plugin. Documented in the README.

## [1.8.0] - 2026-09-18

Weight, requests and languages.

### Fixed
- **A request to admin-ajax.php on every page view.** The consent log was
  written from the callback that fires on every page load once consent exists,
  not only when a decision was made. Every visitor who had accepted sent an
  uncached POST — which loads the whole of WordPress — on every page they
  opened, and the log filled with a row per page view rather than per decision.
  Decisions are recorded once now; a decision the server never acknowledged is
  retried on the next page load, so nothing is lost to a failed request.
- **The retention periods were shown in English on Spanish sites.** `2 years`,
  `24 hours` and `1 minute` went into the cookie declaration in 1.7.0 without
  reaching the catalogues. There is a test now that fails when a string the
  visitor reads has no translation.
- A Spanish string still described the plugin by its previous name.

### Changed
- **The plugin's own CSS and JavaScript are minified**, halving the JavaScript
  (28.4 KB to 14.0 KB) and taking about 30 KB off a page load in total. The
  readable source ships alongside and is what `SCRIPT_DEBUG` serves, and CI
  rebuilds the minified copies and fails if they are stale.
- **Both scripts are deferred**, so they no longer block the parser where they
  sit. They still run before `DOMContentLoaded`, which is what the front-end
  script waits for.
- **Third-party discovery respects its own throttle.** It ran three more passes
  over the whole document on every request so a new host could be recorded
  immediately, charging every visitor for the administrator's convenience. It
  runs once an hour, like the write it feeds.

### Added
- German and French catalogues covering everything the visitor reads. The
  administration screens stay in English in those two languages; Spanish is
  complete.
- Tests for the geographic gate, the upgrade path and which copy of an asset is
  served — 307 assertions in PHP and 12 in JavaScript, up from 172 and 8. Each
  test file now runs in its own process, so one file's stubs cannot collide with
  another's.
- `composer audit` and `npm audit` run in CI.

### Removed
- The readme announced four screenshots that were never in the package, which
  left an empty tab on the directory listing. They will come back with real
  ones taken from an install.

## [1.7.1] - 2026-09-17

The agency build has never checked for an update on any site.

### Fixed
- **The update channel was empty on every install.** The address of the manifest
  appeared only as the settings field's placeholder — grey text that reads
  exactly like a value already in use — while the stored setting defaulted to an
  empty string. `get_update_url()` returned nothing, `check_updates()` returned
  before making a request, and the site went on reporting itself up to date.
  A channel that is never consulted is indistinguishable from one with nothing
  to report, which is why this survived several releases. The build now falls
  back to the published manifest, and the field explains that leaving it empty
  is what uses the official channel.

### Added
- `piensa_cookie_consent_update_url`, a filter over the manifest address, so a
  managed install can point somewhere else or opt out entirely.
- The update channel and the version last seen on it are reported in
  Diagnostics, so "no update available" can be told apart from "never asked".
- Tests covering the update check, including the unconfigured install that was
  the whole of this bug.

### Upgrading
Sites already running an earlier version have to be updated by hand once: the
code that knows where to look is the code being installed. From this version on
they will see new releases on their own.

## [1.7.0] - 2026-09-17

A hardening release. The blocker could take a whole site down, and did so on
sites built with Bricks; separately, the Google Analytics 4 session cookie was
neither declared to the visitor nor cleared when they withdrew consent.

### Fixed
- **The blocker could serve a completely blank page.** `preg_replace_callback()`
  returns null when PCRE reaches its backtrack limit, and that null was returned
  straight out of `process_html()` as the page body. Roughly a megabyte of
  markup after an unclosed iframe is enough to trigger it, which is an ordinary
  size for a page built with a visual builder. Every pass is checked now, and
  any failure serves the HTML unchanged: one unblocked script is a far smaller
  problem than a site that does not render.
- **The patterns that span an element body no longer backtrack.** They use an
  unrolled loop with possessive quantifiers, so the work is proportional to the
  number of tags rather than the number of characters, and the limit above is
  not approached on any realistic page.
- **The blocker rewrote visual builders' own editing screens.** Builders render
  the site on the front end, where `is_admin()` is false, so the buffer
  neutralised the editor's scripts and the builder would not load — with nothing
  to suggest the cookie plugin was responsible. Bricks, Elementor, Divi, Oxygen,
  Beaver Builder, Brizy, Breakdance, WPBakery, Visual Composer, Thrive, Zion and
  SiteOrigin are all recognised and left alone, as are feeds, REST responses,
  AJAX, WP-CLI, embeds and the customizer preview.
- **Tags written with single quotes were never blocked.** The patterns accepted
  double quotes only, so `<script src='https://…'>` reached the visitor
  untouched while the plugin reported it was blocking.
- **The GA4 session cookie was neither declared nor cleared.** GA4 names it
  after the measurement id — `_ga_G1AB2CD3EF` — so no literal name can match it.
  It was missing from the declaration the visitor reads, and withdrawing consent
  cleared `_ga` while leaving it in place, still identifying the visitor.
  Declared as a pattern now, and cleared as one.
- **Retention periods are the real ones.** `_ga` and `_ga_*` two years, `_gid`
  24 hours, `_gat*` one minute, instead of "not declared by the provider" for
  cookies whose duration Google documents. The AEPD asks for the retention
  period explicitly.

### Added
- `piensa_cookie_consent_should_block`, a filter to switch the buffer off for a
  single request, for builders and template engines this plugin has not heard of.
- Tests for the blocker's patterns, including a two-megabyte page, and for the
  wildcard cookie clearing.

## [1.6.3] - 2026-09-16

1.6.2 did not fix what it said it fixed. Checked properly this time, by
accepting on a live site and watching for the cookies: `_ga` and `_ga_…` were
still never written, because Analytics was still running in consent-denied
mode.

### Fixed
- **Every consent callback was reading the wrong argument.** The consent
  library hands `onConsent`, `onFirstConsent` and `onChange` a detail object —
  `{ cookie }` — and the plugin took that object for the cookie itself.
  `cookie.categories` was therefore undefined, and the four steps behind it all
  returned without doing anything: the Consent Mode update was never sent,
  blocked embeds were never released from behind their placeholder, the consent
  status shown on the page was never refreshed, and the consent log stored rows
  with no consent id, no categories and no timestamp — the three things that
  make it evidence.
- **The Consent Mode update was queued in a shape the Google tag ignores.**
  1.6.2 pushed a plain array onto the dataLayer. The tag recognises consent
  commands by the `arguments` object that `gtag()` pushes, and reads an array as
  an ordinary event: the update was accepted onto the queue and then discarded.
  It is queued as an `arguments` object now, which is what makes `_ga` appear on
  acceptance.

### Added
- A JavaScript test suite, `npm run test:js`, which loads the front-end script
  into a sandbox and inspects the command it queues. Both bugs above fail in
  silence — nothing throws, the banner behaves normally, and the only symptom is
  an Analytics report weeks later — so reading the queued command is the only way
  to catch them. It runs in CI, and it fails against 1.6.2.

## [1.6.2] - 2026-09-16

Found by accepting the banner on a live site and reading the dataLayer: there
was a `consent default: denied` and no `consent update` at all, and the
Analytics hit carried `gcs=G100` — measured as denied — after accepting
everything.

### Fixed
- **Consent Mode never sent its update.** `update_consent_mode()` guarded on
  `window.gtag`, and that function is defined by a tag which is itself blocked
  until consent is given. At the moment the visitor accepts, it does not exist,
  so the guard returned and the update was skipped for the rest of the page.
  Analytics went on measuring as denied — conservative, and wrong: the visitor
  had agreed. Now pushed onto the dataLayer, which is a plain array and works
  whichever of the two loads first.
- **The plugin blocked its own Consent Mode script**, for the same reason the
  configuration script was blocked in 1.5.0: it contains a `gtag()` call, and
  that is what the analytics rule matches on. So the denied default never ran
  either. Marked as the plugin's own, like the configuration script.

## [1.6.1] - 2026-09-16

### Fixed
- **The Spanish language block showed English.** Releases 1.0 to 1.5 set
  English as the source language, so the values sitting in the Spanish option
  keys of an install nobody had edited were English. The 1.6.0 migration
  compared them only against the new Spanish defaults, found them different,
  and concluded the site had chosen that wording — carrying English into the
  Spanish block.

  The migration now knows the defaults those releases shipped and rejects them,
  and a further step clears them from sites that already ran 1.6.0. Text the
  site genuinely wrote is untouched.
- The Languages tab still carried the subtitle explaining that Spanish was
  managed elsewhere, which stopped being true in 1.6.0.

### Added
- Tests for the banner text: that every language has a default for every
  field, that no Spanish default is its English counterpart — which is the bug
  above, stated as an assertion — and that an emptied field falls back rather
  than rendering blank.

## [1.6.0] - 2026-09-16

### Changed
- **Banner text is one thing now, in four languages.** Spanish lived in flat
  option keys edited on the Banner and Categories screens; English lived in the
  same keys with an `_en` suffix on a screen of its own. Two places to edit one
  string, and adding a third language meant a third suffix. Text now lives
  under `banner_text[<code>]` and is edited in one place, Spanish first,
  shipping pre-translated in Spanish, English, German and French. An empty
  field falls back to the shipped translation rather than rendering blank.

  Customised text is migrated across. Anything still at its old default is
  dropped, so those sites pick up the better wording.
- **The colour heuristic is less rigid.** It reduced any theme to its lightest
  and darkest colours, which on a palette built around a tinted surface and a
  brand accent produced a flat white banner with a black button — technically
  correct, and nothing like the site. A tinted light tone is now preferred when
  the theme has one, and the button label can be a palette colour rather than
  always pure black or white. The contrast floors are unchanged: the tint has
  to clear AAA for body text, the label AA on its button.

## [1.5.0] - 2026-09-16

Found by reading `window.PiensaCookieConsentConfig` on a live site and finding
it absent, while the blocker was plainly working.

### Fixed
- **The plugin was blocking its own configuration.** `wp_localize_script()`
  emits the settings as an inline script. That script declares the cookie
  names and domains of every service the plugin knows about — `_hj*`,
  `googletagmanager.com`, `connect.facebook.net` — because it has to, in order
  to describe them in the policy. Those are exactly the patterns the inline
  rules match on, so the blocker neutralised it.

  With no configuration, the front-end script fell back to its defaults: the
  preferences dialog offered only the necessary category, with none of the
  site's text, colours or policy links. Everything else worked, which is why
  this read as the banner being unconfigured rather than as a bug.

### Added
- Forget a single domain or a single cookie, rather than only clearing the
  whole list. Forgetting a domain also drops the cookies recorded against it
  and any manual category override, so nothing survives to reappear.

## [1.4.2] - 2026-09-16

### Fixed
- **The release package is now reproducible.** It embedded file modification
  times, so two builds of identical code produced different bytes and
  different checksums. Since the update manifest publishes a checksum of the
  package, any rebuild invalidated a manifest that was otherwise still
  correct — and the updater then refused a download that was perfectly good.
  Caught by actually downloading the published package and checking it against
  the published manifest, which did not match. CI now builds twice and fails
  if the results differ.

## [1.4.1] - 2026-09-16

### Added
- **Updates from GitHub for the agency build.** Each release now publishes a
  static JSON manifest to GitHub Pages describing the newest version, where its
  ZIP is and its SHA-256 checksum. The updater already polled a URL of exactly
  that shape, so this needed no plugin code: point a client site at the
  manifest and it updates itself. Signing is wired up too, and used when the
  repository holds a signing key.
- Releases carry **both packages** under distinct names. Only the agency one
  has the updater, and a site that updated to the wp.org package would have
  silently stopped receiving updates.

## [1.4.0] - 2026-09-15

Prompted by a question the plugin could not answer: a domain appeared in the
scan results that was nowhere in the site's markup, and nothing in the report
said where it had come from.

### Added
- The scanner records the page each domain was found on, shown as a column and
  linked. A domain nobody recognises is otherwise a dead end.
- A button to clear the discovered list. It only ever grew, so an entry could
  outlive the page that introduced it by any amount of time.

### Fixed
- Host comparison normalises `www` in the scanner and the blocker too. A site
  addressed as example.com whose markup writes www.example.com was recording
  itself as a third party. The same fix went into the crawler in 1.3.2; these
  are the two places it was still missing.

## [1.3.2] - 2026-09-15

Reported from a live site: "Scan now" found nothing, while the in-browser
audit did.

### Fixed
- **The crawler was reading sitemaps, not pages.** A sitemap index lists other
  sitemaps; the scanner put those URLs straight into the crawl queue and looked
  for script tags in XML. Nothing was found, and because the queue was not
  empty the fall back to the home page never ran either — so a site with Yoast
  or RankMath scanned clean however many third parties it loaded. The index is
  now followed one level down, `wp-sitemap.xml` is recognised, and the home
  page is always in the queue.
- Host comparison normalises `www`. A sitemap listing `www.example.com` on a
  site whose home_url() is `example.com` made every URL look like someone
  else's, and the SSRF guard added in 1.2.0 discarded them all.
- A second copy of the plugin now produces an admin notice naming both
  folders. Two copies declare the same classes, and the fatal error that
  results names a class rather than the problem.
- The diagnostics report contradicted itself, saying no domain activated a
  category while the category was shown. A category has two independent
  routes — a detected plugin or a scanned domain — and only one was reported.

## [1.3.1] - 2026-09-15

Installing the plugin on a real site turned up behaviour that reading the code
did not explain. This release makes that state visible rather than guessing at
it again.

### Added
- A **Diagnostics** section under Health: which categories the banner is
  offering and what decided that, whether the consent table exists and how many
  records it holds, what the scanner has found, the database engine in use and
  which build is installed. Plus the same report as plain text, to paste into a
  support thread.

### Fixed
- The scanner table headings and the in-browser audit messages were still
  hardcoded in Spanish.

## [1.3.0] - 2026-09-15

### Added
- **Colours from the theme's own palette.** A button under Appearance reads
  `wp_get_global_settings()` and fills the banner colours in. Parsing the
  theme's CSS was the alternative and is a poor one: colours live in custom
  properties, preprocessor output and media queries, and picking "the brand
  colour" out of CSS text is guesswork that shows up directly in the banner.
  The palette is the theme's own declaration of the same thing.

  Slugs vary between themes, so a named slug wins when present and relative
  luminance decides otherwise, which keeps the result sensible on a palette
  using names the plugin has never seen. Contrast is checked throughout: the
  button label is black or white by WCAG luminance, and an accent that does not
  reach 3:1 against the background is passed over even when its slug says it is
  the accent — a theme can call a pale tint "accent-1", and on a button over a
  near-white panel that reads as no button at all.
- **A test suite**, run on both supported PHP versions in CI. It covers the
  colour logic against real theme palettes, and caught a normalisation bug in
  three-digit hex colours before release.

### Changed
- Two more admin strings that were still hardcoded in Spanish.

## [1.2.1] - 2026-09-15

Found by running the plugin in WordPress Playground rather than reading it.

### Fixed
- The consent log read as permanently empty under the SQLite integration.
  `SHOW TABLES LIKE` is MySQL syntax; SQLite answers nothing, so every read
  concluded the table was missing and every write was skipped. The table is now
  recorded in an option at creation, which also takes a query out of each read
  and each write.
- The consent log status in the dashboard was hardcoded in Spanish and printed
  without escaping.

## [1.2.0] - 2026-09-15

Findings from a security and scalability review.

### Fixed
- **Page caching could release blocked scripts to visitors who never
  consented.** `get_allowed_categories()` read the consent cookie, so the
  generated HTML differed per visitor. Any page cache — and most production
  sites run one — stores what the first visitor generated and serves it to
  everyone. The server now blocks unconditionally and the front-end script
  releases what the visitor accepted, which is how the bundled library is meant
  to work. Consent Mode always declares the denied default for the same reason,
  and because that is what Google documents.
- **An UPDATE against `wp_options` on every front-end request.** Third-party
  discovery rewrote `last_seen` each time. It now writes only for an unseen
  host or once an hour, and caps the stored list at 500 entries.
- The sitemap crawler followed any URL a `<loc>` element named, including
  addresses that are not the site's. An entry pointing at an internal address
  would have been fetched and its cookies stored.
- The public consent endpoint had no rate limit and no size cap on its JSON
  fields. It is public by necessity and its nonce is shared by every anonymous
  visitor, so it was a way to fill the database.
- The CSV export stopped at 1000 records without saying so.
- `get_settings()` re-read the option and a file from disk on every call, of
  which there are many per request.

### Added
- A retention period for consent records, two years by default, purged daily
  and cleared on deactivation.
- A health check warning for the one case the fix above does not cover:
  geo-targeting decides per visitor whether the banner runs at all, so with a
  page cache in front the first version generated is served to everyone.

## [1.1.0] - 2026-09-15

Closes the gaps between what the plugin did and what an ePrivacy consent
requirement actually asks for.

### Changed
- **Unrecognised third parties are blocked by default.** `should_block_category()`
  let anything it could not classify through, so a third-party script the plugin
  had no entry for ran before the visitor chose. Unclassified third parties are
  now treated as marketing and held back until that category is accepted.
  First-party resources are unaffected, and a technical exceptions list —
  pre-filled with asset CDNs and font providers — keeps layout intact.
- The cookie policy table now states first- or third-party origin, and gives
  real retention periods. `'variable'` is not a retention period.
- Policy table headings are translatable; they were fixed in Spanish.

### Added
- The banner links to the cookie policy and privacy policy. Both URLs were
  already configurable and passed to the front end, but the footer that should
  have rendered them was empty.
- The policy explains how to accept, refuse and withdraw consent, and embeds
  the review button. Being able to withdraw is not the same as saying how.
- The plugin declares its own consent cookie, which the policy omitted.

## [1.0.0] - 2026-09-15

First release in the WordPress.org plugin directory. The plugin was previously
distributed privately as *PW Cookie Monster*.

### Added
- WP Consent API integration, so other plugins can query the consent state
  instead of shipping a banner of their own.
- `uninstall.php`, which removes options and drops the consent log table,
  multisite included.
- Automatic migration of settings, detected cookies and the consent log from
  the `agency_shield_cmp_` prefix used up to 0.5.8.
- Continuous integration: coding standards, static analysis, Plugin Check
  against the real release package, and a deploy workflow to the plugin
  directory.

### Changed
- Renamed to **Piensa Cookie Consent**. The previous name used a third-party
  trademark, which the plugin directory does not accept.
- Consent reading is centralised in one class with proper sanitisation, rather
  than duplicated across the blocker and Consent Mode.
- Every user-facing string is now translatable, with English as the source
  language and a Spanish translation included.

### Removed
- The Font Awesome CDN dependency. The four icons in use are now inline SVG
  from Lucide, so the plugin loads nothing from a third-party server.
- The self-hosted updater is excluded from the WordPress.org package, which
  guideline #8 requires. The agency build still carries it.

## [0.5.8] - 2026-01-30

See `readme.txt` for the history of releases before the rename.
