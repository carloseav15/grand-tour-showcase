# Grand Tour 1-2-3 · Pokémon Fan Project

**Private browser RPG in development** · TypeScript · Canvas · Playwright

[Read the engineering case study](https://www.carlos-arancibia.com/case-studies/grand-tour)

What should a player keep when they take the ferry from Kanto to Hoenn? Their team belongs to the trainer. Which doors they unlocked belongs to the region. Grand Tour explores that distinction across Kanto, Hoenn and Johto.

![The trainer carries the team and inventory. Each region retains its own position and events.](save-model.svg)

## A test that caught the wrong map

After a ferry crossing, an automated check was still looking at Kanto’s stored map. The player had already arrived in Hoenn. The browser tests now check the active region when resuming a save.

| Check | Expected behavior |
| --- | --- |
| Travel | The trainer keeps the same team and inventory. |
| Save and continue | The player returns to the active region at the saved location. |
| Revisit | Local events reflect the previous visit to that region. |

These are test goals. Coverage across the three regions is still in progress.

## My contribution

I design the rules, set acceptance criteria and review playtest results. I coordinate AI coding agents that implement much of the TypeScript port and browser automation. The engine draws to a 240 × 160 canvas. The work builds on community research by pret contributors and the Pokémon Heart & Soul project.

## Scope

This repository contains an original diagram and a project summary. The game, source code and game assets remain private.

Grand Tour is an unofficial, non-commercial Pokémon fan project. It is not affiliated with or endorsed by Nintendo, Game Freak, Creatures or The Pokémon Company.
