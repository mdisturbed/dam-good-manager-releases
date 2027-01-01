# FAQ

## Getting started

### Does it work on Windows or Steam Deck?

Not yet. The beta is for Macs with an Apple chip. Windows and SteamOS come after the beta.

### Does it work with copies of Timberborn that aren't from Steam?

No. The app looks for the game and its Workshop mods in Steam's folders.

### How do I update the app?

Quit it, download the newest zip from [Releases](../../releases) and replace the copy in your Applications folder. Your playsets stay, because they're kept in a separate folder. The app doesn't update itself.

### How do I remove it?

Press **Undo the last apply** on the Playsets page, quit the app and drag it to the Trash. Its settings are in `~/Library/Application Support/DamGoodManager`. Delete **DamGoodTester** from `Documents/Timberborn/Mods` if it's there.

## Your mods and saves

### Does it change or delete my mods?

It changes which mods are on and the order they load in. It doesn't change or delete the mod files.

### What about my saves?

It doesn't change them. But a playset turns off every mod that isn't in it, so before you load an old save, apply a playset that has the mods it needs.

### Can it subscribe to mods for me?

No. It opens the mod's Workshop page, and you subscribe there. The mod shows up in the app once Steam has downloaded it.

### Why does it miss a mod that another mod needs?

It reads required mods from each mod's own file. If the author lists one only on the Workshop page, the app can miss it.

### Does it send anything about me?

No. The app has no account, no ads and no tracking. It goes online only to read Timberborn's public Steam Workshop pages and show their pictures.

## Crash tests

### What does a test do?

It applies your playset, starts a new game on the map you pick and plays five short cycles at top speed with nobody touching it. Then it closes the game and shows the result.

### If a test passes, is my playset safe?

It's a good sign, not a promise. A test catches crashes while loading, when a new game starts, and as the weather and cycles change. It doesn't place any buildings, so a mod that only breaks when you build something will still pass. It doesn't test your saves either.

### What is the "Dam Good Tester" mod?

It's a small helper that plays the test game. The app adds it to your Timberborn mods when you start a test.

### There's a new save called "Dam Good test". What is it?

Each test leaves one behind. You can delete it.

### How does it find the mod that crashes?

Press **Find the mod causing it** after a crash. The app switches mods off in groups and tests again until it finds the one. Around 70 mods takes about 8 rounds, which can be up to an hour and a half, and the app has to stay open the whole time. If two mods each cause a crash, it can't name one.

### Steam asks me to approve "custom arguments". Is that normal?

Yes. Steam asks when it was closed as you pressed Play or started a test. Keep Steam open to avoid it.

## Reporting a problem

### What should I send?

Use the [bug form](../../issues/new/choose), one problem per report. A screenshot helps most. For a crash, these help too:

- the newest zip in `Documents/Timberborn/Error reports`
- the game's log, `~/Library/Logs/Mechanistry/Timberborn/Player.log`, copied before you start the game again

Both can show your Mac user name in file paths, and reports here are public. Look through them before you post.

### A test found a broken mod. Should I report it here?

The mod's author is the one who can fix it, so tell them first. I'd still like to hear that the test caught it.
