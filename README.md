# [<img src="./browser/icon.png" width="40" align="left" alt="QHDcord">](https://github.com/QHDcord/QHDcord) QHDcord

[![Equibop](https://img.shields.io/badge/Equibop-grey?style=flat)](https://github.com/QHDcord/Equibop)
[![Tests](https://github.com/QHDcord/QHDcord/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/QHDcord/QHDcord/actions/workflows/test.yml)
[![Discord](https://img.shields.io/discord/1173279886065029291.svg?color=768AD4&label=Discord&logo=discord&logoColor=white)](https://equicord.org/discord)

QHDcord is a fork of [Vencord](https://github.com/Vendicated/Vencord), with over 300+ plugins.

You can join our [Discord server](https://equicord.org/discord) for commits, changes, chatting, or even support.

### Included Plugins

Our included plugins can be found [here](https://equicord.org/plugins).

## Installing / Uninstalling

Windows

- [GUI](https://github.com/QHDcord/Equilotl/releases/latest/download/Equilotl.exe)
- [CLI](https://github.com/QHDcord/Equilotl/releases/latest/download/EquilotlCli.exe)

MacOS

- [GUI](https://github.com/QHDcord/Equilotl/releases/latest/download/Equilotl.MacOS.zip)

Linux

- [GUI](https://github.com/QHDcord/Equilotl/releases/latest/download/Equilotl-x11)
- [CLI](https://github.com/QHDcord/Equilotl/releases/latest/download/EquilotlCli-Linux)
- [AUR](https://aur.archlinux.org/packages?O=0&K=equicord)

```shell
sh -c "$(curl -sS https://raw.githubusercontent.com/QHDcord/QHDcord/refs/heads/main/misc/install.sh)"
```

## Installing QHDcord Devbuild

### Dependencies

[Git](https://git-scm.com/download) and [Node.JS LTS](https://nodejs.dev/en/) are required.

Install `pnpm`:

> :exclamation: This next command may need to be run as admin/root depending on your system, and you may need to close and reopen your terminal for pnpm to be in your PATH.

```shell
npm i -g pnpm
```

> :exclamation: **IMPORTANT** Make sure you aren't using an admin/root terminal from here onwards. It **will** mess up your Discord/QHDcord instance and you **will** most likely have to reinstall.

Clone QHDcord:

```shell
git clone https://github.com/QHDcord/QHDcord
cd QHDcord
```

Install dependencies:

```shell
pnpm install --frozen-lockfile
```

Build QHDcord:

```shell
pnpm build
```

Inject QHDcord into your desktop client:

```shell
pnpm inject
```

Build QHDcord for web:

```shell
pnpm buildWeb
```

After building QHDcord's web extension, locate the appropriate ZIP file in the `dist` directory and follow your browser’s guide for installing custom extensions, if supported.

Note: Firefox extension zip requires Firefox for developers

## Credits

Thank you to [Vendicated](https://github.com/Vendicated) for creating [Vencord](https://github.com/Vendicated/Vencord) & [Suncord](https://github.com/verticalsync/Suncord) by [verticalsync](https://github.com/verticalsync) for helping when needed.

## Star History

<a href="https://star-history.com/#QHDcord/QHDcord&Timeline">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=QHDcord/QHDcord&type=Timeline&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=QHDcord/QHDcord&type=Timeline" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=QHDcord/QHDcord&type=Timeline" />
  </picture>
</a>

## Disclaimer

Discord is trademark of Discord Inc., and solely mentioned for the sake of descriptivity.
Mentioning it does not imply any affiliation with or endorsement by Discord Inc.
Vencord is not connected to QHDcord and as such, all donation links go to Vendicated's donation link.

<details>
<summary>Using QHDcord violates Discord's terms of service</summary>

Client modifications are against Discord’s Terms of Service.

However, Discord is pretty indifferent about them and there are no known cases of users getting banned for using client mods! So you should generally be fine if you don’t use plugins that implement abusive behaviour. But no worries, all inbuilt plugins are safe to use!

Regardless, if your account is essential to you and getting disabled would be a disaster for you, you should probably not use any client mods (not exclusive to QHDcord), just to be safe.

Additionally, make sure not to post screenshots with QHDcord in a server where you might get banned for it.

</details>
