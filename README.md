# oli launcher

A small, free desktop launcher for **Minecraft: Java Edition** on Windows, made for joining a private server with friends.

> **Status: in development.** There is no download yet, and the source code is not published here yet. This page describes what the launcher is being built to do.

## What it does

1. The player signs in with their own Microsoft account.
2. The launcher installs the mods, resource packs and shaders that the server uses.
3. It starts the game and connects to the server.

That is all. No news feed, no ads, no list of servers.

## Accounts and privacy

- Players sign in on Microsoft's own sign-in page. The launcher never sees a password.
- A Microsoft account that owns Minecraft: Java Edition is required. There is no offline or "cracked" mode.
- Sign-in tokens are stored only on the player's PC, in Windows Credential Manager. They are not sent to the developer or to the owner of a game server.
- The Minecraft Services API is used only to sign in, to check that the account owns the game, and to read the player's name, UUID and skin.

## Game files and mods

- Game files are downloaded from Mojang's official servers and are not redistributed.
- Mods, resource packs and shaders come from Modrinth or CurseForge where possible. Files that are not available there are sent by the owner of the server.
- Before anything is installed, the player sees the list and agrees to it. Every file is checked against its checksum.

## Contact

Please [open an issue](../../issues) in this repository.

---

## 한국어 소개

친구들과 하는 마인크래프트 자바 에디션 서버에 쉽게 접속하기 위한 Windows용 무료 런처입니다. Microsoft 계정으로 로그인하면 서버에 필요한 모드, 리소스팩, 셰이더를 맞춰 설치하고 바로 접속합니다. **지금은 개발 중이며 아직 내려받을 수 없습니다.**

---

oli launcher is not an official Minecraft product. It is not approved by or associated with Mojang or Microsoft.
