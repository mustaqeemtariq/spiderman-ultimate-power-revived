# Spider-Man: Ultimate Power – Revived

[![Spider-Man leaping between New York rooftops with an antidote ahead](screenshots/rooftops.jpg)](screenshots/rooftops.jpg)

[Download the latest APK](https://github.com/mustaqeemtariq/spiderman-ultimate-power-revived/releases/latest/download/spiderman-ultimate-power.apk) · [Installation guide](#install) · [Report a problem](#reporting-a-problem)

> Gameloft developed the original game. Spider-Man and related characters belong to Marvel. This unofficial fan project is independent of Gameloft and Marvel.

## What I did

I brought Gameloft’s Android game back to modern 64-bit phones. Run across New York, jump between rooftops and fight your way through the campaign offline. Your progress, suits and personal bests stay on your phone.

[![Chapter 1 with the next mission highlighted and the Green Goblin waiting at the end of the route](screenshots/chapter-one.jpg)](screenshots/chapter-one.jpg)

### Suits, upgrades and VIP

Pick a suit on the home screen to see its ability. All ISO-8 packs are free in the shop. You can spend ISO-8 to unlock suits like Miles Morales and Iron Spider. Other suits unlock through chapter progress or mission rewards.

You can also earn currency through play and spend it on power-ups. Claim the largest ISO-8 pack to activate VIP and get 20% off eligible power-ups and revives.

[![The suit selection screen with Spider-Man and four locked costumes](screenshots/suits.jpg)](screenshots/suits.jpg)

### Survival and weekly challenges

Complete five Easy missions in Chapter 1 to unlock Survival. The red badge on the running icon shows how many daily quest rewards are left. It starts at three and drops by one for each reward you earn. Tap the icon to see your quests and progress.

The leaderboard shows your own best score. Use the reward button to see your weekly goal. Win three missions to earn 5,000 coins. The challenge resets on Monday.

Former social challenges use your own scores. You don’t need a Facebook account, a Gameloft login or a connection to the original servers.

### Graphics and performance

I rebuilt the native helper library for ARM64. Android compiles the game code on your phone. The renderer uses full-color textures and requests 4× anti-aliasing when supported. The game keeps its original 32 FPS target because movement and timers depend on the frame rate.
On Android 9 and later, the game gives the graphics thread display priority and aligns frame submission with the display refresh cycle.

Sound effects play on a separate thread to reduce gameplay stutter. The release requires Android 5.0 or newer.

| Collecting the antidote | Pause controls |
|:---:|:---:|
| [![Spider-Man running toward the antidote](screenshots/antidote.jpg)](screenshots/antidote.jpg) | [![Pause menu with sound, music, Help and Main Menu controls](screenshots/pause.jpg)](screenshots/pause.jpg) |

## Install

1. On an ARM64 Android phone, open the [latest release](https://github.com/mustaqeemtariq/spiderman-ultimate-power-revived/releases/latest) and download **spiderman-ultimate-power.apk** under **Assets**.
2. Open the APK. If Android asks, allow your browser or file manager to install this app.
3. Tap **Install** or **Update**. The APK includes the game data.

**Updating?** Install over your existing Revived build to keep your save. Android requires matching signatures. If you have the original Gameloft app or a differently signed build, Android may reject the update. Uninstalling or clearing storage deletes local progress.

## Display settings

Starting with [v0.1.3](https://github.com/mustaqeemtariq/spiderman-ultimate-power-revived/releases/tag/v0.1.3), you can play at the game's original 800 × 480 proportions. On Android 9 or later, open the game once, then long-press its icon on a launcher that supports app shortcuts.

Choose **Display settings → Original (5:3)** to keep the picture centered without stretching. Black bars fill any extra space. Choose **Full screen** to return to the default. The game remembers your choice.

## Update notifications

On Android 13 or later, choose **Allow** to receive update alerts. You can decline and keep playing offline. To change your choice, open **App info → Notifications** and reopen the game.

When notifications are enabled, a separate Android job checks GitHub when you open or return to the game and about once a day when online. You’ll get one silent **Game updates** notification per newer stable version. Tap **Download** to open the release page. Downloads and installation are manual. Checks require a publicly accessible GitHub release.

## Reporting a problem

On Android 9 or later, open the game once, then long-press its icon and choose **Bug report** on supported launchers. After a recorded crash, you can also choose **View report** when the game next opens.

Select **Copy report** or **Export report**. Reports stay on your device until you share them. They include the app version, device model, Android version, CPU architectures, recent activity transitions and the latest recorded failure. Android 11 or later may also provide a native crash or freeze reason.

Review the report before [opening an issue](https://github.com/mustaqeemtariq/spiderman-ultimate-power-revived/issues). Include the chapter, mission, suit and what you were doing when the problem occurred.

## Credits

- Gameloft developed the original *Spider-Man: Ultimate Power*.
- Spider-Man and related characters belong to Marvel.
