# Mind the Crack

A one-thumb arcade timing game: walk down the sidewalk to the beat and never step on the lines between the slabs.

The character takes one step on every beat. You choose which step, and when:

| Input | Step | Distance |
|---|---|---|
| Nothing | Normal step | 1.0 |
| Tap | Long step | 1.5 |
| Swipe up | Jump | 2.5 |

Land in the middle of a slab and on the beat for a Perfect; a row of Perfects raises the score multiplier. Step on a line and
the run is over. Upgrades never make the timing easier: getting further is always your own skill.

## Status

Vertical slice. The core is playable as a grey box and has run on a phone: steps on the beat, landing evaluation, and a
sidewalk generator checked over 10,000 seeds. The gate before anything else is built is a play test with ten people, which has
not happened yet. There is no art and no release.

## How it is built

- Unity 6000.1.17f1, C#, Android first.
- All timing runs on the audio clock (`AudioSettings.dspTime`), never on frame time.
- [`tools/economy_sim.py`](tools/economy_sim.py) simulates the planned economy and checks it against its targets:

```sh
python tools/economy_sim.py
```

## Documents

| File | Content |
|---|---|
| [`docs/VISION.md`](docs/VISION.md) | Pillars and what the game will never do |
| [`docs/game-design.md`](docs/game-design.md) | Game design and mechanics |
| [`docs/roadmap.md`](docs/roadmap.md) | Phases and progress |
| [`docs/economy.md`](docs/economy.md) | Economy numbers |
| [`docs/test-plan.md`](docs/test-plan.md) | Test plan |

## Türkçe

Kaldırımda müziğin temposuyla yürü, karoların arasındaki çizgiye basma. Android için tek parmakla oynanan bir zamanlama oyunu.
Şu an gri kutu prototip; sıradaki adım on kişilik oynanış testi.
