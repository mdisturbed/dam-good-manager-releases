# Testing the beta

Thanks for helping. You don't have to do all of this, and even one section is useful.

New here? [Install the app](README.md#install) first.

## What to try

**Library**

- Compare the mod count and the on/off switches with the game's own mod manager. They should match.
- Open **Needs attention**. Each mod there should say what it's missing.
- Search for a mod, then filter by faction.

**Playsets**

- Make a playset for a faction you play. You can start it from the mods that are on in the game now. Then add a mod that needs another one, and the app should offer to add both.
- Make a mod set, which is a group of mods you can reuse, and add it to the playset.
- Apply the playset with Timberborn closed. You should see the list of changes first.
- Start the game. The mods that are on should match the playset.
- Press **Undo the last apply**. Your earlier mods should come back.
- Export the playset, then import it again.

**Discover**

- Open **Discover**. You should see rows of factions, maps and mods that you don't have, and each card should open its Workshop page.
- Switch maps and mods between **Top rated** and **Newest**. Both should fill with items.
- Subscribe to something in Steam, then go back to the app. Its card should go away once Steam has downloaded it, and it should show up in your Library.

**Crash test**

A test takes 10 to 15 minutes, and you can use your Mac while it runs.

- Quit Timberborn, open a playset and press **Test 5 cycles**. The game should start, play and close without you touching it.
- Read the result. It should be Passed, Passed with errors, Crashed or Not responding.
- If it crashed, press **Find the mod causing it**. Keep the app open until it ends, then check that your playset still has all its mods.

## What to report

- The app shows the wrong mods, or the wrong ones on.
- Your mods didn't come back after an undo, a test or a search.
- A test passed, but the game crashed when you played with the same playset.
- A test crashed, but the game runs fine with the same playset.
- The search named the wrong mod, or couldn't name one.
- Anything that confused you, even if it worked.

Use the [bug form](../../issues/new/choose), one problem per report. The [FAQ](https://github.com/mdisturbed/dam-good-manager-releases/wiki/FAQ#what-should-i-send) lists what helps most.

If a test finds a mod that really is broken, the mod's author is the one who can fix it. I'd still like to hear that the test caught it.

## Known limits

**Crash tests**

- **They don't build anything.** They catch crashes while loading, when a new game starts, and as the weather and cycles change. A mod that only breaks when you place one of its buildings will still pass.
- **They play a special new game.** Cycles are short, with 6 good days and 3 of drought or badtide, and the beavers don't eat or drink. A playset with no faction is tested as Folktails.
- **They don't test your saves.** A test always starts a new colony on the map you pick.
- **They apply the playset.** Your mod settings change to that playset when a test starts.
- **They leave a save behind.** Each one is called "Dam Good test" plus more text, and you can delete it.
- **They won't start with a required mod missing.** The app tells you which one.

**Finding the mod that crashes**

- **It can take a while.** Around 70 mods needs about 8 rounds, which can be up to an hour and a half. The app has to stay open the whole time.
- **It can't always name one mod.** If two mods each cause a crash, it says "No single mod".
- **It's the newest part.** It has found a pretend crash planted in a 9-mod playset, and hasn't been tried on a mod that's really broken.

**The app**

- **Mac only.** Windows and SteamOS come after the beta.
- **Keep Steam open.** If Steam is closed when you press Play or start a test, Steam asks you to approve "custom arguments" first.
- **Subscribing happens in Steam.** The app opens the Workshop page, but can't subscribe for you.
- **The faction list comes from Steam's Factions tag.** It includes some add-ons and patches, and it needs an internet connection.
- **Required mods come from the mod's own file.** If an author lists one only on the Workshop page, the app can miss it.
- **Mod sets own their mods.** To turn off a mod that came from a mod set, change the set.
- **It has run on two Macs so far.** It looks for Timberborn in every Steam library, but a library on another drive is untested.
