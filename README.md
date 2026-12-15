<div align="center">

# 🎲 Dado Viciado

**A virtual tabletop where the game master narrates without hunting for information, and players feel like they're sitting at the same table.**

🇺🇸 English | [🇧🇷 Português](README.pt-br.md)

![Status](https://img.shields.io/badge/status-planning-8b5cf6)

</div>

---

## About

Dado Viciado ("loaded die" in Brazilian Portuguese) is a virtual tabletop (VTT) for tabletop RPGs, built to play with friends.

Playing RPGs online usually means character sheets living outside the table, a game master screen-sharing over Discord, and losing the small moments that make in-person sessions fun: picking your favorite die, fidgeting with it, or the GM handing their own die to a player for a crucial roll.

Dado Viciado aims to fix that on two fronts:

- **Quality of life for the game master:** everything one click away (sheets, NPCs, creatures, scenes, combat), so the GM can focus on telling the story.
- **The feel of an in-person table for players:** dice you choose and throw on the table, documents handed to you, the face of the NPC you're talking to.

All without taking autonomy away from players: everyone manages their own sheet and their own rolls.

The first supported system is **Ordem Paranormal**. The table itself is system-agnostic, so other systems (D&D, Call of Cthulhu, etc.) can be added later.

> The app, specs and documentation are written in Brazilian Portuguese.

## Planned features

- **Sheets built into tokens:** click any player, NPC or creature on the map to open its sheet.
- **Flexible sheets:** character sheets follow the system's rules but accept manual bonuses and modifiers (e.g. an item that grants +5 HP). Creature sheets are free-form.
- **Per-system library:** sheets belong to a system and can be reused in any campaign of that system. Each campaign picks which sheets, creatures and tokens it uses.
- **Physical-feeling dice:** pick a favorite die, throw it on the table, and let the GM lend their die to a player.
- **Focus mode:** each GM configures what players can do during focused moments: follow the GM's view, play with dice, open sheets.
- **Per-player vision:** fog of war, revealed areas, and a hidden GM layer.
- **GM notebook:** scenes, dialogue, and NPCs with portraits, backstory, personality and ready-made lines; creatures with attacks at hand.
- **Combat tracker:** initiative order for the GM, while players manage their own HP, Effort and Sanity.
- **Handouts:** create letters, texts and puzzles inside the table, or attach images, to show or hand to players.
- **Animated maps** and the basic tools every VTT has: grid, tokens, ruler and drawing.
- **Purple and black theme**, with an optional light mode.

## Roadmap

| Phase | Focus |
| --- | --- |
| 1. Foundation | Accounts, campaigns, per-system library, system modules |
| 2. Sheets | Ordem Paranormal character sheet, bonuses and modifiers, free-form creatures |
| 3. Table | Map, grid, tokens, animated maps, fog of war and per-player vision |
| 4. Dice | Dice on the table, favorite die, lending the GM's die |
| 5. GM control | Focus mode, locked camera, rolls enabled per scene type |
| 6. Narrative | GM notebook, NPCs, handouts, portraits, combat tracker |

Each phase is only considered done when it is complete, polished and tested.

## Documentation

Project documentation (in Brazilian Portuguese) lives in [`Docs/`](Docs):

- [Product vision and personas](Docs/01-visao-do-produto.md)
- [Functional requirements](Docs/02-requisitos-funcionais.md)
- [Non-functional requirements](Docs/03-requisitos-nao-funcionais.md)
- [Business rules](Docs/04-regras-de-negocio.md)
- [Domain model](Docs/05-modelo-de-dominio.md)
- [Use cases](Docs/06-casos-de-uso.md)
- [Architectural drivers](Docs/07-drivers-arquiteturais.md)
- [Technical decisions](Docs/08-decisoes-tecnicas.md)

## Tech stack

- **Frontend:** React, Vite, TypeScript, React Router, Tailwind CSS
- **Backend:** Node.js on Vercel Functions
- **Database, auth and realtime:** Supabase (Postgres, Discord login, Realtime)
- **File storage:** Cloudflare R2
- **Validation:** Zod
- **Testing:** Vitest, Playwright
- **Monorepo:** pnpm workspaces

Web-first, designed to become a mobile app later (PWA, then Capacitor).

## Status

🚧 In planning: vision, requirements, business rules and domain model, use cases, architectural drivers and technical decisions are done; ADRs are next.

## Disclaimer

Dado Viciado is a non-commercial fan project. Ordem Paranormal belongs to its respective creators.
