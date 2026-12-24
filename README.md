# skirmishgames

Index page for skirmishgames.app. A single static page, served by GitHub Pages.

## Files

- `index.html`: the whole site. No build step.
- `CNAME`: tells GitHub Pages to serve this repo at skirmishgames.app. Do not delete it.

## Apps

Each app lives in its own repo and its own subdomain.

| App | Repo | Address |
| --- | --- | --- |
| 6: Siege - The Board Game | 6-Siege-The-Board-Game | 6siege.skirmishgames.app |
| 7TV Casting Office | 7TV-Casting-Office | 7tv.skirmishgames.app |
| Achtung Panzer! | Achtung-Panzer | achtungpanzer.skirmishgames.app |
| Black Powder Red Earth | bpre-force-builder | bpre.skirmishgames.app |
| Breacher | breacher | breacher.skirmishgames.app |
| Company of Heroes | Company-of-Heroes | coh.skirmishgames.app |
| Detective: City of Angels | Detective-City-of-Angels | detective.skirmishgames.app |
| Earth Under Siege | Earth-Under-Siege | eus.skirmishgames.app |
| Fortune and Glory | Fortune-and-Glory | fang.skirmishgames.app |
| Heroes System Tactical Scale | HSTS | hsts.skirmishgames.app |
| Imperial Assault Toolkit | Star-Wars-Imperial-Assault | swia.skirmishgames.app |
| NearPresent | NearPresent | nearpresent.skirmishgames.app |
| Pulp Alley | Pulp-Alley | pulpalley.skirmishgames.app |
| Rogue Warriors | Rogue-Warriors | roguewarriors.skirmishgames.app |
| SAS: Rogue Regiment | sas | sas.skirmishgames.app |
| Star Wars Rebellion War Room | Star-Wars-Rebellion | swr.skirmishgames.app |
| Total War: ROME - The Board Game | Rome-Total-War | rtw.skirmishgames.app |
| Under Our Sun | Under-Our-Sun | underoursun.skirmishgames.app |
| World of Tanks Miniatures Game | world-of-tanks-miniatures-game | wot.skirmishgames.app |

Cards sit in two groups, Miniature wargames and Board games, alphabetical within each group. Each card has a `data-tags` attribute (`builder`, `cards`, `missions`, `rules`) that drives the filter chips; the search box matches any text on the card. Update the game count in the intro and the meta description when adding or removing a card. The "Tools made by other people" section at the bottom of `index.html` links to tools hosted elsewhere (Arsenal, Star Wars Imperial Assault, Star Wars Legion).

## Adding an app

1. In the app repo, open Settings, then Pages, and set the custom domain to the new subdomain.
2. At the DNS provider, add a CNAME record for the subdomain pointing to `skirmishgames.github.io`.
3. Add a card to `index.html` in the right group, with its `data-tags`, and update the game count.
