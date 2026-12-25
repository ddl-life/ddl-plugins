# ddl-plugins

DDL is a personal data platform: **one home for a person's data, and every app works with it.** The name is temporary.

This repository holds our plugins. For now these are data types: TOML manifests in `data/<topic>/`, no code. **It is public, MIT.** Write everything in English; titles for people also in Russian.

## Neighbours

Clone them next to each other, the checks rely on it.

| | |
|---|---|
| [ddl-wiki](https://github.com/ddl-life/ddl-wiki) | All documentation, in Russian. Start with its `README.md` |
| [ddl-sdk](https://github.com/ddl-life/ddl-sdk) | API contract, manifest schemas and checks, examples |
| [ddl-plugins](https://github.com/ddl-life/ddl-plugins) | Data types as TOML manifests |
| [ddl-platform](https://github.com/ddl-life/ddl-platform) | Server, infrastructure |
| [ddl-app](https://github.com/ddl-life/ddl-app) | The main app |

## Check

```bash
cd ../ddl-sdk && npm install && npm run check
```

It checks all types together as one vault. The schemas are there too, so an editor that knows TOML helps while you type.

## Rules of a type

- **The file is named after what it defines:** `types/expense.toml` holds `type = "expense"`.
- **A shared property is a trait.** Look into `common/` and the traits of others before adding a property. One name means one kind of value in the whole vault: `start` cannot be a day here and a moment there.
- **`[uses]` is what a plugin is built from, `[optional]` what it links to.** Both with versions. A link never makes a plugin require another one: every plugin works alone, and the link opens once the other type is installed.
- **The special points to the general.** An expense makes sense without a trip, so Travel adds the link in `extends/`, not Money.
- **Names never change, titles may.** Properties, types and choices are English and are never translated. `title` has `en`, always, and `ru`.
- **Relations are declared once,** with `inverse`: the other side sees them by itself.
- **A locked property cannot name, sort or match objects:** the server cannot read it.
- **`sensitive = true` closes a type** to outside AI and to shares until the person opens it: health, diary, documents, passwords. The check refuses `ai` next to it.
- **Many alike records are rows** (`as = "row"`), things people write about are notes.
- **A comment says why,** not what.

## Versions

A type has `major.minor`, a plugin `major.minor.patch`.

| Change | Type | Also |
|---|---|---|
| New optional property, choice or view | minor | |
| Rename, remove, make required, change the kind | major | `[[migrations]]` that keeps every value |
| Fix that does not touch data | — | patch of the plugin |

Nothing is published yet, so 1.0 may still change without a migration. Say so in the pull request.

## guide.md

AI clients read it before writing. The manifests already refer to it, the files are still missing: [issue #1](https://github.com/ddl-life/ddl-plugins/issues/1). In English, up to 16 KB, five sections: Purpose, Structure, Properties, Rules, Examples. Details: [plugins](https://github.com/ddl-life/ddl-wiki/blob/main/plugins/plugins.md).

## How we work

- **Tasks are GitHub issues,** in the repository where the work happens, in English. Stages are milestones. Before starting, read the issue, its "Blocked by" and the wiki pages it links to.
- **Every change goes through a pull request** with `Closes #…`. Open it without asking. Never push to `main`, never merge, never force-push.
- **Several sessions work at once.** Fetch first, use your own branch, look at the open pull requests, and do not touch the files of somebody else's.
- **Before a pull request:** the check above. If the format itself is missing something, change it in `ddl-sdk` first. Never bend a type around a check.
- **Say what was not tested.** A number from a laptop is not a number from a phone or from AWS.
- **The design changed on the way?** Change the wiki page too, in its own pull request, and link the two. The wiki explains why, the code shows how: do not copy one into the other.
- **Nothing personal and no secrets,** here or in issues: no real names, no records from real vaults, no keys. Examples are invented.
