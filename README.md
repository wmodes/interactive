# interactive

The shelf for [modes.io/interactive](https://modes.io/interactive/).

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

## Pieces

| Piece | Repo | Release |
|---|---|---|
| clouds | [wmodes/clouds](https://github.com/wmodes/clouds) | v1.0 |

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
