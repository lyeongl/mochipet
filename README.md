<div align="center">
  <img src="gallery/hero.gif" alt="MochiPet" width="100%" />
  <h1><img src="gallery/icon.png" alt="" width="44" align="absmiddle" />&nbsp;MochiPet</h1>
  <p>A macOS desktop pet that shows you whether each Claude Code session<br>is working, waiting for approval, or done.</p>
  <p>
    <img alt="License" src="https://img.shields.io/badge/license-MIT-yellow" />
    <img alt="Swift" src="https://img.shields.io/badge/Swift-6.3-F05138?logo=swift&logoColor=white" />
    <img alt="macOS" src="https://img.shields.io/badge/macOS-15%2B-000000?logo=apple&logoColor=white" />
    <img alt="Release" src="https://img.shields.io/github/v/tag/lyeongl/mochipet?label=release&color=6f42c1" />
  </p>
  <p><b>English</b> · <a href="README.ko.md">한국어</a></p>
</div>

---

## Supported AI tools

- **Claude Code**: the `claude` CLI in a terminal. Click the pet to bring up that session's terminal window. (Requires the Accessibility permission.) The name tag shows the session name you set with `/rename`.
- **Claude Desktop**: sessions in the Code tab. Click the pet to open that session. The name tag shows the session name.

## Features

- **Session state at a glance**: the pet hammers while Claude is working, shows a `!` while a permission request is pending, and jumps under falling confetti when the turn ends. It keeps celebrating until you click it or look at that session.
- **One pet per session**: each session where you run `/pet on` gets a pet. Its name tag appears when you hover over the pet, and while the pet waits for approval or celebrates. The pet leaves when the session ends, or when you archive or delete the session in Claude Desktop.
- **Three pixel-art pets**: a bunny, a dog, and a cat, each in several patterns and colors.
- **Plays on its own**: when idle, it walks, naps, fishes, rides a balloon, and more. It climbs your windows and stands on top of them, and pets bump into each other.
- **Pick it up**: drag a pet with the mouse and drop it anywhere.
- **Right-click a pet**: change its kind, pattern, or color, shuffle the color, or turn it off.
- **Session list in the menu bar**: the paw icon lists every session with its state. Click a row to jump to that session.
- **Menu bar controls**: from the same menu you can gather all pets onto the current screen, shuffle every color, choose whether a random pick comes from the Patterns row or the Colors row, change opacity and size, keep pets on the ground, or hide them all.
- **Auto-on**: turn on "Auto-on" in the menu bar, and a pet appears when you send the first prompt in a session, without `/pet on`. A session you turned off with `/pet off` stays off.
- **Floating session list**: pop the session list out of the menu bar into a small window of its own. It behaves like any other window: other windows can cover it, and it shows up in Mission Control. Click the pin to keep it above other windows and on every desktop. It remembers its position and size.

## Install

macOS only. Requirements:

- Xcode Command Line Tools (`xcode-select --install`)
- Claude Code or Claude Desktop

Run the command below in a terminal.

```bash
claude plugin install mochipet --marketplace lyeongl/mochipet
```

- `/pet on` works from the next session you open. The first run takes 10–20 seconds while the pet app builds.
- The plugin includes five hooks and the `/pet` skill. Your `~/.claude/settings.json` is left untouched.
- Menus are in Korean when Korean is your Mac's first language, and in English otherwise.

### Update

```bash
claude plugin update mochipet@mochipet
```

After updating, follow these steps.

1. Quit Claude Desktop completely (`Cmd+Q`) and open it again. In a terminal, exit `claude` and run it again. In sessions that were already open, the pet's state can stop updating until you restart them.
2. Run `/pet on` in any session. The pet app starts in the new version and a paw icon appears in the menu bar.
3. To use Auto-on, click the paw icon and turn on "Auto-on". The switch stays on, and from the next update you can skip step 2: the pet turns on at the first prompt.
4. If you use the `claude` CLI in a terminal, grant the Accessibility permission again. The update rebuilds the pet app, and macOS treats the rebuilt app as a new one.

### Uninstall

```bash
claude plugin uninstall mochipet@mochipet
```

- Pet state and settings (opacity, size, and so on) live in the plugin's data folder, so they are removed too.
- To also remove the marketplace entry, run `claude plugin marketplace remove mochipet`.

### Upgrading from 1.x

1.x was installed with `git clone` and `./install.sh`. Before installing 2.x, remove the old install by running the command below in the folder you cloned. With both installed, every hook runs twice.

```bash
./install.sh uninstall
```

## Usage

Type these in a Claude session.

| Command | What it does |
|---|---|
| `/pet on` | Turns on this session's pet. Kind and color are picked at random, favoring ones no other pet is using |
| `/pet on session name` | Turns it on with a name tag. Without a name, the session name (in a terminal, the name you set with `/rename`) becomes the name tag |
| `/pet kind dog` | Changes the kind: `bunny`, `dog`, or `cat` |
| `/pet color` | Picks a new color at random |
| `/pet color pink` | Sets the color by name (see the chart below) or by hue angle (0 to 360) |
| `/pet color default` | Resets to that kind's default color |
| `/pet name new session name` | Changes the name tag |
| `/pet off` | Turns the pet off |

## Screenshots

<table align="center">
  <tr>
    <td align="center" colspan="2" width="33%"><img src="gallery/working.gif" alt="Working" width="160" /></td>
    <td align="center" colspan="2" width="33%"><img src="gallery/waiting.gif" alt="Waiting for approval" width="160" /></td>
    <td align="center" colspan="2" width="33%"><img src="gallery/done.gif" alt="Done" width="160" /></td>
  </tr>
  <tr>
    <th align="center" colspan="2">Working</th>
    <th align="center" colspan="2">Waiting for approval</th>
    <th align="center" colspan="2">Done</th>
  </tr>
  <tr>
    <td align="center" colspan="6"><img src="gallery/idle.gif" alt="Idle" width="640" /></td>
  </tr>
  <tr>
    <th align="center" colspan="6">Idle</th>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="gallery/menu.png" alt="Menu bar" width="310" /></td>
    <td align="center" colspan="2"><img src="gallery/float.png" alt="Floating list (light)" width="310" /></td>
    <td align="center" colspan="2"><img src="gallery/float.dark.png" alt="Floating list (dark)" width="310" /></td>
  </tr>
  <tr>
    <th align="center" colspan="2">Menu bar</th>
    <th align="center" colspan="2">Floating list (light)</th>
    <th align="center" colspan="2">Floating list (dark)</th>
  </tr>
  <tr>
    <td align="center" colspan="6"><img src="gallery/context.png" alt="Right-click on a pet" width="330" /></td>
  </tr>
  <tr>
    <th align="center" colspan="6">Right-click on a pet</th>
  </tr>
</table>

### Colors

![A bunny, dog, and cat in every color. Patterns on top, colors below](gallery/colors.png)

## Development

Every picture is drawn in code (`Sources/Pet.swift`), so the repository has no sprite files.

```bash
./build.sh
```

Builds `MochiPet.app` and runs the self-test. It prints `selftest ok` when the test passes.

```bash
./build.sh gallery
```

Builds, then regenerates the pictures and GIFs in `gallery/` from the same drawing code. Run it after you change how a pet or a panel looks.

## License

[MIT](LICENSE)
