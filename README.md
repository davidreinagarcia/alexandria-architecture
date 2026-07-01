# Alexandria

A self-hosted homelab running my personal cloud, blog, media stack, an autonomous fitness/training pipeline, and a persistent AI agent — all on a single Ubuntu box behind Cloudflare and Traefik.

This repo documents the architecture: how traffic flows, how the ~50 services are organized, and a few of the more interesting problems I solved along the way. Nothing here contains real credentials, tokens, or internal IPs — it's a description of the design, not a config dump.

## Overview

```mermaid
graph TD
    U[Visitors] -->|HTTPS| CF[Cloudflare<br/>proxy · WAF · DDNS]
    CF --> TR[Traefik v3<br/>reverse proxy · Let's Encrypt via DNS-01]

    TR -->|public, no login| PUB[Public apps]
    TR -->|Authelia 2FA gate| PRIV[Private services]

    PUB --> BLOG[Blog<br/>React/Vite + PocketBase]
    PUB --> FOLIO[Portfolio<br/>React/Vite]
    PUB --> TAPI[training-api<br/>sanitized read-only microservice]

    PRIV --> DASH[Home dashboard]
    PRIV --> MEDIA[Media stack<br/>Jellyfin + *arr suite]
    PRIV --> OPS[Ops & monitoring]
    PRIV --> DEV[Dev tools]

    TAPI --> TDB[(training.db)]
    DASH --> TDB
    BUTLER[claude-butler<br/>persistent AI agent] --> TDB
    BUTLER -->|Telegram| ME((me))
    GARMIN[Garmin Connect] -->|synced every 30 min| BUTLER
```

Traefik terminates TLS for every subdomain (`*.queenalexandria.online`) via a single wildcard cert obtained through Cloudflare's DNS-01 challenge. Everything except a handful of intentionally public routes (blog, portfolio, a couple of read-only APIs) sits behind [Authelia](https://www.authelia.com/) for 2FA/SSO, so there's one login for every private dashboard instead of N separate ones.

## What's running

| Stack | Services |
|---|---|
| **Edge / infra** | Traefik, Authelia, Cloudflare DDNS, cloudflared, nginx-proxy-manager |
| **Blog & portfolio** | Queen's Tavern (blog, React/Vite + PocketBase), personal portfolio (React/Vite), `training-api` (Flask, read-only) |
| **Media** | Jellyfin, Jellyseerr, Radarr, Sonarr, Prowlarr, Bazarr, Readarr, qBittorrent (routed through a Gluetun VPN container), FlareSolverr |
| **Personal cloud** | Nextcloud, Immich (photos), Syncthing, Calibre-Web, AppFlowy |
| **Automation & AI** | claude-butler (see below), n8n, a Garmin-synced training database |
| **Ops / monitoring** | Portainer, Uptime Kuma, Scrutiny (disk health), Glances, Watchtower (auto-updates), ntfy (push notifications) |
| **Dev** | code-server (browser IDE), Datasette (SQL browser over the training data) |
| **Side projects** | An autonomous paper-trading bot, a radio→Spotify playlist sync job |

## Notable design decisions

**Sanitized public data, not a public database.** The blog has a training-log page that mixes hand-written posts with activities auto-synced from my Garmin watch, plus a stats sidebar (yearly totals, personal records, VO2max trend). The underlying SQLite database holds raw GPS coordinates, so it's never exposed directly — instead a small stateless Flask service (`training-api`) sits in front of it, mounts the DB read-only, and only ever returns a whitelisted set of aggregate/derived fields. Anything with GPS, device metadata, or the raw Garmin payload never leaves that box.

**A record can carry its own correction.** I know my real 5K/10K times but Garmin never recorded them (raced without a watch). Rather than hardcoding those numbers, they live in a small `manual_records` table that the stats endpoint compares against the best pace it can compute from actual synced activities on every request — whichever is faster wins. The moment a real GPS-tracked run beats the manual entry, the manual one silently stops being shown. No cron job, no manual re-editing.

**Draft posts are actually private, server-side.** The blog's CMS (PocketBase) enforces `draft = false || @request.auth.id != ""` as a real API-level access rule, not a client-side filter — an anonymous request to the API genuinely cannot see an unpublished post, regardless of what the frontend does.

**A persistent AI agent runs the fitness coaching.** `claude-butler` is a small Python relay + a long-running Claude Code session, deployed as a systemd service, that talks to me over Telegram. Every 30 minutes it checks Garmin for new activities, logs them, and (via Claude) writes a short natural-language analysis back to me. Once a day it reads weeks of training history plus recovery metrics (HRV, sleep, body battery) and writes an actual coached plan for that day — all without me opening an app.

**Everything is git-tracked on the server it runs on**, including this repo. Static frontend builds live next to their source, not as opaque `dist/` folders with no history — a lesson learned after almost losing an app's entire source to an emptied Recycle Bin.

## Stack

React · Vite · Tailwind · PocketBase · Flask · SQLite · Docker Compose · Traefik · Authelia · Cloudflare · n8n · Garmin Connect API
