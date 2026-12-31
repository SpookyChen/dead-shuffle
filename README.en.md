# Dead Shuffle

[繁體中文](./README.md) · **English** · [日本語](./README.ja.md)

**[▶ Play Now](https://spookychen.github.io/dead-shuffle/)**　·　Solo Tactical Card Game　·　繁體中文 / English / 日本語　·　v1.9

[Rulebook PDF v1.9 (Traditional Chinese)](https://spookychen.github.io/dead-shuffle/downloads/%E5%B1%8D%E6%8E%A7-v1.9-%E5%AF%A6%E9%AB%94%E7%89%88%E8%A6%8F%E5%89%87%E6%9B%B8.pdf) · [Print & Play PDF (A4, Trilingual)](https://spookychen.github.io/dead-shuffle/downloads/Dead-Shuffle-v1.9-Print-and-Play-A4.pdf)

For double-sided printing, use A4 portrait, 100% actual size, flip on long edge. The PDF includes 15 cards, shared card backs, and 1 HP tracker. Card illustrations were generated with AI.

One zombie, 12 face-up cards. Can you line up the killing blow before it breaks through the defense line?

Before your first action, the zombie enters space 1 and immediately resolves its entry effects. Each turn, you act first, and then the zombie usually advances 1 space to the right. **Reduce the zombie's HP to 0 to win.** If it ends a turn on space 12, you still get one last turn to act. If it leaves space 12 alive, you lose.

## First Time Playing

1. Open [Dead Shuffle](https://spookychen.github.io/dead-shuffle/) on mobile or desktop and tap any card to start. Tap **New game** in the top-right corner to deal a fresh row.
2. The default difficulty is **Easy (8 HP)**. Five difficulties are available: Beginner (7 HP), Easy (8 HP), Standard (9 HP), Hard (10 HP), and Nightmare (12 HP). Nightmare always includes Shotgun, Grenade, Sniper Rifle, Ram Truck, Thorn Wall, and Technician, draws 5 of the other 6 regular cards, and never places the Technician on space 1. Leave the deal code blank for a random shuffle, then tap **Start game**.
3. If the Shotgun is in the row, tap it to inspect its damage: 3 on the same space, 2 on an adjacent space, 1 two spaces away, and unusable beyond range 2. You can tap **Cancel** and wait for the zombie to get closer.

First launch defaults to Traditional Chinese. Tap the globe icon at the top of the board to switch languages without losing your current game.

If space 1 is the Thorn Wall, the zombie takes 1 damage on entry and skips its next step; Decoy only skips its next step; Civilian heals 0 HP at full HP and is marked spent. After setup entry resolves, you begin Turn 1.

Hard (10 HP) still uses free draw. If the Shotgun is not drawn into the row, the deck's maximum total damage is not enough to defeat the zombie.

## v1.9 Free Draw & Technician

- Choose 1 Site card, then draw 11 of the 12 regular cards (including Technician) and shuffle all 12 into a row. Site uses code `8`, and Technician uses code `C`.
- **Technician** restores one spent Attack, Move, or Trap card anywhere in the row back to unused. Tap Technician → **Choose a card to repair** → select a target → **Confirm repair**. Humans and Sites cannot be repaired, and repairing does not activate the card.
- **Ram Truck** deals 1 damage per Obstacle entered during the push (both passed-through spaces and landing space; the starting space does not count). Entry effects still resolve only on the landing space.

## Site Card: Mutation Zone

Tap **New game** and select **Mutation Zone** under **Choose a site**. Each game combines 11 drawn regular cards with 1 fixed Site card. First launch defaults to Blood Bank. You can replay the same deal code with different Sites.

- If the zombie starts on the Mutation Zone, it is accelerated from Turn 1. Walking into it accelerates the zombie starting next turn; being pushed into it accelerates the zombie starting this turn's zombie phase. Acceleration lasts for the rest of the game.
- You still take one action per turn, while an accelerated zombie takes two separate 1-space steps per phase, resolving each space in order. Entering Scout, Survivor, or Technician on either step immediately marks it spent. Entering Civilian also resolves immediately.
- Triggering Thorn Wall or Decoy on the first step cancels the second step; triggering it on the second step cancels the first step of next turn. Tripwire blocks one step; Ram Truck stops the entire turn. Barricade must be activated manually.
- You only get a final turn if the zombie finishes its phase on space 12. If its first step lands on space 12, the second step can escape the row immediately.

**Try this deal**: Select Mutation Zone and enter deal code `8795012346AB`. Pass on Turn 1—the zombie advances from the Mutation Zone to space 3, making Scout and Survivor spent along the way. Pass again and it steps onto the Thorn Wall on space 4, taking 1 damage and stopping there.

## Activation Range

Range is measured from the zombie's current space in both directions (same space = 0). After a Scout swap, range is recalculated from the new layout, and you may use any eligible active card.

| Card | Distance from Zombie | Usable Spaces (Zombie on Space 5) |
| --- | --- | --- |
| Barricade, Tripwire | 0–1 spaces | Spaces 4, 5, 6 |
| Ram Truck | 0–2 spaces | Spaces 3, 4, 5, 6, 7 |

Ram Truck pushes right if the truck is to the zombie's left, and pushes left if it is on the zombie's right or on the same space. It pushes up to 2 spaces within spaces 1–12. Each Obstacle actually entered deals 1 damage (starting space excluded). Spent Obstacles still deal collision damage.

**Try swapping**: Enter deal code `0367289A5B14`. The zombie is on space 1 and the Ram Truck is on space 12, out of range. Use Scout to swap spaces 2 and 12, then activate the Ram Truck on space 2. The zombie stops in place for the turn with no collision damage.

## Lost Cards & AUTO Effects

**Use or move the Scout, Survivor, and Technician before the zombie reaches them.** If any of them starts on space 1, it is immediately marked spent. During play, whenever the zombie walks or is pushed onto one of them, it immediately becomes spent without activating. Only the landing space counts as entry. Pushing the zombie back or swapping the card does not restore it.

**The gold "AUTO" badge** marks cards that trigger automatically under their listed conditions. Thorn Wall and Decoy trigger when the zombie enters while unused (and can trigger again if repaired). Blood Bank triggers on every entry; Mutation Zone triggers if starting there or on first entry. Civilian resolves immediately when the zombie enters or pauses on its space, and is spent even at full HP. Barricade and Tripwire are activated manually.

**Try this deal**: Select Easy (8 HP) and enter `0923456718AB`. Passing on Turn 1 loses the Survivor on space 2. Tap **Undo**, then swap spaces 2 and 5 instead. On Turn 2 you can use Survivor to swap spaces 1 and 5, bringing the Shotgun ahead of the zombie.

## Choose One Action Each Turn

| Action | How It Works |
| --- | --- |
| Use card | Tap a card to inspect its effect and range, then tap **Confirm**. Active cards under or behind the zombie still work if in range. Used active cards are marked spent. |
| Swap | Tap **Swap**, choose any two cards to the zombie's right, check the preview, then tap **Confirm swap**. They do not need to be adjacent. Spent cards can be swapped (status stays with the card). Site cards cannot move. |
| Pass | Tap **Pass** to go straight to the zombie phase. Useful for waiting until the zombie walks into range. |

### Four Practical Tips

- **Use Scout to swap and strike.** Tap **Scout** → **Start swap**, choose two cards, and tap **Swap & pick**. You can then play any eligible active card under the new positions, or choose **Swap only**.
- **Use Survivor's "Guide to safety" to recover passed cards.** Swap one card on the zombie's left with one card on its right. Spent cards and Survivor itself are eligible on both sides, with spent status moving with each card. The card under the zombie and Site cards cannot be chosen. Chain it after Scout to swap twice in one turn.
- **Use Ram Truck to buy a swap window.** Usable within 0–2 spaces, pushing up to 2 spaces in the ram direction within the row. Deals 1 damage per Barricade, Tripwire, or Thorn Wall hit and stops the zombie from advancing this turn. Pushing it from space 5 back to space 3 lets you rearrange movable cards on spaces 4 and 5 next turn.
- **Watch both healing sources.** Blood Bank heals 1 HP on every entry, including when pushed back into it. Civilian heals 1 HP immediately when the zombie enters or pauses on its space (spent even at full HP). Neither can heal past starting HP.

To view all regular cards and the chosen Site's abilities, tap the book icon **Rules** at the top of the board, then select **Card guide**.

**Try chained swaps**: Select Standard (9 HP) and enter `0823456719AB`. Pass on Turn 1. On Turn 2, use Scout to swap spaces 5 and 10, then tap **Swap & pick**. Tap Survivor on space 5 → **Start swap**, select spaces 1 and 5, and tap **Confirm both swaps**. The Shotgun moves to space 5 while the zombie only reaches space 3. A single **Undo** reverts the entire Turn 2.

## Try a Ram Truck Challenge

Tap **New game**, select Blood Bank and **Standard (9 HP)**, and enter deal code `9B623451780A`. Try to defeat the zombie before it enters the Blood Bank on space 10.

<details>
<summary>Show 13-turn walkthrough</summary>

| Turn | Action | Outcome |
| --- | --- | --- |
| 1–5 | Tap **Pass** 5 times | Decoy stops the zombie for an extra turn; it reaches space 5. |
| 6 | Use Ram Truck | Pushes back to space 3, hitting Tripwire; 8 HP left. |
| 7 | Swap Sniper Rifle (space 4) with Shotgun (space 11) | Zombie walks onto space 4, right onto the Shotgun. |
| 8 | Use Shotgun | Same space deals 3 damage; 5 HP left. |
| 9 | Use Sniper Rifle | Space 5 to space 11 is distance 6, dealing 2 damage; 3 HP left. |
| 10–12 | Pass 3 turns | Zombie hits Thorn Wall (2 HP left) and reaches space 8. |
| 13 | Use Grenade | Same space deals 2 damage—you win! |

</details>

## Undo, Replay & Share

- **Undo** steps back multiple turns in a row (`Ctrl + Z` or `⌘ + Z` on desktop). A Scout swap and its follow-up action are undone together.
- **Resuming saved games** keeps the ruleset from when that game started. Tapping **New game** or **Replay** uses the current v1.9 rules (space 1 entry resolves at setup; Civilian triggers immediately on entry or pause).
- **Replay** restarts the exact same deal to test another line. Open **Turn log** to review positions and HP for every turn.
- **Share a deal** by tapping **Deal** below the board to copy the starting deal code, and send it along with the Site and difficulty. Friends can paste it into **New game** to play the same puzzle.
- **History** keeps your 100 most recent finished games, win rates by Site and difficulty under the current rules, and playtest notes. Data stays in your browser and is never uploaded automatically. Use **Export history** to back up or share (review your notes first).

## Add to Home Screen on iPhone

Open [Dead Shuffle](https://spookychen.github.io/dead-shuffle/) in Safari, tap **Share** → **Add to Home Screen** → **Add**. You can then launch it directly from the green skull icon on your home screen.
