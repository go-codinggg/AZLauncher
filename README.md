# AZLauncher

A lightweight, modern launcher for Minecraft: Java Edition, built with Tauri
(Rust + JavaScript). Windows only for now.

> AZLauncher is an unofficial, non-commercial personal project. It is not an
> official Minecraft product and is not approved by or associated with
> Mojang or Microsoft.

## Features

- **Modpack instances:** every modpack has its own folder, version and mods
- **Mod loaders:** Fabric, Quilt, Forge and NeoForge (or plain Vanilla)
- **Automatic install:** pressing Play downloads the game, libraries, assets
  and the right Java version if anything is missing, with a progress screen
- **Mod manager:** add, remove, enable and disable mods, drag and drop .jar
  files, open the mods folder, and the list refreshes by itself
- **Mod checks:** a mod built for a different loader is rejected instead of
  breaking the modpack
- **Lightweight mode:** applies low-end game settings (shorter render
  distance, simpler graphics, capped FPS) the first time a modpack launches

## Sign-in and account safety

- Players sign in with their own Microsoft account using the official
  Microsoft device code flow (Microsoft, then Xbox Live, then Minecraft services).
- Before an instance can be created or the game launched, the launcher
  verifies that the account owns Minecraft: Java Edition and has a Java profile.
  If verification fails, nothing can be created or launched.
- The refresh token is encrypted with AES-256-GCM. The key is kept in
  Windows Credential Manager. Passwords are never seen or stored.
- Players can sign out or switch accounts at any time.
- There is no AZLauncher server. No account data, tokens or analytics
  are sent anywhere except to Microsoft, Xbox and Mojang's own services.

## Where files come from

| What | Source |
|---|---|
| Minecraft, libraries, assets | Mojang's official servers |
| Fabric / Quilt profiles | meta.fabricmc.net / meta.quiltmc.org |
| Forge / NeoForge installers | Official Forge and NeoForged maven repositories |
| Java runtime | Eclipse Adoptium |

Mods are added by the player. AZLauncher does not download mods from any
mod hosting site.

## Tech

Tauri 2, Rust (reqwest, tokio, aes-gcm, keyring) and vanilla JavaScript.
