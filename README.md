# Director Simulator

Play a film-school graduate who builds a career to legendary status. Phases: Develop, Finance, Prep, Shoot (day by day), Post, Release, plus series mode (renewals, season arcs). Includes stats, five reputation tracks, random events (strikes, pandemic, scandals), awards (Oscars, Cannes, Venice, Sundance, Emmys, Golden Globes, BAFTAs), eras from 1970 to today, 3 save slots, achievements, difficulty modes, sandbox mode, seeded runs, and a legacy ending.

## Play on iPhone (GitHub Pages)
1. In the GitHub app or github.com in Safari: New repository, name it `director-sim`, public.
2. Add file > Upload files, choose `index.html` (and optionally this README and LICENSE), Commit.
3. Settings > Pages > Source: Deploy from a branch > `main` / `(root)` > Save.
4. After about a minute, open `https://YOUR-USERNAME.github.io/director-sim/`.
5. Safari Share > Add to Home Screen to play like an app.

## Modding
All content lives in the `D` object at the top of the script in `index.html` (people, events, genres, words). You can also paste JSON on the title screen, e.g. `{"people":[["lead","Name",80,40,3,"Quirk","Agency"]]}`. Person format: role, name, skill, ego, base fee in $M, quirk, agency.
Real-name mods are unofficial fan content, not affiliated with or endorsed by any real person or company.

## Tests
Open the game with `#test` at the end of the URL to run the self-tests (RNG determinism, funding economy, scheduling, events).
