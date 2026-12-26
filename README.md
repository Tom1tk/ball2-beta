# Ball² beta

Hamsters in balls, grappling, swinging and smashing into each other in mid-air. This page has the test builds.

## Download

| Your computer | Version | Click to download |
|---|---|---|
| **Linux** | playable-12 | [**Download for Linux**](https://github.com/Tom1tk/ball2-beta/releases/download/playable-12/Ball2-playable-12-Linux.tar.gz) (343 MB) |
| **Mac** | playable-11; playable-12 is coming | [**Download for Mac**](https://github.com/Tom1tk/ball2-beta/releases/download/playable-11/Ball2-playable-11-Mac.zip) (383 MB) |
| **Windows** | | Not available yet |

Everyone who plays together needs the same version. Until the Mac has playable-12, Linux players can use [playable-11 for Linux](https://github.com/Tom1tk/ball2-beta/releases/download/playable-11/Ball2-playable-11-Linux.tar.gz) to play with someone on a Mac.

**New in playable-12:** a new look with real shadows, and detailed graphics settings. [All changes](https://github.com/Tom1tk/ball2-beta/releases/tag/playable-12)

New to it? Start with **Tutorial and practice** in the main menu.

**Please try playing against someone on another computer,** on the same network or over Steam. Nobody has tried that yet, so it is where your reports help most. [Report a problem](https://github.com/Tom1tk/ball2-beta/issues/new)

# Installing

There is no installer: unpack it and play.

## Mac

1. Download the Mac file above and double-click it to unpack.
2. Double-click `Ball2`. The Mac will refuse the first time, because the test build is not signed.
3. Open **System Settings > Privacy & Security**, scroll down and choose **Open Anyway**. After that it opens normally.

## Linux

1. Download the Linux file above and unpack it: `tar xf Ball2-*-Linux.tar.gz`
2. Run `Ball2.sh` in the new folder.
3. It needs a graphics card and driver with Vulkan 1.1 or newer. If it says a Vulkan device could not be created, update your graphics driver first.

## Controls

| Action | Keyboard and mouse | Gamepad |
|---|---|---|
| Steer, look | WASD, mouse | Left stick, right stick |
| Left and right hook (hold) | Left and right mouse button | LT, RT |
| Stop reeling in (hold) | Left Shift | LB |
| Boost (hold to charge, let go) | Space | RB |
| Dodge | Q, E | D-pad left, right |
| Pause | Esc | Menu |

Keys can be changed in Settings. The first start takes a few seconds longer: the game tests your graphics card and chooses the quality. If it still runs slowly, turn on **Low spec** in Settings > Graphics. **Show FPS** in Settings > Display (Settings > Graphics in playable-11) shows the frame rate; please send it along if you report slow play.

## Playing online

Everyone needs the same version of the game.

- **On the same network:** one player chooses **Play online > Host game**, then the mode, arena, players and bots. The others choose **Play online > Join game** and pick it from the list. **Quick match** joins a game on your network, or hosts one.
- **Over the internet:** everyone starts Steam and signs in, then starts Ball². The host chooses **Host game** with **Who can join: Steam**, then **Invite friends** (I, or Y on a gamepad). Anyone else on Steam can also find the game under **Join game**. No router settings are needed. This is new and has not been tried between two people yet.
- **Steam shows the game as "Spacewar".** That is Steam's test game, which Ball² borrows until it has its own page. Your Steam name is shown to others in the list of games.
- **If a firewall asks when you host,** allow private networks. If nobody on your network can find the game, the firewall is the first thing to check.

## Updating or removing

Download the new version and delete the old folder. Your settings are kept.

## Telling us about a problem

Say which version you have (it is in the file's name), Mac or Linux, your graphics card, what you were doing and what happened. A screenshot helps.
