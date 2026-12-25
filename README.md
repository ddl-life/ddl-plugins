# ddl-plugins

Plugins of the DDL platform. A plugin has no special rights: it uses the same contract as everybody else's.

> [!WARNING]
> A draft. The manifests are checked, but nothing runs them yet.

`data/` holds the data types, one folder per topic:

`common` · `notes` · `people` · `places` · `calendar` · `diary` · `tasks` · `projects` · `money` · `travel` · `health` · `media` · `collections` · `passwords`

```text
data/money/
  plugin.toml     name, version, types taken from other plugins, views
  traits/         sets of properties shared by several types
  types/          one file per type: properties, storage, rules, access, how it looks
  extends/        properties added to types of other plugins, such as a trip to an expense
```

`connectors/` (Telegram, mail, calendars) and `managers/` (sorting the inbox) will come later.

## Check

Clone [ddl-sdk](https://github.com/ddl-life/ddl-sdk) next to this repository. Editors find the schemas there too.

```bash
cd ../ddl-sdk && npm install && npm run check
```

How a manifest works: [type manifests](https://github.com/ddl-life/ddl-wiki/blob/main/data/type-manifests.md) (in Russian).
