# VibeMine Companion: releases

Download page for **VibeMine Companion**, a client-side Fabric mod with quality-of-life tools for
the server play.vibemine.io. The source code is private; this repository only holds the released
jar files.

## Install
1. You need Minecraft **26.3** with **Fabric Loader 0.20.1** or newer and
   [Fabric API](https://modrinth.com/mod/fabric-api).
2. Download `vibemine-companion-<version>.jar` from the [newest release](../../releases/latest)
   and drop it into your `mods` folder.
3. Start the game and join play.vibemine.io. Settings: `/vmc settings` (or Mod Menu, optional).

Later versions install from inside the game: Settings → Updates → Update, then restart.

## What's in a release
- The mod jar, a `.sha512` fingerprint of it, and `release.json` (version, Minecraft version,
  loader, changelog) that the mod's in-game updater reads.
- Releases marked "Pre-release" are test builds; the in-game updater ignores them unless
  "Offer test builds" is switched on.

The mod only displays information. It never sends chat messages or commands, never clicks, moves
or mines for you.
