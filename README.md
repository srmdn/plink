# plink

Self-hosted and production-ready.

A link shortener, bio-link page, and article publisher that can stay minimal or grow into a public catalog. No prefix, no bloat — `yourdomain.com/my-link` goes straight to the destination.

```
yourdomain.com/shopee-referral  →  https://shopee.com/...?ref=xxx
yourdomain.com/tokopedia-promo  →  https://tokopedia.com/...
```

## Contents

- [Features](#features)
- [Stack](#stack)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Security](#security)
- [Documentation](#documentation)
- [Public storefront](#public-storefront)
  - [Catalog and navigation](#catalog-and-navigation)
  - [Site identity and public features](#site-identity-and-public-features)
  - [Program status and offer links](#program-status-and-offer-links)
  - [Product detail pages and WhatsApp](#product-detail-pages-and-whatsapp)
  - [Notices and caching](#notices-and-caching)
  - [Rolling back after using unlisted links](#rolling-back-after-using-unlisted-links)
- [Writing articles](#writing-articles)
- [Admin dashboard](#admin-dashboard)
  - [Analytics dashboard](#analytics-dashboard)
- [SEO and social sharing](#seo-and-social-sharing)
  - [Public address and editable copy](#public-address-and-editable-copy)
  - [Automatic catalog item previews](#automatic-catalog-item-previews)
- [Build](#build)
- [Contributing](#contributing)
- [License](#license)

## Features

- Native articles — write, preview, and publish Markdown articles on your own site
- Clean slugs — no `s/` prefix
- Click analytics — date-aware source reports, a last 30 days chart, and
  referrer breakdowns
- Strategy analytics — compare clicks by provider, channel, campaign, or slug
  with period filters, share charts, and provider ranking
- Offers — one public card per product, promotion, service, article, or project,
  with multiple channel-specific tracking slugs grouped and filterable by channel
  or campaign
- Offer lifecycle — manage active, paused, and ended programs across all their
  slugs, with shared visitor notices and optional fallback redirects
- Notice analytics — count notice views separately from redirect clicks
- Categories — organize links with filterable labels
- Public catalogs — search and paginate offer cards and standalone resource links
- Storefront — mobile-first layout that widens on desktop, bottom navigation,
  unified catalog search, services, articles, and browser-local favorites
- Dark mode — the storefront and admin follow the system color-scheme preference
  while keeping the configured accent color
- Catalog types — products, referrals, services, resources, articles, and projects
- Optional product detail pages — add a price, product type, details, and
  fulfillment information, with an optional WhatsApp ordering button. Detail
  pages use the item slug and record page views separately from other clicks
- Project listing — a Portfolio section and `/offers?view=projects`; project cards
  link straight to their URL, like article cards
- Feature toggles — Settings → Public features with preset modes (full catalog, bio
  link, or shortener-only) or per-feature switches; disabled features leave the
  navigation and their URLs return 404
- Storefront settings — edit the public name, description, hero and service copy,
  affiliate disclosure, logo/favicon/avatar, social and support links, SEO and
  share image, public address, feature toggles, and independent public/admin
  accent and background colors (stored in SQLite)
- Contact button — a configurable floating button on public storefront pages,
  shown when enabled with at least one channel; reorderable channels (WhatsApp,
  Telegram, email, or any URL) may use Plink slugs that stay out of public
  resource listings
- Item images — upload PNG/JPEG/WebP (max 5 MB, 25 MP) or reference a URL; no
  image shows a typographic mark derived from the item title
- Media library — list uploaded images with their size, modification time, and
  whether anything still references them; orphaned files are cleaned up after
  48 hours
- Featured picks — up to three manually scrollable cards, separate from the grid
- Channel attribution — each offer slug tracks its own clicks while the public
  card redirects straight to its affiliate destination
- Dashboard metrics — see link counts and total clicks at a glance
- Link management — search, filter, copy, export, edit, pause, and review analytics
- Source overview — see referrers across all links as well as per-link breakdowns
- Single binary — no runtime, no Docker required
- Self-hosted — your data stays on your server

## Stack

- **Go** — standard library HTTP server
- **SQLite** — one file database (`modernc.org/sqlite`, no CGo)
- **HTML/JS** — bundled assets need no npm at runtime; rebuilding the article editor requires Node.js and npm

## Quick start

**Requires Go 1.26.11+**

```bash
git clone https://github.com/srmdn/plink
cd plink
cp .env.example .env
# edit .env — set ADMIN_PASSWORD (required, no default)
go run ./cmd
# open the admin login path in your browser
```

With the default `ADDR=:8080` and `ADMIN_PATH=admin`, the admin login is at
`http://localhost:8080/admin/login`; the dashboard is at `/admin`. Set
`ADMIN_PATH` to use a different path.

For a private local development instance, set `APP_ENV=development`,
`ADDR=127.0.0.1:8080`, and `DEV_NO_AUTH=1` to open the dashboard without signing
in. An admin password is still required for normal authentication. This option
is off by default and refuses to start outside development or on a non-loopback
listener; forwarded requests and non-local hostnames do not receive the bypass.
CSRF protection remains enabled. Do not use this mode on shared machines, with
a reverse proxy, or with production data: other local processes can access it.

The default listener binds all interfaces on port 8080. Set
`ADDR=127.0.0.1:8080` for local-only access. Reverse-proxy headers
(`X-Real-IP`, `X-Forwarded-For`, and `X-Forwarded-Proto`) are trusted only when
the request arrives over loopback. Run the proxy on the same host for client-IP
forwarding; when it runs elsewhere, set `PUBLIC_URL` so canonical URLs stay
correct. When a proxy or CDN fronts the app, bind the listener to loopback and
restrict the origin to that proxy's egress ranges; restore the client IP at the
proxy so per-IP limits and logs stay accurate.

## Configuration

Plink reads configuration from `.env` when it starts. Set `APP_TIMEZONE` to an
IANA timezone name to control the calendar-day boundaries used by analytics:

```env
APP_TIMEZONE=Asia/Jakarta
```

The default is `UTC`, which keeps a fresh installation predictable across
servers. Use the timezone for the people who operate the instance. The setting
controls the dashboard date filter, daily click export, last-30-days chart, and
last-click display. It does not change the Unix timestamps stored in SQLite.

`SITE_NAME` and `SITE_DESC` provide the initial public storefront identity.
Values saved later from the admin Settings page are stored in SQLite and take
precedence for public pages.

The remaining variables are documented in [`.env.example`](.env.example):
`ADDR` and `DB_PATH` (listener and SQLite path), `ADMIN_PATH` (custom admin
path), `PUBLIC_URL` (canonical origin fallback), `UPLOADS_DIR` (image storage),
`APP_ENV` (`production` enables secure cookies), and the opt-in analytics
variables `ANALYTICS_SCRIPT_URL`, `ANALYTICS_WEBSITE_ID`, and
`CLOUDFLARE_INSIGHTS`.

## Security

- **Admin sessions** — stored in SQLite as token hashes, so a restart or deploy
  does not sign the operator out; the session lifetime is 24 hours
- **CSRF protection** — double-submit cookie token bound to the admin session on
  all authenticated state-changing requests; a token stays valid across admin
  tabs
- **Rate limiting** — login attempts capped at 5 per IP per 15 minutes
- **Admin password** — required; use at least 12 characters (Plink warns if
  shorter)
- **Secure cookies** — set `APP_ENV=production` to enable `Secure` flag (HTTPS only)
- **Security headers** — CSP, HSTS, X-Frame-Options, and more applied automatically.
  The CSP allows scripts only from the site itself or with a per-response nonce;
  inline scripts and event handlers have been removed from admin pages
- **Cache safety** — authenticated admin and API responses use `Cache-Control: no-store`
- **URL validation** — only `http`/`https` redirect targets accepted
- **No third-party tracking by default** — the binary ships with no analytics or
  external scripts. Operators who want visitor analytics on the public pages can
  set `ANALYTICS_SCRIPT_URL` (and optional `ANALYTICS_WEBSITE_ID`); that exact
  origin is then allowed through the Content-Security-Policy automatically. A
  self-hosted instance never loads anyone else's analytics.

## Documentation

- The in-app **Guide** (header and Settings) covers the admin workflows.
- [CHANGELOG.md](CHANGELOG.md) records releases, behavior changes, and schema history.
- [CONTRIBUTING.md](CONTRIBUTING.md) covers checks, code style, and migrations.
- [.env.example](.env.example) lists every configuration variable.

## Public storefront

### Catalog and navigation

Plink uses a mobile-first storefront that widens on desktop, with a bottom
navigation that adapts to the enabled features: Home, Catalog, and Favorites,
plus Projects and Services when those features are on (see **Public features**
below). The public catalog at `/offers` searches both available offer cards and
standalone resources.
Category and provider filters persist during search and pagination. `/links`
remains the resource catalog. Favorites are stored in the visitor's browser
without login; unavailable items are omitted from the favorites page. Articles
render in a Reading section (`/offers?view=articles`) and projects in a Portfolio
section (`/offers?view=projects`); catalog cards link to their destination or
product detail page. Native articles are hosted at `/a/<slug>`.

Admin uses Links, Catalog, Articles, Analytics, and Settings in its navigation.
The Guide is available from the header and Settings. Catalog items have an explicit
product, referral, service, resource, article, or project type; services appear in
the Services section and articles in the Reading section. Legacy standalone links
categorized as Service, Services, or Jasa also appear in the Services section.
Existing offers default
to referral during migration; review their types before publishing. Item type is
separate from category and program status.

### Site identity and public features

Settings controls the public name, description, referral disclosure, featured
pick visibility/limit, and independent public/admin accent and background colors.
The default palette follows Geopolitics: warm paper, dark ink, red accent, and
green supporting details. Public and admin pages also follow the system
dark-mode preference; the accent color stays as configured. Colors accept
six-digit hex values. Use a light background and a contrasting accent; a saved
palette whose accent and background fall below a 4.5:1 contrast ratio shows a
warning, and the settings are still saved. Featured picks scroll manually and
are not repeated in the homepage grid. Clicking a card still records its
homepage slug's redirect click. Browsing catalogs and saving favorites do not
record clicks.

Settings → **Public features** controls which public surfaces exist. Choose a preset
(**Full catalog**, **Bio link**, or **Link shortener only**) or toggle features
individually: public homepage, catalog, services, articles, projects, resources,
profile, support buttons, favorites, and the floating contact button. Disabled
features disappear from the navigation and their URLs return 404, while
short-link redirects keep working; the root becomes a minimal page when the
storefront is off. These settings are stored in SQLite; defaults keep existing
installs unchanged. See [CHANGELOG.md](CHANGELOG.md) for schema history.

### Program status and offer links

Program status controls every active slug attached to an Offer. Paused,
upcoming, and ended programs show one shared visitor notice; expired programs
also show a notice by default. End dates include the whole day in
`APP_TIMEZONE`. Add a message, official source, status effective date, and last
verification date in the Offer editor. These dates record context; only the
start and end dates schedule availability.

For previously published standalone links, select **use an existing standalone
link** when creating an Offer. Its slug, destination, and click history stay
unchanged. Attach other existing slugs in the Offer editor; their channel and
campaign labels remain intact. Only active standalone links can be attached,
and links already owned by another Offer cannot be reassigned this way.

Choose an automatic fallback redirect explicitly if the destination remains
appropriate after a program ends. Existing offers with a fallback URL retain
that redirect behavior during migration. With the notice behavior, the same
URL becomes an optional provider-website button, with no automatic forwarding.
Catalog visibility is separate from program status; hiding a card does not
pause its slugs. Disabling an individual Link still returns 404.
Standalone links can also be hidden from public listings using **Hide from the
public list**. The active URL still redirects for anyone who knows it;
this setting does not provide access control. Featured links remain hidden
while this option is enabled. For links attached to a catalog item, use that
item's visibility setting instead.
Reusing an unlisted slug as a catalog card's link can expose that slug on the
public card whenever the item is visible and available.
Editing a catalog item's description, category, or provider does not change
those fields on existing attached links. Manage each link's metadata in Links;
new channel links inherit the item's category and provider when created.

### Product detail pages and WhatsApp

For a product, enable **Use a detail page for this product card** to show a
local product page before the existing destination. The page uses the item slug
at `/offers/item/<slug>`; a numeric detail URL redirects permanently to the slug
form. The optional price is stored in hundredths of the specified three-letter
currency; a blank price differs from zero. Prices show a symbol when the
currency has a well-known one (US$300, €300, RM300) and keep the ISO code
otherwise (CHF 300). New products have the option selected
by default in the dashboard; existing products keep
their previous card behavior until it is enabled. The existing short slug
continues to redirect as before, and opening a product page does not count as a
redirect click. Each product page visit is recorded as a detail-page view,
shown as an all-time count in the product form and kept out of slug and
WhatsApp click totals. Price, detailed
description, and delivery information are optional. The fulfillment heading
reads "Delivery or access" for digital products and "Delivery or fulfillment"
otherwise.
Older binaries do not render product detail pages or prices and will show cards
using the prior direct-link behavior; plan and verify rollback accordingly.

Enable **Accept orders through WhatsApp** on a product detail page and enter a
number in international format. Visitors open WhatsApp with an editable draft
containing the product name and detail-page URL; no message is sent automatically.
For a new product, leaving its short-link destination empty creates a link to
that WhatsApp number. If a destination is already set, it stays unchanged. Later
number changes update the product button; edit the short-link destination in
**Links** if it should change too.

WhatsApp button clicks are recorded separately from short-link redirect clicks.
The product editor shows an all-time count, and Analytics shows the count for
the selected period and category. These counts do not indicate that a message
was sent, an order was placed, or a payment was made. Grouped link rankings and
source charts do not include WhatsApp button clicks. WhatsApp settings and click
history are unavailable in older binaries; see [CHANGELOG.md](CHANGELOG.md).

A product detail page also shows a secondary **Ask about this item** action when
the floating contact feature is on and at least one contact channel is
configured. The action uses the first configured channel; an email link gets the
item title as its subject, and a WhatsApp link gets a draft message with the item
name and detail-page URL. Clicks on this secondary action are not added to the
product's WhatsApp click count.

### Notices and caching

Notice views are stored separately and shown per Offer and channel slug. They
do not inflate redirect-click analytics; the provider-website button is a direct
link and is not counted as another redirect click. Public slug responses use
`Cache-Control: no-store`, and notice pages carry `noindex`. Schema migrations
run in a transaction per version, preserving existing links and click history.

### Rolling back after using unlisted links

Older Plink versions do not understand the `unlisted` setting and may show
those standalone links in public listings. Before switching to an older binary,
take a verified backup of the current database and uploads and record which
links are unlisted. Prefer rolling back to a build that supports this setting.
If an older build must be used, disable the public storefront in Settings first
and verify that the homepage no longer lists links and that public catalog
pages are unavailable; keep the storefront disabled after rollback. Verify the
same behavior using the older build before serving public traffic. This also
hides other storefront content; active short links remain accessible directly.
Do not assume disabling only the resources page is enough: other catalog views
may include standalone links. Verify behavior for the specific older version.
Restoring an older database backup also discards data added after that backup,
including link edits and analytics, unless separately recovered.

The footer links to Plink's GitHub repository so you can share or self-host
the project without exposing deployment-specific configuration.

## Writing articles

Open **Articles → New article** in the admin. Add a title and write in the
visual editor or Markdown source. Add a cover, excerpt, slug, publish date, and
source or discussion URL under the relevant fields if needed. Use **Preview**
to check the article, then **Save article** with status **Draft** to keep it
private. Select **Published** and save, or use **Publish** on a saved article,
when it is ready. Published articles have an address at `/a/<slug>`; use
**Unpublish** to return one to draft.

The publish date is displayed as article metadata, not a scheduling control.
The public storefront and Articles feature must be enabled for public article
pages. A native article is hosted by Plink; a Catalog item of type Article
can also point directly to an article hosted elsewhere.

The editor stores Markdown. If the visual editor cannot safely represent the
content, it opens source mode to avoid losing formatting. While you edit, the
browser keeps a local backup of unsaved fields; after a reload it offers to
restore or discard that backup. To reuse uploaded images or check which files
are still referenced, open **Media** from the Articles page. Unreferenced uploads
older than 48 hours are removed automatically. To change the editor code,
see [the editor build instructions](editor-src/README.md).

## Admin dashboard

The admin dashboard keeps daily link management compact. It includes summary
metrics, live search, category, status, and date filtering, JSON and CSV export,
link controls, source overview analytics, and per-link analytics. On desktop the
content area widens for tables and long forms; the bottom navigation and the
narrow-screen layout keep their current behavior. The Offers
workspace manages public cards, groups channel slugs under each offer, tracks
click totals per offer and slug, filters links by channel or campaign, and
controls homepage placement and expiry. Add channel links with an optional
campaign label to compare tracking slugs across a promotion.

### Analytics dashboard

The analytics dashboard turns redirect clicks into a promotion view. Filter by
period and group results by provider, channel, campaign, or individual slug.
The dashboard includes click-share charts, hover details, provider ranking with
average clicks per slug, and comparison with the previous period when a bounded
date range is selected.

![Illustrative Plink analytics dashboard with KPI cards and a click-share donut chart, using sample data](docs/assets/analytics-overview.webp)

*Illustrative preview with generic sample data; it is not a production snapshot.*

## SEO and social sharing

Public home, catalog, services, and resources render descriptions, canonical URLs,
Open Graph metadata, and Twitter card tags on the server. Product detail pages
also emit Product structured data with an optional price offer, and native
articles emit Article structured data. Configure the homepage
SEO title, description, and optional share-image URL under **Settings → SEO & sharing**.
Empty SEO fields follow the site identity. Empty image settings use a generated
1200×630 PNG with the public palette; no external image-generation service is required.
The settings preview displays the saved configuration. Custom images should be
publicly accessible PNG/JPEG/WebP files, ideally 1200×630, referenced by HTTPS URL
or a local site path. Logo and favicon remain separate settings.

`/robots.txt` and `/sitemap.xml` list the public sections. Admin/API responses,
favorites, search/filter results, and program notices are marked `noindex`.
Human visits to active short links retain their direct 302 redirect. When automatic
item previews are enabled, recognized social-preview crawlers receive server-rendered
metadata from the attached catalog item on the same slug; no extra share URL or
public item detail page is required. Verify real social previews after deployment
at the public URL, since crawlers cannot reach localhost and may cache old cards.

### Public address and editable copy

Settings → SEO & sharing includes **Public address**. A saved origin overrides
`PUBLIC_URL`; clearing it restores the environment fallback, then the request
origin. The same origin is used for copied links, exports, canonical URLs,
sitemap, and the generated card domain. It changes generated addresses, not DNS
or the listening address. Production requires HTTPS and rejects paths, query
strings, fragments, credentials, and invalid ports. HTTP is supported in development.

Settings → Home & services content edits the hero label/title/description and service
section title/description.
The program notice shares the public theme and configured logo. Generated OG cards
can use public HTTPS PNG/JPG/WebP logos or embedded `/js/` raster assets. Remote
logos have time, byte, pixel, redirect, and public-network limits. Unsupported SVG
or unreachable logos use the default mark; a custom share image is available for
full art direction. Generated card variants are cached in memory.

### Automatic catalog item previews

Settings → SEO & sharing includes **Automatic preview per Catalog item**, enabled
by default. All active channel slugs inherit the attached item's title,
description and image without duplicate fields. Missing descriptions use the item
title/provider; missing images generate a themed 1200×630 card. Site share images
remain section-level defaults and do not replace item-specific cards.

Recognized Facebook/Meta, X, LinkedIn, WhatsApp, Discord, Slack, Telegram and
Pinterest preview user agents receive metadata HTML. Browser visits retain the
existing destination or lifecycle notice/fallback behavior; ordinary search
crawlers retain redirects. Detection is based on user-agent hints, not verified
identity, and unknown preview clients still receive the normal redirect.

Known preview fetches and HEAD requests do not count as redirect clicks or notice
views. Paused, upcoming, expired and ended item previews use current status text
and generated status imagery instead of promotional images, including when the
owner has selected a human fallback redirect. Disabled or missing slugs remain 404.
Responses vary by User-Agent and use no-store. Social platforms can still retain
cached previews; test the actual public slug on the platforms you use after
deployment. Generated images have a bounded 16-variant in-memory cache, short
HTTP cache lifetime and metadata-versioned URLs. No remote destination scraping,
new mandatory fields, or per-item OG overrides are introduced.

## Build

```bash
go build -o plink ./cmd
./plink
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Plink is licensed under the [GNU Affero General Public License v3.0 only](LICENSE).
Earlier versions released under MIT remain available under their original
terms; their notice is retained in [LICENSE-MIT](LICENSE-MIT). Third-party
components retain their own licenses, including the
[article editor notices](web/js/article-editor-licenses.txt).
