# la residential proxy: one static LA residential IP or a rotating pool? What per-GB really costs, how to spot a Louisiana listing, and the monthly LA plans that skip per-GB billing (plan table inside)

Los Angeles residential proxies are sold in two shapes, and they are priced on different units. Rotating per-GB pools quote anywhere from $0.48/GB to $8/GB on public pricing pages, with Bright Data's snapshot showing $3–4/GB after a 50% discount. A single residential IP on a Los Angeles VPS, which is what Sixtynet sells in this category, starts at **$25/month with 5TB of traffic included**. Take the pool if you need thousands of rotating IPs. Take the VPS if you need one LA identity that stays put and can push serious bandwidth.

Settle one thing before comparing prices: a good share of the pages ranking for "la residential proxy" are about Louisiana, not Los Angeles. The state abbreviation and the city share two letters, and providers have built landing pages around both.

> **Quick pick:** if the job is one stable Los Angeles residential identity (account work, ad checks from a fixed location, long scraping sessions that need bandwidth), the Residential-STARTER tier at $25/month with 5TB of traffic is the cheapest entry point I could verify. It is the wrong product if you need rotating IPs or ZIP-level targeting. 👉 [Check the residential tiers and current stock](https://sixtynet.net/aff.php?aff=39)

## Sixtynet's residential plans, as listed on the order page

Sixtynet runs a Los Angeles data center and sells KVM VPS plans that come with a residential IP instead of a datacenter one. Prices below are USD, monthly, as displayed on the order page; the annual figures come from the host's VPS hosting page, where each plan shows a discounted yearly rate against a higher list price.

| Plan | CPU / RAM / NVMe | Traffic | Price (USD) | Order |
| --- | --- | --- | --- | --- |
| Residential-STARTER | 2 cores / 2 GB / 40 GB | 5 TB | $25/mo · $260/yr (list $300) | [Order STARTER](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 cores / 4 GB / 80 GB | 10 TB | $45/mo · $460/yr (list $540) | [Order MICRO](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 cores / 8 GB / 160 GB | 20 TB | $85/mo · $860/yr (list $1,020) | [Order MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 cores / 16 GB / 320 GB | 40 TB | $165/mo · $1,660/yr (list $1,980) | [Order LARGE](https://sixtynet.net/aff.php?aff=39) |

Every one of these plans carries the same notice: **ports 80 and 443 are closed** because of IP risk control. That is not a configuration mistake you can toggle off. A residential IP that accepts inbound web traffic on 80/443 stops looking residential, so the host blocks it to protect the IP's classification.

For anything public-facing, the same host lists a separate LAX line with DDoS protection and no residential IP claim:

| LAX plan | CPU / RAM / disk | Traffic | Annual (USD) | Order |
| --- | --- | --- | --- | --- |
| LAX-STARTER | 2 cores / 2 GB / 40 GB | 5 TB | $200 (list $240) | [Order LAX-STARTER](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 cores / 4 GB / 80 GB | 10 TB | $400 (list $480) | [Order LAX-MICRO](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 cores / 8 GB / 160 GB | 20 TB | $800 (list $960) | [Order LAX-MEDIUM](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 cores / 16 GB / 320 GB | 40 TB | $1,600 (list $1,920) | [Order LAX-LARGE](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-500G | 4 cores / 4 GB / 300 GB + 200 GB RAID 10 | 10 TB | $400 (list $480) | [Order LAX-Storage-500G](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-1TB | 8 cores / 8 GB / 700 GB + 300 GB RAID 10 | 15 TB | $700 (list $840) | [Order LAX-Storage-1TB](https://sixtynet.net/aff.php?aff=39) |

The hosting page also lists an Irvine plan with a residential IP and China-optimized AS9929 routing from $350/yr, and a China Unicom premium line at $2,500/yr. Neither is a Los Angeles residential product.

## How many IPs does Los Angeles actually have?

One city holds a tiny slice of any provider's global pool, and the numbers are not close. Bright Data's Los Angeles page claims **329,842 LA IPs** out of 400M+ monthly IPs, roughly 0.08% of its network. Decodo's LA page claims **7,940 residential proxies in Los Angeles** against a global pool it describes as 115M+ in one place and 125M+ in another on the same page.

Both providers are honest about being large. Neither number means what a buyer assumes. A "125 million IP" network can hand you 7,940 addresses in the one city you care about, and if your target blocks aggressively, that pool thins out fast during a single afternoon.

Do the arithmetic for your own workload rather than trusting a pool headline:

1. Requests per day ÷ requests per IP before you rotate = IPs you burn per day.
2. If that number climbs past roughly a tenth of the city pool, expect to reuse addresses within the same day.
3. Reuse on a site that fingerprints IPs is where block rates start.

A residential VPS flips the model. You get one address, used indefinitely. Great for consistency, useless for volume against a target that bans by IP.

## "LA" is Los Angeles or Louisiana, and the pages don't help

Shifter's Louisiana landing page is titled "Louisiana Residential Proxies, **318K+ LA IPs**". The body then talks about "genuine LA ISP identity", "content gated to LA viewers" and city-level coverage in Baton Rouge. Everything on that page is Louisiana. If you skim the title and the 318K figure, you can buy a state-level product and wonder why your "Los Angeles" traffic geolocates to New Orleans.

Two habits prevent this:

- In the targeting selector, drill to country → state → city and read the city name. "US" plus a state code is not enough.
- Ask for a test IP and check its registered location before you pay. A provider's coverage page is marketing; the IP's geolocation record is what your target site sees.

That second point matters even with a residential VPS. A third-party test of Sixtynet's Astound-based residential line reported the IP geolocating to San Jose rather than Los Angeles, because the upstream consumer ISP's address blocks are registered there. If your task depends on the IP being *in* Los Angeles, confirm the location with the host before ordering.

## Per-GB billing versus per-month: run your own numbers

Per-GB pricing looks cheap at the entry tier and gets expensive as volume grows.

| Monthly traffic | At $0.48/GB | At $3.50/GB | At $8/GB |
| --- | --- | --- | --- |
| 10 GB | $4.80 | $35 | $80 |
| 50 GB | $24 | $175 | $400 |
| 200 GB | $96 | $700 | $1,600 |

At 200 GB a month, the per-GB route costs between $96 and $1,600 depending on whose price page you read. Sixtynet's $25 STARTER includes 5TB. Even if you never use half of it, the bandwidth is not the cost driver on a VPS.

Two caveats keep that comparison fair. First, a rotating pool gives you thousands of addresses; the VPS gives you one, so heavy targets will treat them very differently. Second, most per-GB providers sell in monthly bundles rather than exact usage. Bright Data's page lists 141 GB for $499, 332 GB for $999 and 798 GB for $1,999 as monthly plans, so a 10 GB user still pays for 141 GB.

A last warning on comparison shopping: a per-GB chart published by a vendor is not evidence. Shifter's own page puts Bright Data at $2.50/GB and Oxylabs at $2.50/GB, while Bright Data's page shows $3–4/GB after discount and Oxylabs advertises from $8/GB. Check each provider's current price page yourself, and remember the numbers above were read at different times and will drift.

## Where a single residential IP wins, and where it loses

Worth it:

- Marketplace or ad accounts that need one consistent Los Angeles identity for months.
- Verifying what a page, price or ad looks like to a real LA residential connection, when one check per location is enough.
- Long-running scraping jobs on targets without aggressive IP bans, where you want the scraper and the IP on the same box.
- Streaming or e-commerce testing that needs US residential classification rather than many addresses.

Not worth it:

- Anything needing ZIP-code level targeting. There is no city or ZIP selector here, just one IP.
- Crawls that need thousands of rotating exits.
- Hosting a website, since 80/443 are closed on residential plans.
- Teams that want a 30-day refund window. A third-party writeup reports Sixtynet's money-back window at 3 days, and that card payments have been suspended at times for fraud screening. Confirm both on the checkout page before paying.

One more practical detail from the order page: when I checked it, all four residential tiers showed **0 available**. That may reflect per-location stock rather than a discontinued line, but confirm availability before planning a launch around it. 👉 [See the residential order page and current availability](https://sixtynet.net/aff.php?aff=39)

## How the main per-GB providers compare

| Provider | LA pool claim | Targeting | Public price signal | Notes |
| --- | --- | --- | --- | --- |
| Bright Data | 329,842 LA IPs | City, state and ZIP, listed as free | $3–4/GB after 50% discount on a page dated Jan 2023 | 99.99% network uptime; 400M+ monthly IPs |
| Decodo (formerly Smartproxy) | 7,940 LA residential IPs | ZIP and ASN level | No per-GB price shown on the LA page | Under 0.5s average response, 99.92% success rate, 14-day money-back |
| Oxylabs | "Thousands" of pretested LA IPs | City level | From $8/GB | 99.2% residential success rate; failed proxies replaced free |
| Shifter | 318K+ IPs, but for Louisiana, not Los Angeles | State and city | Full Geo from $0.48/GB | 205M+ residential IPs globally; 99.9% uptime |
| Sixtynet | One residential IP per VPS | None (single location) | $25–$165/month, 5–40TB traffic | Ports 80/443 closed; LA data center |

The per-GB prices on that table were read from pages published at different times, and Bright Data's snapshot is the oldest. Treat them as orders of magnitude, then check the live price pages.

## FAQ

**Is buying a Los Angeles residential proxy legal?**
Bright Data's FAQ states that buying proxies is "generally legal" and that the company complies with privacy and GDPR law. That is a vendor's position, not legal advice for your use case. What you do through the proxy is what carries risk.

**What's the difference between city-level and ZIP-level targeting?**
City-level pins your exit IP to Los Angeles. ZIP-level narrows it to a postal code inside the city, which matters for local pack rankings, delivery estimates and store-level pricing. Sixtynet offers neither as a selector; you get one IP whose location you should verify.

**Residential or datacenter for LA work?**
Datacenter IPs are faster and cheaper and get flagged faster on consumer-facing sites. Residential IPs cost more and look like household traffic. If a target blocks datacenter ranges outright, residential is the only option; if you are scraping a site with no such defenses, datacenter is fine.

**Can I host a site on a residential plan?**
No. Ports 80 and 443 are closed on all four residential tiers for IP risk control. Use the LAX DDoS-protected line for anything public.

**How do I test before committing?**
Buy the smallest tier for one month at $25, run your real workload against it, and check the IP's geolocation and block rate on your actual targets. That is cheaper than discovering the mismatch after an annual prepay, and it fits inside a short refund window.

## Which one to buy

Match the purchase to the workload, not to the keyword you typed:

- **Local SERP spot checks, a handful of locations per day** → smallest per-GB tier you can find, or a single $25 Sixtynet STARTER month if you want the IP to stay fixed.
- **Tens of thousands of requests daily with ZIP granularity** → per-GB rotating pool. Sixtynet cannot do this.
- **One or two long-lived LA identities plus heavy bandwidth** → Residential-STARTER at $25/month, or MICRO at $45/month if 2 GB of RAM is too thin for your scraper alongside 4 GB of headroom.
- **Running the scraper on the same machine** → MEDIUM at $85/month with 8 GB RAM and 20TB is the first tier that comfortably runs headless browsers.
- **Public website on an LA IP** → LAX-STARTER at $200/yr, not a residential plan.

Two things to confirm before you pay: that the IP you receive is actually registered in Los Angeles, California, and that you are buying a monthly VPS with a traffic allowance rather than per-GB proxy traffic. Those two details decide whether the bill is $25 or several hundred dollars a month.

👉 [Start with the Residential-STARTER plan at $25/month](https://sixtynet.net/aff.php?aff=39)
