# MTA Freeroam Menu

<p>
  <img src="https://img.shields.io/badge/MTA%3ASA-resource-C8F58A?style=flat-square&labelColor=0C120E" alt="MTA:SA resource"/>
  <img src="https://img.shields.io/badge/Lua-client%20%2B%20server-C8F58A?style=flat-square&labelColor=0C120E&logo=lua&logoColor=C8F58A" alt="Lua"/>
  <img src="https://img.shields.io/badge/UI-HTML%20%2F%20CSS-C8F58A?style=flat-square&labelColor=0C120E" alt="HTML UI"/>
</p>

A freeroam menu for **Multi Theft Auto: San Andreas** servers. The interface is built in HTML and CSS and rendered in game through a CEF browser, with Lua on the client and server.

![Freeroam menu](https://user-images.githubusercontent.com/60513427/224580932-f3d5a8b2-4262-4ea8-bd8e-b91312ebb009.png)

## Install

1. Copy this folder into your server's `mods/deathmatch/resources/` directory, for example as `[gameplay]/freeroam-menu`.
2. Start it from the server console:

   ```
   refresh
   start freeroam-menu
   ```

3. Add `<resource src="freeroam-menu" startup="1" />` to `mtaserver.conf` to start it with the server.

## Files

| File | Role |
|:---|:---|
| `meta.xml` | Resource manifest |
| `s.lua` | Server logic |
| `c.lua`, `root.lua` | Client logic and the in-game browser |
| `index.html`, `style.css`, `MyFont.ttf` | Menu interface |

## Author

Made by **Riyadh Alotaibi** ([@RiyadhAlotaibi](https://github.com/RiyadhAlotaibi)). Discord: `R2.`
