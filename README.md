<p align="center"><img src="icon.png" width="128" alt=""></p>

<h1 align="center">Five Nights at Freddy's</h1>

*Five Nights at Freddy's* (2014) by Scott Cawthon is a horror game: as the night guard of a
pizzeria, watch the cameras and keep its mascots out of your office until six in the morning. It
contains flashing lights, loud noises and many jump scares. This runs the Windows version on Linux
with Wine.

- [What you need](#what-you-need)
- [NixOS](#nixos) · [Debian, Ubuntu, Mint](#debian-ubuntu-mint) · [Fedora](#fedora) ·
  [Arch](#arch) · [Other Linux](#other-linux) · [Windows](#windows) · [macOS](#macos)
- [Playing](#playing)
- [How it works](#how-it-works)
- [If something doesn't work](#if-something-doesnt-work)
- [Licenses](#licenses)

## What you need

The game itself, `Five Nights at Freddy's.7z`. It is not in the git repository; the zip version of
this project has it, unpacked, in the folder `Game`.

| File | SHA-256 |
| --- | --- |
| `Five Nights at Freddy's.exe` | `99acfd14e8dfce3155f897e13180aa210586c786372d3c767759cdc373f9c544` |

Also about 0.8 GB of disk space.

## NixOS

To just try it, without installing anything on your system (needs flakes turned on):

```sh
nix run github:KaleniG/five-nights-at-freddys -- install ~/Downloads/"Five Nights at Freddy's.7z"
nix run github:KaleniG/five-nights-at-freddys
```

To install it, add the flake and turn it on:

```nix
# flake.nix
inputs.five-nights-at-freddys = {
  url = "github:KaleniG/five-nights-at-freddys";
  inputs.nixpkgs.follows = "nixpkgs";
};
```

```nix
# NixOS configuration
imports = [ inputs.five-nights-at-freddys.nixosModules.default ];
programs.five-nights-at-freddys.enable = true;
hardware.graphics.enable32Bit = true;  # the game is a 32-bit program
```

or, with Home Manager:

```nix
imports = [ inputs.five-nights-at-freddys.homeManagerModules.default ];
programs.five-nights-at-freddys.enable = true;
```

Rebuild, then install the game itself once:

```sh
five-nights-at-freddys install ~/Downloads/"Five Nights at Freddy's.7z"
```

After that, *Five Nights at Freddy's* is in your app menu.

From the zip, without GitHub: `url = "path:/where/you/unpacked/it";`, or `nix run path:. -- install`
and then `nix run path:.` in the unpacked folder.

Options, with their defaults:

```nix
programs.five-nights-at-freddys = {
  gameFolder = null;  # where the game goes; e.g. "$HOME/Games/FiveNightsAtFreddys"
                      # null: ~/.local/share/five-nights-at-freddys
  package = …;        # the launcher itself
};
```

There is also `overlays.default`, which adds `pkgs.five-nights-at-freddys`.

## Debian, Ubuntu, Mint

```sh
sudo dpkg --add-architecture i386 && sudo apt update
sudo apt install wine wine32:i386 7zip xdotool gcc libx11-dev libxrandr-dev
```

Then, in the folder with this README:

```sh
./five-nights-at-freddys install    # with the file or a folder behind it, if it is somewhere else
./five-nights-at-freddys menu       # adds it to your app menu
./five-nights-at-freddys            # starts it
```

## Fedora

```sh
sudo dnf install wine 7zip xdotool gcc libX11-devel libXrandr-devel
```

Then the same three commands as for [Debian](#debian-ubuntu-mint).

## Arch

```sh
sudo pacman -S wine 7zip xdotool gcc libx11 libxrandr
```

Then the same three commands as for [Debian](#debian-ubuntu-mint).

## Other Linux

Install Wine 10 or newer with support for 32-bit programs, and `7z` (or `bsdtar`) for the archive,
`xdotool`, `gcc` with the headers of X11. Then use the same three commands as for
[Debian](#debian-ubuntu-mint).

## Windows

The script isn't for it. Unpack the file and start `FiveNightsatFreddys.exe`. Not tested here.

## macOS

[CrossOver](https://www.codeweavers.com/crossover) may run it, with the same steps as on Windows.
Not tested here.

## Playing

It is played with the mouse. Escape or Alt + F4 leaves the game.

All commands:

```
five-nights-at-freddys                  start the game
five-nights-at-freddys install [FILE]   set everything up
five-nights-at-freddys menu             add the game to the app menu (not needed on NixOS)
five-nights-at-freddys status           show what is installed where
```

Everything, also your progress, is in `~/.local/share/five-nights-at-freddys`; to keep it somewhere
else, set `FIVENIGHTSATFREDDYS_DIR` to that folder, or `gameFolder` on [NixOS](#nixos). To remove
everything, delete that folder and, if you used `menu`, also
`~/.local/share/applications/five-nights-at-freddys.desktop` and
`~/.local/share/icons/hicolor/256x256/apps/five-nights-at-freddys.png`.

## How it works

The game gets a Wine folder of its own. Only one bit in the installed copy is changed, see the next
paragraph.

**Memory.** Windows gives old programs 2 GB of memory. With Wine, that isn't enough for all the
pictures and sounds of this game, and it would crash in the middle of playing. One bit at the start
of a program says that it can handle 4 GB. The script sets it before the game starts.

**The installer.** The file is an installer that somebody put around the game. `install` only takes
the game itself out of it; nothing else in there is used or started.

**Full screen.** The game switches the screen to a small resolution. With Wine's setting
`EmulateModeset`, Wine enlarges the picture instead, and the real screen stays as it is.

**The black bars.** White pieces of the game's window can stay beside the picture. `bars.c`, a small
program, paints them black a few times while the game starts.

**While it starts,** the game shows a small window and white areas before its picture. `cover.c`, a
small program, keeps the screen black until the picture is there.

Tested in December 2026 with Wine 11.21 on NixOS with GNOME. The other systems are not tested.

## If something doesn't work

- **"the game is already open", but it isn't:** something of Wine is still running;
  `WINEPREFIX=~/.local/share/five-nights-at-freddys/wine wineserver -k` ends it.
- **To see what Wine says:** start it from a terminal with `WINEDEBUG=` in front; the messages are then
  in `wine.log` in the game's folder.

## Licenses

- The script, the Nix files and this text: [MIT](LICENSE).
- The game and its pictures, including the one in `icon.png`: © Scott Cawthon. This project has nothing to do
  with them. Please don't upload the game here or ask for it in the issues.

`./make-zip "Five Nights at Freddy's.7z"` packs this project together with the game into a zip in `dist/`, or in the
folder you name behind it, for your own computers (needs `zip` and `7z`).
