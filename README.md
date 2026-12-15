# interactive

The interactive works on [modes.io](https://modes.io), the portfolio of artist and educator
Wes Modes: small games, toys, generators and tools that run in the browser. Each one is served
at `https://modes.io/interactive/<name>/` and usually presented inside a portfolio post.

This repo is the **shelf**: it gathers those works in one place, records exactly which version
of each is live, and is what the server deploys from. The works themselves live in their own
repos; this one only points to them.

## The rule

Everything on the shelf is a **pinned release of a piece that lives in its own repo**.
This repo holds no code of its own: only submodules, this README, and the changelog.

- Each piece is a submodule at `<name>/`, served at `https://modes.io/interactive/<name>/`.
- Each submodule is pinned to a release tag in the piece's repo.
- A piece whose served files sit in a subfolder of its repo publishes a `release` branch
  containing only those files (`git subtree split --prefix=<folder> -b release`), and the
  submodule tracks that branch.
- Pieces bundle their own helpers (players, libraries); nothing on the shelf depends on
  anything else on the shelf.
- Files a piece writes while running never go in git.

## Where pieces come from

[webexperiments](https://github.com/wmodes/webexperiments) is the incubator: nothing depends
on it. When an experiment fledges:

1. It moves to its own repo, with GitHub Pages turned on.
2. Its folder in webexperiments becomes a redirect stub pointing to the repo's github.io site,
   so there is only ever one copy of the source.
3. It goes on the shelf here, pinned to its first release tag.

Code that started in someone else's repo comes onto the shelf as a **fork** under wmodes:
our changes are committed on a `modes` branch (made the fork's default), tagged `modes-v1.0`,
`modes-v1.1`, and so on, and the fork's README says what it changes. The upstream licence
stays. A fork is frozen on purpose when something outside modes.io embeds it; pull from
upstream only after checking everything that embeds it.

## Pieces

| Piece | Repo | Release |
|---|---|---|
| clouds | [wmodes/clouds](https://github.com/wmodes/clouds) | v1.0 |
| decision | [wmodes/decision-maker](https://github.com/wmodes/decision-maker) | v1.0 |
| wheel-of-programming | [wmodes/wheel-of-programming](https://github.com/wmodes/wheel-of-programming) | v1.1 |
| ludic-oracle | [wmodes/ludic-oracle](https://github.com/wmodes/ludic-oracle) | v1.0 |
| render-roulette | [wmodes/render-roulette](https://github.com/wmodes/render-roulette) | v1.0 |
| parchment | [wmodes/parchment](https://github.com/wmodes/parchment) (fork of curiousdannii/parchment) | modes-v1.0 |
| asteroids | [wmodes/asteroids](https://github.com/wmodes/asteroids) (fork of jphamilton/asteroids) | modes-v1.0 |
| vinyl | [wmodes/vinyl](https://github.com/wmodes/vinyl) | v1.0 (Spotify sign-in broken; fix in progress) |

## Working with the shelf

Clone with the pieces:

    git clone --recurse-submodules https://github.com/wmodes/interactive.git

Move a piece to a new release:

    git -C <name> fetch --tags
    git -C <name> checkout <tag>
    git add <name>
    git commit -m "<name>: <tag>"

Add a piece:

    git submodule add https://github.com/wmodes/<repo>.git <name>
    git -C <name> checkout <tag>
    git add .gitmodules <name>
    git commit -m "Add <name> at <tag>"

See [LEXICON.md](LEXICON.md) for the words used here and [CHANGELOG.md](CHANGELOG.md) for history.

## License

The shelf itself is released under the [MIT License](LICENSE). Each piece carries its own
license in its own repo.
