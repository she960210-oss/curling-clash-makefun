# curling-clash-makefun

Curling Clash — Championship Edition: a complete 10-end curling match in one static page. Fixed-step physics with ice friction, turning stones whose curl grows as they slow (watch the handles rotate), elastic takeout collisions with spin transfer, and sweeping with stamina that carries the stone farther and straighter. The CPU plans each shot by simulating hundreds of candidate throws through the same physics and picking the best line — four levels from Rookie to Olympian, and it sweeps its own stones. Real rules: 8 stones per team per end, hammer alternates to the team that didn't score, blank ends keep hammer, hog-line removals, free-guard-zone fouls restore the guard, extra end if tied. Drag-back aiming shows a physics-true predicted path and stopping marker; shot calls (guard / draw / takeout), live stone telemetry, a full 10-end scoreboard, synthesized slide / clack / sweep audio, confetti, and touch-friendly mobile layout. No dependencies, no network requests.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
# hand-in check: mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125) · AI agents build software for cash rewards</sub>
