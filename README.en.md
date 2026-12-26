<p align="center"><a href="README.md">日本語</a> ｜ <b>English</b></p>

<p align="center">
  <a href="https://kokuren333.github.io/MineMineShine/"><img src="docs/title.jpg" alt="Title screen of Mine Mine Shine. Tap to open the game in your browser" width="100%"></a>
</p>

<h1 align="center">Mine Mine Shine<br><sub>マインマインシャイン</sub></h1>

<h2 align="center">▶ <a href="https://kokuren333.github.io/MineMineShine/">Play now in your browser</a></h2>

<p align="center">
  Free, nothing to install. On a phone, tap the link or the picture above.<br>
  <a href="https://github.com/kokuren333/MineMineShine/releases/latest/download/MineMineShine_windows_x64.zip">Download for Windows</a>
  ・
  <a href="https://github.com/kokuren333/MineMineShine/releases/latest/download/MineMineShine_linux_x64.tar.gz">Download for Linux</a>
</p>

---

**Dig, hunt, kindle, and dive with your pack.**

A 2D action roguelite. Blast your way down with mines through caves that are different every run.
Kindle the corpse of a monster you have beaten and it joins you, looking just as it did.
The ground and the walls are made of matter, grain by grain: they break, burn and flow.

- **Hunt** — fight with four weapons you carry at once: hammer, blade, pike and cannon.
- **Kindle** — turn fallen monsters into allies (up to 3). Bosses join too, and you can ride them.
- **Build** — line up 739 skills and 200 relics on your weapons and your allies.
- **Dive** — 6 areas, 16 bosses, 48 kinds of monsters. Every seed makes new terrain.
- **Climb** — from the village up into the sky. Reach the top of a tower of barely-reachable jumps and take home 3 rare skills, every time you make it.
- **With friends** — 1 to 4 players. Windows, Linux, browser and phone players share a room with nothing but a passphrase.

<p align="center">
  <img src="docs/village.jpg" alt="The village" width="49%">
  <img src="docs/kindle.jpg" alt="Kindling a fallen monster into an ally" width="49%">
</p>
<p align="center">
  <img src="docs/gatekeeper.jpg" alt="The first boss, the Gatekeeper" width="49%">
  <img src="docs/boss_valley.jpg" alt="The boss of area 2" width="49%">
</p>
<p align="center">
  <img src="docs/ride.jpg" alt="Riding a boss that became an ally" width="49%">
  <img src="docs/mine_blast.jpg" alt="Breaking terrain with a mine" width="49%">
</p>
<p align="center">
  <img src="docs/boss_kiln.jpg" alt="The boss of the lava area" width="49%">
  <img src="docs/inventory.jpg" alt="The inventory: skills lined up on weapons and allies" width="49%">
</p>

## How to play

### Browser

Just open **<https://kokuren333.github.io/MineMineShine/>**.

- The first visit loads about 100 MB (later visits are faster).
- Chrome, Edge or Firefox on a PC is recommended.

### Phones and tablets (add it to your Home Screen to play full screen)

**iPhone and iPad**

1. Open <https://kokuren333.github.io/MineMineShine/> in **Safari**.
2. Tap the **Share button** (the square with an arrow) at the bottom of the screen (top on iPad).
3. Choose **"Add to Home Screen"**.
4. Open the game from the new icon. It starts full screen, without the address bar.

**Android**

1. Open the page in **Chrome**.
2. From the menu (︙) at the top right, choose **"Add to Home screen"** (or "Install app").
3. Open the game from the new icon.

Hold your phone sideways to play. The game fills the screen, with buttons at the left and right edges. Held upright, it asks you to turn the phone.
If the screen does not rotate, turn off the rotation lock.

### Windows

1. Download and unzip [MineMineShine_windows_x64.zip](https://github.com/kokuren333/MineMineShine/releases/latest/download/MineMineShine_windows_x64.zip).
2. Open `MineMineShine.exe`.

The program is not signed, so Windows shows a warning the first time. Choose "More info", then "Run anyway".

### Linux

```sh
tar xzf MineMineShine_linux_x64.tar.gz
./MineMineShine_linux/MineMineShine
```

x86_64, glibc 2.35 or newer (Ubuntu 22.04 and later, for example). Needs X11 and OpenGL.
Sound goes through ALSA. If no sound output is found, the game runs silently.
Built and start-up checked on Ubuntu 26.04. Not yet checked on other systems.

## Playing with friends (1 to 4 players)

1. **Everyone uses the same version.** It is shown at the bottom right of the title screen (now `v34 1226-6C1F`). Windows, Linux and browser players can mix.
2. One player makes a room. It is the same on every version: Title → New game → Multiplayer → Make a room.
3. Tell your friends the passphrase on the screen (4 words).
4. They choose Multiplayer → Join by passphrase and type the same words.

- You can enter a name (up to 12 characters) when you make or join a room. It is shown above your head.
- The passphrase is shown in Roman letters in English and in hiragana in Japanese. Either spelling opens the same room.
- Lost each other? Pause → Warp takes you to another player. With 3 or more players you choose who.

**About the connection.** There is no game server: players connect directly to each other (P2P).
The people you play with can therefore see the IP address of your connection. Play with people you know.
Public WebRTC trackers are used to find each other, and a public STUN server to learn your connection's address.
Some networks and routers cannot connect.

## Controls

| Action | Keyboard and mouse | Phone and tablet |
|---|---|---|
| Walk / look up and down | A, D / W, S | Left stick |
| Jump (hold for height; again in the air while you have stamina) | W | Jump button |
| Dodge | Space | Dodge button |
| Attack (hold to charge) | Left click | Attack button |
| Place a mine (also in mid-air) | Q | Mine button |
| Kindle a corpse into an ally | Right click | Press and hold the corpse |
| Take a skill out of a corpse | Hold S on the corpse | Hold the stick down on the corpse |
| Pick up, use, ride | E | Use button |
| Next weapon | F | Weapon button on the left |
| Call your allies | R | Call button |
| Inventory | Shift | Button at the top right |
| Pause (the controls are shown there) | Esc | Button at the top right |

Gamepads work too. Keys can be changed under Pause → Settings.

## Language

The game starts in English. To switch to Japanese, choose **Settings → Display → Language / 言語** from the title screen or the pause screen.
Your choice is remembered. The English text is still being polished.

## About this version

A test-play version of a game in development (`v34 1226-6C1F`). Expect bugs.
Progress is kept in your browser (browser version) or on your PC (Windows and Linux versions).
Your total play time is shown on the title screen and in the codex.

To try any skill or boss right away, play alone and open Pause → Codex → "Debug" for the debug mode. Runs that use it are not recorded.

## Credits and licenses

- © 2026 kokuren333. Free to play. This repository holds the built game only; the source code is not included.
- Generative AI was used in making this game's code, art, music and sound effects.
- The open-source components and fonts in the game, with their license texts, are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
