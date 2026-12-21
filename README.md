# ⚓ WaterGold — Nome Gold Dredger

**Play it now:** https://thecorcoran.github.io/WaterGold/

A small arcade game about gold mining around Nome, Alaska — offshore dredging in the Bering Sea, and digging on the beach and up the creeks. Steer your dredge, send a diver (or a clamshell bucket) down to the seabed, vacuum up flakes and nuggets, and haul up before your air runs out, your bag overflows, or a whale snags your line. Sell your gold at the assay office, fill buyer contracts, and build up from an inflatable pontoon skiff to an offshore mega-dredge.

It works on phones, tablets and computers, needs no install, and saves your progress in the browser.

## How to play

1. **Pick a claim** on the Map. You start with Nome Beach Shallows; richer, deeper claims unlock as your rank grows.
2. **Launch a run.** You have two minutes.
3. **Find a paystreak.** Gold lies in thick gravel beds over bedrock. Paystreaks show as darker gravel with gold flecks, and as yellow marks on the sonar strip at the top.
4. **Dig for it.** The gold is buried. Hold the diver still to suck gravel away; holes slump back in at the sides, so you have to work a spot. Fine gold sits higher in the gravel, flakes lower down, and nuggets lie on bedrock. Gold glints as you get close and is grabbed once it's exposed. Cobbles block the nozzle, so swim into them to roll them aside (big boulders don't move). With the clamshell, each drop takes a wide bite of gravel and rocks; drop again in the same spot to dig deeper. Watch the air (or heat, in Winter) and bag meters.
5. **Haul up.** Gold is banked once the bag reaches the surface. The bag has a limit, and hazards can spill part of it, so haul up often.
6. **Head in whenever you like.** Tap 🏁 (or *Head In & Assay* in the pause menu) at any time. If your diver or bucket is down, it hauls up first, so you keep everything. Only a bag that's still down when the clock hits zero counts for half.
7. **Assay.** Your gold sells at the season's spot price, plus any contract bonus.

If you close the app in the middle of a run, your crew finishes the haul and sells it; you'll see the payout the next time you open the game.

First-time players get short coaching tips during their first run. You can replay them from the Logbook.

## Land mining: beach and creeks

Square markers on the map are land claims. **Golden Sands Beach** (free) is the 1899 beach rush right below town; **Anvil Creek**, **Dexter Creek** and **Glacier Creek** are leased creek claims in the hills behind Nome.

1. **Dig.** Walk your miner with ◀ ▶ and *hold* DIG. On the beach the gold rides in thin red "ruby sand" layers over clay; on the creeks the coarse gold and nuggets lie on schist bedrock under the gravel. Pit walls cave in, so you have to work a wide hole. Keep digging against a rock to pry it aside, or walk into it to roll it.
2. **Fill your load.** Fine gold goes into your bucket (or wheelbarrow, or excavator bucket) with the gravel. Nuggets you hit go straight in your poke.
3. **Carry and wash.** Haul the load to your rocker box or sluice (▲ on the sonar) and press WASH. Your gear keeps a share of the fine gold; the rest goes out with the tailings.
4. **Pan the clean-up.** When you head in, a short panning game sets your final recovery: tap SWIRL when the needle is in the green. Or let the assayer pan it for 95%.

Land gear is bought in the Outfitter and shares your bankroll:

| Gear | Cost | Keeps | Notes |
| --- | --- | --- | --- |
| 🪣 Shovel & Rocker Box | free | 70% | 5-gallon bucket loads |
| 🪵 Long Tom Sluice | $1,800 | 80% | Washes faster |
| ⛽ Gas Highbanker | $5,500 | 88% | Wheelbarrow loads |
| 🚜 Mini-Excavator & Wash Plant | $22,000 | 93% | Digs fast, big loads |

**Land hazards:** the tide comes and goes, and big surf can sweep part of your load away (beach); creeks flood in spring and fall, and run low in summer dry spells, which slows washing; grizzlies wander through (make way, or drop your load and run); ravens pick at your sluice until you shoo them; and claim jumpers try to work your paystreak until you run them off. In Winter the ground is frozen and digging is slow, but land claims stay open without a permit.

### Controls

| Action | Touch | Keyboard |
| --- | --- | --- |
| Steer | ◀ ▶ buttons, or tap either side of the screen | ← → or A / D |
| Dive / haul up (sea) | Big button, bottom right | Space or Enter |
| Dig (hold) / wash (land) | Big button, bottom right | Hold Space |
| Pause | ⏸️ | P or Esc |
| Mute | In the pause menu | M |
| Head in and assay | 🏁, or the pause menu | — |

### Seasons

Each season lasts three runs, then the next one arrives:

| Season | Spot price | Conditions |
| --- | --- | --- |
| 🌧️ Spring | 1.00× | Moderate swell, rain |
| ☀️ Summer | 0.85× | Calm water — easiest dredging |
| 🌬️ Fall | 1.15× | Heavy swell and rain |
| ❄️ Winter | 1.65× | Sea ice: drive a snow machine, truck or tractor and dive through holes cut in the ice. Needs the Ice-Hole Permit, or you can sit the winter out in town. |

### Hazards

Whales, walruses and ice floes cross the area. They can't hurt your boat, but they snag your line and spill part of your bag. A banner tells you which side they're coming from, and red arrows at the screen edges show where they are. Acoustic Hazard Pingers, bought in the Outfitter, scare them off automatically.

## Screens

- **Map** — choose an offshore or land claim and your method or gear, and launch.
- **Outfitter** — dredge upgrades, permits, land mining gear, and claim leases.
- **Yard** — hulls (with a preview of each winter rig) and paint liveries.
- **Logbook** — rank ladder, career stats, and your last 25 runs.

## Running it locally

The whole game is one file, `index.html`, with no dependencies or build step. Open it in any modern browser, or serve the folder:

```bash
git clone https://github.com/thecorcoran/WaterGold.git
cd WaterGold
python3 -m http.server 8000
# then open http://localhost:8000
```

Saves are stored in the browser's `localStorage` under `nome_gold_dredger_v1_save`. Clearing site data resets your progress.

## Publishing

The game is served by GitHub Pages from the `main` branch root. The empty `.nojekyll` file tells Pages to serve the files as-is. Pushing to `main` updates the live site within a minute or two.

## Changelog

- **v1.6** — Land mining: a free beach claim and three creek claims, a dig-carry-wash loop with rocker box, long tom, highbanker and mini-excavator/wash plant, a panning clean-up game, and land hazards (tide and surf, floods and dry spells, grizzlies, ravens, claim jumpers). Beach and creek scenery with Front Street, the 1900 tent camp, tundra hills and the Kigluaik Mountains.
- **v1.5** — Gold is now buried in gravel beds: suck gravel to expose it, roll cobbles aside, and dig down to bedrock for nuggets; gravel slumps back into holes; the clamshell bites through layers. New detailed, animated art for all four dredges (engines, pumps, hose reels, sluices with outflow, excavator boom, spinning trommel and radar, stacker conveyor) and all four winter rigs (snowmobile and rider, pickup with dive shack, crawler with power auger, snowcat with wash plant), shared by the Yard previews and the game.
- **v1.4** — New art for the diver (animated fins, tank, mask, headlamp, suction nozzle), the clamshell bucket (opening and closing jaws), and the hazards (humpback whale, walrus, ice floe). The seabed now always sits above the on-screen controls on every claim and screen size. Heading in never loses gold: the rig hauls up first, and a run interrupted by closing the app is paid out on return. Hazard hits now follow the actual line from boat to rig.
- **v1.3** — First-run coaching tips; seasons now turn every three runs (with an option to sit out Winter); floating gold pickup labels; hazard direction banner and edge arrows; Logbook tab with rank ladder, career stats and run history; boats drawn from one shared source for the Yard previews and the game, with winter rig previews.
- **v1.2** — Reworked home screen and in-run display: clearer tabs and method choices, bag meter, sonar strip under the HUD, confirmation before ending a run, richer payout screen, phone safe-area support.
- **v1.1** — Initial release.
