# Plunkiva Studio: privacy policies and terms of service

One static site for every Plunkiva Studio game, hosted on **Cloudflare Pages** from this repo (every push to `main`
publishes it) at **https://plunkiva-studio-p-p.pages.dev**. Contact for all games: plunkivastudio@gmail.com.

| Game | Privacy Policy | Terms of Service |
|---|---|---|
| Tiny Rex: Dino Town | https://plunkiva-studio-p-p.pages.dev/tinyrex/privacy-policy/ | https://plunkiva-studio-p-p.pages.dev/tinyrex/terms-of-service/ |

| Path | Page |
|---|---|
| `/` | All games (front page) |
| `/<game>/` | One game: links to both pages |
| `/<game>/privacy-policy/` | Privacy Policy |
| `/<game>/terms-of-service/` | Terms of Service |

`<game>` is the game name before any `:`, lowercase, letters and digits only ("Tiny Rex: Dino Town" → `tinyrex`).
Each game folder also keeps `legal-settings.json` (the answers the pages are made from).

## Adding or changing a game
Don't edit the HTML by hand: the Plunkiva Core Kit writes it.
1. In the game's Unity project: **Tools → Plunkiva → Legal Pages (Privacy + Terms)**.
2. *Site folder* = your local clone of this repo, *Site address* = the Cloudflare Pages address (both remembered).
3. Check the answers → **Write to the studio legal site**. It writes `<game>/…` and rebuilds this front page.
4. Commit and push this repo. Cloudflare Pages publishes it in a minute.
5. Put the two addresses in the game's Platform Config (privacy / terms URL), the Play Console (App content → Privacy
   policy) and AdMob.

## Cloudflare Pages setup (once)
Workers & Pages → Create → Pages → **Connect to Git** → this repo → Framework preset *None*, build command empty,
build output directory `/` → Save and Deploy.
