# CastbarGCDHud development

## Lua checks

Run these checks from the addon root. Use StyLua 2.5.2, Selene 0.31.0, and Lua 5.1.5. All five Lua modules in the TOC are maintained here, including the radial renderer.

```powershell
stylua --check .
selene .
git diff --check
```

Use `stylua --verify .` to apply formatting and check that the parsed code is equivalent. Run `luac -p` on each TOC-listed Lua file before release. Keep the Selene declarations in `wow.yml` limited to globals used by the addon.

Use UTF-8, LF, four spaces, and the 80-column wrapping guide. Keep nonempty functions, loops, and multi-branch conditionals multiline. Separate neighboring multiline blocks with a blank line and group related declarations together.

## WoW references

Use the `wow-blizzard-ref` skill and the installed Retail exports for client API and UI questions. Code is under `D:/World of Warcraft/_retail_/BlizzardInterfaceCode/Interface/AddOns/` and art is under `D:/World of Warcraft/_retail_/BlizzardInterfaceArt/Interface/`. If the export is missing, stale, or of unknown build, ask in chat for a matching export before drawing build-specific conclusions. Compare remote UI sources only when explicitly requested.
