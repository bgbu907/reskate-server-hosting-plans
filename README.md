# reskate-server-hosting-plans# CentrixNodes ReSkate Server Hosting: Which of the Five Plans Fits 40–250 Players, What Setup Actually Requires, and When Self-Hosting Makes More Sense

CentrixNodes is ReSkate's official hosting partner, and its ReSkate line starts at **$2.80/month** across five plans. The tiers split into two groups that matter: Skater and Local both cap at 40–50 players, Pro at 100, and Veteran and Legend both list 250. The cheapest tier is enough for a small private crew; the decision gets more interesting when you plan to load custom maps and park mods.

Below are the specs as they appear on the plan page, the two upgrade jumps that buy you resources instead of slots, what a paid panel saves you compared with the free open-source route, and the setup details (Steam token, two UDP ports, the new roles file) that catch people after they've paid.

> **Quick picks**
> - 40–50 players, stock maps: Skater (1GB RAM, 10GB NVMe, 1 vCore).
> - 40–50 players with custom maps and park mods: Local (2GB RAM, 30GB NVMe, same player cap).
> - 100-slot public server: Pro (2 vCores, 60GB NVMe).
> - Around 250 players: Veteran (3GB, 100GB, 3 vCores); Legend only if storage and CPU are the binding constraint.
>
> 👉 [See the five ReSkate plans and the $2.80/mo starting price](https://billing.centrixnodes.net/aff.php?aff=153)

## All five ReSkate plans side by side

| Plan | RAM / vCPU | NVMe | Players | Price | Order |
| --- | --- | --- | --- | --- | --- |
| Skater | 1GB DDR4 / 1 vCore | 10GB | 40–50 | Not listed* | [ Pick Skater](https://billing.centrixnodes.net/aff.php?aff=153) |
| Local | 2GB DDR4 / 1 vCore | 30GB | 40–50 | Not listed* | [ Pick Local](https://billing.centrixnodes.net/aff.php?aff=153) |
| Pro | 2GB DDR4 / 2 vCores | 60GB | 100 | Not listed* | [ Pick Pro](https://billing.centrixnodes.net/aff.php?aff=153) |
| Veteran | 3GB DDR4 / 3 vCores | 100GB | 250 | Not listed* | [ Pick Veteran](https://billing.centrixnodes.net/aff.php?aff=153) |
| Legend | 4GB DDR4 / 4 vCores | 150GB | 250 | Not listed* | [ Pick Legend](https://billing.centrixnodes.net/aff.php?aff=153) |

All five run on an AMD Ryzen 9 5950X with on-premise plus GSL DDoS filtering listed at 24Tb/s.

*The plan page publishes specs but no per-tier price, billing cycle or renewal rate. CentrixNodes' own listing puts ReSkate hosting starting at $2.80/month. Treat that as the entry point and confirm the number for the tier you actually pick at checkout.

## Two upgrade jumps don't add players

Most hosting ladders add slots at every step. This one doesn't, and knowing where the flat steps are saves you from paying for capacity you won't use.

Skater to Local keeps the 40–50 player cap and the single vCore. What changes is memory (1GB to 2GB) and disk (10GB to 30GB). That's the jump you make when you're installing custom maps, park mods, skins and server files, not when you're inviting more people. CentrixNodes describes ReSkate servers as lightweight, which is why the entry tier is 1GB in the first place, and why disk rather than CPU is usually what fills up first on a modded server.

Pro doubles storage to 60GB and adds a second vCore, and raises the cap to 100. Memory stays at 2GB, the same as Local. If you're running a busy public server with park mods spawning and a large map pool, watch that 2GB before you watch anything else.

Veteran to Legend is the second flat step. Both list 250 players. Legend adds 1GB of RAM, 50GB of storage and one more vCore. Nothing about the player count changes. You move to Legend when backups, map versions and logs are eating disk, or when the extra cores help with a full server, not because you expect more skaters to fit.

One footnote on that 250 figure: the plan page lists 250 for Veteran and Legend, while ReSkate's own configuration documentation describes `max_players` as up to 249. Assume the practical ceiling sits around 250 and don't build your community plan on the last slot.

## If you're running 40–50 players

Skater covers a private server with the stock map and a handful of friends. 1GB of RAM and 10GB of NVMe is thin once you start adding custom parks, and that's the honest limit of the cheapest tier.

Spend the step up to Local if any of these apply: you're loading community maps, you want park mods available to everyone without asking them to install anything, or you plan to keep more than one map version on disk. The player cap doesn't change, so you're buying headroom for content, not for headcount.

👉 [Start with the 40–50 player plan](https://billing.centrixnodes.net/aff.php?aff=153)

## If you're running 100 or around 250

Pro is the first tier that raises the ceiling, to 100 players, and it's the sensible pick for a public server advertised in the browser. Two vCores and 60GB give you room for a map pool and scheduled backups.

At 250, Veteran is the default. It's the cheapest tier that reaches that cap and it carries 3GB and 100GB, which is enough for a large community running custom content. Legend exists for the case where you're already on Veteran and disk or CPU is the thing you keep checking. Paying for the top tier before you've hit that wall is money spent on nothing you can measure.

## Self-hosting is free, supported, and genuinely viable

ReSkate is an independent, open-source modding platform built around *skate.* It's non-profit, it doesn't take revenue from hosting sales, and CentrixNodes is listed as the official provider rather than required. The server files are public, and CentrixNodes says so directly in its own partnership announcement: using them is not required to play or to run a server.

So what does $2.80 a month buy? On a Windows VPS or spare machine you'd handle all of this yourself:

- Windows Server 2019, 2022 or 2025, or Windows 10/11 64-bit, plus the Visual C++ 2015–2022 x64 redistributable.
- Two separate UDP ports open to the internet: 30816 for gameplay, 27015 for Steam queries. They must be different numbers.
- A Windows Defender inbound rule for both ports, on top of whatever router or cloud firewall you're behind. This is the step people skip, and direct connections then fail silently.
- A `start_server.bat` loop so the console doesn't close on a crash.
- Manual or scripted updates when a new ReSkate build lands.

The panel removes the remote desktop, the firewall rules, the port routing and the startup script. You get a web file manager with SFTP, live console, scheduled backups, database access, sub-user permissions, and plugin and mod managers, with the server deployed for you. Resources can be upgraded later as the community grows.

If you already run a Windows VPS and don't mind opening ports, self-hosting costs you nothing but an evening. If you'd rather not touch a command prompt, that's the case for paying.

👉 [Compare what the $2.80/mo plan includes](https://billing.centrixnodes.net/aff.php?aff=153)

## The setup details that catch people after they've paid

**You need a Steam Game Server Login Token to be listed publicly.** Create one through Valve's game server management portal using App ID `3354750`. The Steam account needs to be non-limited with a verified phone number, and the token is a 32-character string you paste into your config. Without it the server still runs, but anonymously: its SteamID changes on every restart and it won't show up in the public browser.

**Direct connection is the setting you want.** With `use_steam_relay` set to `false`, players connect straight over UDP and the ping shown in the browser is measured rather than estimated. Players who can't reach your port fall back to Steam's relay automatically, so nobody gets locked out. Relay-only mode is for testing or for hosts who can't forward ports.

**Admins no longer live in the server JSON.** ReSkate 2.0.x moved permissions into `data/roles.json`, generated on first boot. Roles carry a tag, colour, rank from 0 to 1000, commands and permissions, and a lower-ranked admin can't act on someone at the same rank or above. You can grant a role live from the console with `role <SteamID64> admin`, and `roles reload` after editing the file.

**Auto-update is on by default.** That covers most patch days, but if you've hand-edited config files it's worth knowing the built-in updater exists before it surprises you.

👉 [Open a ReSkate server with ports and backups handled](https://billing.centrixnodes.net/aff.php?aff=153)

## Hardware, network, and where the servers actually sit

Every ReSkate plan runs on the same Ryzen 9 5950X platform with DDR4 memory and NVMe storage, on hardware CentrixNodes says it owns and operates. The network is a 10Gbps uplink with layered filtering: local mitigation in Buffalo plus upstream scrubbing through Global Secure Layer, listed at 24+ Tb/s of combined capacity and aimed at volumetric floods, reflection and amplification attacks, and game-specific traffic.

Location is Buffalo, New York, and that's it. The site mentions more locations coming, but there's no published list of live regions, so plan for NA East latency and nothing else.

On trust signals, the company advertises a 4.5/5 Trustpilot score with 100+ reviews. That's their own claim on their own listing; I haven't independently pulled the review page, so treat it as a starting point rather than a verdict.

## What isn't published, and what to confirm before paying

The plan page I checked shows specs only. No per-tier price, no billing cycle, no renewal rate, no refund policy, no free trial. Those aren't small details when the entry price is the headline. Ask support for the exact monthly figure for the tier you want, whether the rate holds on renewal, and what the cancellation terms are before you enter payment details.

CentrixNodes' BuiltByBit listing advertises code **WELCOME** for 25% off the first month. The post is dated October 22, 2026 and states no expiry, so it may or may not still be live. Don't stack it onto the $2.80 figure in your head and treat the result as a real price; check it at checkout.

Provisioning is mostly fast. CentrixNodes says most services deploy automatically within minutes of payment clearing. Dedicated servers, colocation, custom configurations and unusually large orders go through manual setup or a second fraud check, so a ReSkate panel order should be near-instant but an odd-looking order can sit in review.

## The decision, in one pass

- 40–50 players, stock content: **Skater**.
- 40–50 players with custom maps or park mods: **Local**. You're buying RAM and disk, not slots.
- 100-player public server: **Pro**.
- Around 250 players: **Veteran**. Move to **Legend** only when storage or cores are visibly the limit.
- You already have a Windows VPS and don't mind port rules and a GSLT: self-host, it's free and fully supported.

Three things to confirm before you order: the actual price and billing period for your chosen tier, whether WELCOME still applies, and the cancellation and refund terms. Everything else on this page is on the spec sheet.

👉 [Check the current ReSkate plan lineup before you order](https://billing.centrixnodes.net/aff.php?aff=153)
