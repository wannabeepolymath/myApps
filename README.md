# myApps

Download links for all my apps. This repo is public and holds **only releases** (DMGs and update files). Each app's source code stays in its own private repo.

## Download links

| App | Download | All versions |
| --- | --- | --- |
| Witty | https://github.com/wannabeepolymath/myApps/releases/download/witty/Witty.dmg | [witty-v*](https://github.com/wannabeepolymath/myApps/releases?q=witty-v&expanded=true) |
| Clueless | https://github.com/wannabeepolymath/myApps/releases/download/clueless/Clueless.dmg | [clueless-v*](https://github.com/wannabeepolymath/myApps/releases?q=clueless-v&expanded=true) |

These links never change. Put them on websites, READMEs and anywhere else.

## How it works

`releases/latest/download/...` only works for one release per repo, so it can't serve several apps. Instead every app has two kinds of release here:

| Release (tag) | What it holds | Changes |
| --- | --- | --- |
| `<app>` (e.g. `witty`) | the newest build, under a fixed file name (`Witty.dmg`), plus the app's update files | Updated in place on every release. Its title is always `<App> <version>`, e.g. `Witty 0.4.2`. |
| `<app>-v<version>` (e.g. `witty-v0.4.2`) | that exact build | Never changes. This is the version history. |

The fixed link is `https://github.com/wannabeepolymath/myApps/releases/download/<app>/<File>.dmg`.

## Releasing a new version

Each app's release script does all of this. Run it from the app's own repo:

- **Witty** (`heywitty`): `bun run release yes` (`tools/release.sh`)
- **Clueless** (`clueless`): `bun release yes` (`apps/desktop/scripts/release.ts`)

To do it by hand (e.g. for a new app), with `APP=witty FILE=Witty.dmg VERSION=0.4.3`:

```bash
R=wannabeepolymath/myApps
# 1. The permanent, versioned release
gh release create "$APP-v$VERSION" "$FILE" -R $R --title "Witty $VERSION" --notes-file notes.md --latest=false
# 2. Replace the file in the fixed release, then retitle it with the new version
gh release upload "$APP" "$FILE" -R $R --clobber
gh release edit "$APP" -R $R --title "Witty $VERSION"
```

Upload first, then retitle. Witty's updater reads the version from the title, so it must never name a version whose file isn't uploaded yet.

## Adding a new app

```bash
R=wannabeepolymath/myApps
gh release create myapp-v1.0.0 MyApp.dmg -R $R --title "MyApp 1.0.0" --notes "MyApp 1.0.0" --latest=false
gh release create myapp        MyApp.dmg -R $R --title "MyApp 1.0.0" --notes "Always the newest MyApp." --latest=false
```

Then add a row to the table above. Its link is `https://github.com/wannabeepolymath/myApps/releases/download/myapp/MyApp.dmg`.

## Auto-updates

| App | Update feed |
| --- | --- |
| Witty | `https://api.github.com/repos/wannabeepolymath/myApps/releases/tags/witty`: version from the release title, `Witty.dmg` checked against GitHub's sha256 digest |
| Clueless | electron-updater `generic` provider at `https://github.com/wannabeepolymath/myApps/releases/download/clueless`: reads `latest-mac.yml` and the zip it names |

Clueless uploads the zip and its blockmap before `latest-mac.yml`, so the feed never names a file that isn't there yet.

**Older installs:** Witty ≤ 0.4.2 and Clueless ≤ 0.1.1 check the old repos (`witty-download`, `clueless-download`) for updates. The release scripts still publish each new version there too, so those installs get one update that moves them over to this repo. Once nobody runs those versions, delete that step from the scripts and archive the old repos. Don't delete them: archived repos keep serving their files.

## Rules

- Never push app code here. The only commit is this README.
- Keep the repo public. Release files in a private repo need a GitHub login to download.
- Never delete or rename an `<app>` release. That breaks the links and the updaters.
