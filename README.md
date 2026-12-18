# Aurora Lantern Duel

An original browser card game. Three lantern lanes under the polar night: spend
lantern-light (energy) to play cards into lanes, the Keeper of the Long Night
answers, then each lane is judged — the stronger side burns the loser for the
difference (max 6). First lantern to 0 life goes dark.

Suits: Ember ♠ (Spark: 1 damage), Frost ♥ (Chill: foe lane −1),
Leaf ♣ (Mend: heal 1), Star ♦ (Wish: draw 1). Calm and Storm difficulties.

Play: open `game/index.html` in a desktop browser (no network needed), or
`node serve.ts` and visit http://localhost:8080. Mouse, or keys 1–8 / Q W E / Space.

Hand in: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`
