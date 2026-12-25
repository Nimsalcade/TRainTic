# Team manager (`team.html`)

Home, Team, player profiles, Planner, Match reports, Library and Settings. One self-contained page, no server.

- **Data:** one record, `club`, in IndexedDB `v325-club` (store `kv`). `hs.squad` in localStorage is a small copy for the board. Statistics are never stored; they are worked out from finished matches.
- **Board links:** `index.html?squad=xi` and `?squad=<match id>` open the picked team on a board. `?board=<id>&from=practice/<id>` opens a practice diagram with a Done button that returns. Board tokens carry the player's id in `pid`.
- **Practice diagrams** refer to a board and keep a copy, so they survive if the board is deleted.
