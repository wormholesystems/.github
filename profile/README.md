<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wormholesystems/wormholesystems/main/.github/assets/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/wormholesystems/wormholesystems/main/.github/assets/logo-light.svg" alt="WormholeSystems" width="88">
</picture>

# WormholeSystems

A real-time wormhole mapper for EVE Online, for corporations and alliances living in J-space.

[Open the app](https://wormhole.systems) ·
[Documentation](https://wormhole.systems/documentation) ·
[Desktop app](https://github.com/wormholesystems/wormholesystems/releases?q=Desktop) ·
[API](https://wormhole.systems/api/docs) ·
[Source](https://github.com/wormholesystems/wormholesystems) ·
[Discord](https://discord.gg/rpfWCzVJS7)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wormholesystems/wormholesystems/main/.github/assets/app-dark.webp">
  <img src="https://raw.githubusercontent.com/wormholesystems/wormholesystems/main/.github/assets/app-light.webp" alt="A wormhole chain on the map, with the signatures and pilots panels beside it" width="100%">
</picture>

</div>

## What it does

- Shared chain maps that update live for everyone, with jumps logged as you fly
- Signatures pasted straight from the probe scanner and linked to their connections
- Mass and lifetime per hole, and routes through the chain with in-game waypoints
- Live pilot locations, and Discord alerts for kills, proximity and capitals in range
- Access per character, corporation or alliance
- A desktop app for Windows, Linux and macOS, with an overlay above the game

## Use it

Log in with your EVE character at [wormhole.systems](https://wormhole.systems). There is nothing to install.

## Run your own

What it takes:

| | |
|---|---|
| Server | 2 cores, 2GB of memory, 20GB of disk. Half of that and 5GB of disk without the killmail ingest. amd64 or arm64. |
| Software | Docker with Compose v2. Postgres and Caddy come with it, or use your own. |
| Domain | One, pointed at the server |
| EVE application | From the [developer portal](https://developers.eveonline.com/), free |

```sh
curl --proto '=https' --tlsv1.2 -sSf https://install.wormhole.systems | sh
wsctl setup
```

`wsctl setup` asks for the rest and brings it up, `wsctl update` keeps it current. The [self-hosting docs](https://github.com/wormholesystems/wormholesystems/blob/main/docs/deployment.md) cover everything else, including installing without `wsctl`.

## Get involved

Bugs, ideas and pull requests go to [wormholesystems](https://github.com/wormholesystems/wormholesystems/issues), questions to [Discord](https://discord.gg/rpfWCzVJS7) or [email](mailto:nicolaskion07@gmail.com). It is written in Rust and SvelteKit, MIT licensed, and made by [NicolasKion](https://github.com/NicolasKion).
