# Pinksy — script catalog

Open `index.html` in a browser. No build step or server needed. Keep `computer.svg` (illustration) and `favicon.svg` (icon) next to it.

Search accepts number, title, game and tags. The heart adds a card to **Saved**. Favorites persist in the current browser when local storage is available.

The **Copy** button on a card copies its loadstring. **Preview** opens the description, the same loadstring and a large copy button below it. The page never loads or runs external Lua code — it only copies text.

| # | Card | Loadstring |
| --- | --- | --- |
| 01 | MM2 Xmas Autofarm | `loadstring(game:HttpGet("https://pastefy.app/nKk5Dfol/raw"))()` |
| 02 | MM2 Pulse Hub | `loadstring(game:HttpGet("https://pastefy.app/FZaqlHmQ/raw"))()` |
| 03 | MM2 Overdrive | `loadstring(game:HttpGet("https://pastefy.app/vJq74kUj/raw"))()` |
| 04 | MM2 Spawner | `loadstring(game:HttpGet("https://pastefy.app/j2udJI5I/raw"))()` |
| 05 | MM2 StarPets Exploit | `loadstring(game:HttpGet("https://pastefy.app/1tDFXMtE/raw"))()` |
| 06 | MM2 Freeze Trade | `loadstring(game:HttpGet("https://pastefy.app/UHtvK5XM/raw"))()` |
| 07 | Universal Hub | `loadstring(game:HttpGet("https://pastefy.app/Vscqrvou/raw"))()` |

Cards live in the `scripts` array in `index.html`. `id` sets the URL hash and favorites key, `name` and `detail` are the text, `loadstring` is the code to copy, `status` and `updated` drive the badges, `filters` and `tags` are categories and labels. The featured card has `featured: true`.
