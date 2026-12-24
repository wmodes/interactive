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
| wheel-of-programming | [wmodes/wheel-of-programming](https://github.com/wmodes/wheel-of-programming) | v1.2 |
| ludic-oracle | [wmodes/ludic-oracle](https://github.com/wmodes/ludic-oracle) | v1.0 |
| render-roulette | [wmodes/render-roulette](https://github.com/wmodes/render-roulette) | v1.0 |
| parchment | [wmodes/parchment](https://github.com/wmodes/parchment) (fork of curiousdannii/parchment) | modes-v1.0 |
| asteroids | [wmodes/asteroids](https://github.com/wmodes/asteroids) (fork of jphamilton/asteroids) | modes-v1.0 |
| vinyl | [wmodes/vinyl](https://github.com/wmodes/vinyl) | v1.4.2 |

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

## Deploying to modes.io

modes.io serves this repo from a checkout on the web server (web1.wmod.es), at
`/srv/data/web/vhosts/modes.io/htdocs/interactive`, owned by the site user `wp-modesio`.
A deploy is a `git pull` there; nothing else changes on the server.

1. Release the piece in its own repo: tests pass, CHANGELOG entry, `git tag -a vX.Y`, push
   the branch and the tag. (A piece's github.io site updates from its own default branch; the
   shelf does not.)
2. Move the piece here (see "Move a piece to a new release" above), update its row in the
   Pieces table and add a line under `## [Unreleased]` in CHANGELOG.md, commit, push.
3. Pull on the server. This needs SSH access to web1.wmod.es as `debian` (SSH key; `sudo` to the
   site user needs no password). If you have no access, ask Wes to run it:

       ssh debian@web1.wmod.es 'D=/srv/data/web/vhosts/modes.io/htdocs/interactive
       sudo -u wp-modesio -H git -C $D pull -q --recurse-submodules </dev/null
       sudo -u wp-modesio -H git -C $D submodule update --init -q </dev/null
       sudo -u wp-modesio -H git -C $D/<name> describe --tags'

   The last line prints the tag now served. (`ls` on that folder as `debian` is refused; that
   is expected.)
4. Check from outside: `https://modes.io/interactive/<name>/` loads and serves the new files
   (for example `curl -s https://modes.io/interactive/<name>/<a changed file> | head`).

Don't:

- edit, copy (scp, rsync) or delete files on the server: every change goes through git;
- pin a submodule to a branch instead of a tag;
- run `du`, `find` or `grep -r` on the server (it hosts several sites and is slow to scan);
- move or remove a piece without first searching every site on web1 for pages that embed it
  (Unavoidable Disaster embeds parchment and asteroids).

WordPress posts only link to `https://modes.io/interactive/<name>/`, so a deploy never needs a
post edit.

See [LEXICON.md](LEXICON.md) for the words used here and [CHANGELOG.md](CHANGELOG.md) for history.

## License

The shelf itself is released under the [MIT License](LICENSE). Each piece carries its own
license in its own repo.
