# rep-course-driving. Open Coach content pack

Reference **content pack** for [Open Coach](https://github.com/ameksike/coach). It is the canonical
fixture used to exercise remote repository registration, install, update, rollback and uninstall.

## What is in here

| Package | Kind | Path | Version |
|---|---|---|---|
| `@ameksike/quiz/politics-global` | quiz | `data/quiz/politics/global` | 1.1.0 |
| `@ameksike/course/driving-b` | course | `data/course/driving` | 2.0.1 |
| `@ameksike/theme/dark-driving` | theme | `data/theme/dark-driving` | 1.0.0 |

The manifest is [`coach.json`](coach.json) (schema v1). It states only what is worth stating:
everything else has a default, so a pack of your own can start at six lines. See
[PACK.spec.md](../../doc/spec/PACK.spec.md) for what may be omitted and what each omission resolves
to. Run `npm run pack:manifest` in this directory to recompute `integrity` and `size`.

The `course` package declares `"branch": "develop"`, which is how one manifest publishes content
living on more than one branch.

## Branches

| Branch | Purpose |
|---|---|
| `main` | stable channel: the versions listed above |
| `develop` | next channel: `politics-global` bumped to 1.2.0, used to test *check-updates* and *update* |

## Consuming it from Open Coach

1. Sign in with an account that has the **content install** permission.
2. Go to **Repositories → Add repository**.
3. Origin `GitHub`, URL `https://github.com/ameksike/rep-course-driving`, ref `main`.
4. **Validate** → the manifest is fetched and its packages listed with their audience and size.
5. **Install** the packages you want. They are published under `@ameksike/…` so they can never
   collide with content from another repository.
6. **Check updates** contacts the repository once (a single commit pointer request) and only
   downloads anything when the pointer actually moved.

Equivalent API call:

```bash
curl -X POST http://localhost:3000/api/v1/content/repositories \
  -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
  -d '{"origin":{"type":"github","url":"https://github.com/ameksike/rep-course-driving","ref":"main"}}'
```

## Maintaining the pack

Never edit `integrity` or `size` by hand. From the Open Coach repository root:

```bash
npm run pack:manifest -- ../rep-course-driving             # recompute integrity/size/locales
npm run pack:manifest -- ../rep-course-driving --check     # CI: fail if the manifest drifted
npm run pack:manifest -- ../rep-course-driving --bump politics-global=minor
```

The integrity of a package is a SHA-256 over the sorted list of `relativePath\0sha256(bytes)` of its
files, with text files CRLF-normalised so a Windows checkout produces the same hash as a Linux one.

## Licence

Code and manifest: MIT. Quiz and course content: CC-BY-4.0. See [LICENSE](LICENSE).
