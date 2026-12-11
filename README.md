# myApps

This repo is public and holds **only releases** (DMGs and update files). Each app's source code stays in its own private repo.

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

Example: an app called **MyApp**. Its slug is `myapp`: lowercase, no spaces. The slug is the tag name and part of the download link, so pick it once and never change it.

### 1. In the app's source repo, add this repo as the `release` remote, never as `origin`

The app's source code stays in its own private repo (`origin`). This repo is public and only ever receives release files (DMGs), never code. So add it under the name `release`, and disable pushing to it:

```bash
git remote add release https://github.com/wannabeepolymath/myApps.git
git remote set-url --push release DISABLED-never-push-code-here
git remote -v   # origin = your private source repo, release = myApps (push DISABLED)
```

- **Never** run `git remote set-url origin …myApps.git` or `git push release`. Either one would publish the app's source code.
- Releases go up with `gh release … -R wannabeepolymath/myApps`, which uploads files only. GitHub creates the tag itself, and no git push happens.

### 2. Create the first two releases

```bash
R=wannabeepolymath/myApps
# permanent, versioned release (the history)
gh release create myapp-v1.0.0 MyApp.dmg -R $R --title "MyApp 1.0.0" --notes "MyApp 1.0.0" --latest=false
# fixed release (the download link); its title always names the current version
gh release create myapp MyApp.dmg -R $R --title "MyApp 1.0.0" --notes "Always the newest MyApp." --latest=false
```

- The DMG's file name must stay the same in every release (`MyApp.dmg`, no version in it). The link depends on it.
- Always pass `--latest=false`. This repo holds many apps, so GitHub's "Latest" badge means nothing here, and no link or updater may rely on `releases/latest`.

### 3. Use the link

```
https://github.com/wannabeepolymath/myApps/releases/download/myapp/MyApp.dmg
```

Put it on the app's website. Then add a row to the **Download links** table at the top of this README and commit that README change here. README edits are the only commits this repo gets.

### 4. Every later version

Follow **Releasing a new version** above. In order: create `myapp-v<version>`, upload the new `MyApp.dmg` to `myapp` with `--clobber`, then retitle `myapp`. Ideally, script this in the app's repo the way Witty (`tools/release.sh`) and Clueless (`apps/desktop/scripts/release.ts`) do. Their scripts read the `release` remote, or a constant set to `wannabeepolymath/myApps`.

### 5. If the app auto-updates

Point its updater at the app's fixed release, never at `releases/latest`:
- **Electron (electron-updater):** in `package.json` → `build.publish`, set `{ "provider": "generic", "url": "https://github.com/wannabeepolymath/myApps/releases/download/myapp" }`. Each release uploads the zip and blockmap first, then `latest-mac.yml`, to both the versioned and the fixed release.
- **Custom updater:** read `https://api.github.com/repos/wannabeepolymath/myApps/releases/tags/myapp`, take the version from the release title, and check the DMG against the asset's `digest` (sha256).

### Checklist

- [ ] `release` remote added, push disabled, `origin` untouched
- [ ] `myapp-v<version>` and `myapp` releases exist, both `--latest=false`
- [ ] DMG has a fixed name, no version in it
- [ ] Website uses `…/releases/download/myapp/MyApp.dmg`
- [ ] Row added to the table in this README
- [ ] Updater (if any) points at the fixed `myapp` release

## Auto-updates

| App | Update feed |
| --- | --- |
| Witty | `https://api.github.com/repos/wannabeepolymath/myApps/releases/tags/witty`: version from the release title, `Witty.dmg` checked against GitHub's sha256 digest |
| Clueless | electron-updater `generic` provider at `https://github.com/wannabeepolymath/myApps/releases/download/clueless`: reads `latest-mac.yml` and the zip it names |

Clueless uploads the zip and its blockmap before `latest-mac.yml`, so the feed never names a file that isn't there yet.

**Older installs:** Witty 0.4.0–0.4.2 and Clueless ≤ 0.1.1 check the old repos (`witty-download`, `clueless-download`) for updates, via their `releases/latest`. The release scripts still publish each new version there too, so those installs get one update that moves them over to this repo. Once nobody runs those versions, delete that step from the scripts and archive the old repos. Never delete them: archived repos keep serving their files.

- `witty-download` was deleted and recreated on 2026-12-11 with `v0.5.0` (the same `Witty.dmg` as `witty-v0.5.0` here), so Witty 0.4.x updates again.
- `clueless-download` does not exist right now, so Clueless ≤ 0.1.1 can't update itself until it is recreated with a current release.

## Rules

- Never push app code here. The only commit is this README.
- Keep the repo public. Release files in a private repo need a GitHub login to download.
- Never delete or rename an `<app>` release. That breaks the links and the updaters.
