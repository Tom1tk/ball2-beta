# Ball² beta

Hamsters in balls, grappling, swinging and smashing into each other in mid-air. This page has the test builds.

## Download playable-10

| Your computer | Click to download |
|---|---|
| **Linux** | [**Download for Linux**](https://github.com/Tom1tk/ball2-beta/releases/download/playable-10/Ball2-playable-10-Linux.tar.gz) (332 MB) |
| **Mac** | playable-10 is not ready for the Mac yet. [**Download playable-9 for Mac**](https://github.com/Tom1tk/ball2-beta/releases/download/playable-9/Ball2-playable-9-Mac.zip) (420 MB) |
| **Windows** | Not available yet |

Everyone who plays together needs the same version, so playable-9 and playable-10 cannot join each other. To play with someone on a Mac, use [playable-9 for Linux](https://github.com/Tom1tk/ball2-beta/releases/download/playable-9/Ball2-playable-9-Linux.tar.gz).

**New in playable-10:** faster without a blurrier picture, anti-aliasing choices and a frame rate counter. [All changes](https://github.com/Tom1tk/ball2-beta/releases/tag/playable-10)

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

Keys can be changed in Settings. On Linux, the first start takes a few seconds longer: the game tests your graphics card and chooses the quality. If it still runs slowly, turn on **Low spec** in Settings > Graphics. In playable-10, **Show FPS** in the same place shows the frame rate; please send it along if you report slow play.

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
