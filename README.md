# HRnet components

The four React components that replace the jQuery plugins of HRnet. Each one lives in `packages/`, has its own README, tests and default CSS, and is published on npm.

| Package | Replaces | Folder |
| --- | --- | --- |
| [`hrnet-p14-modal`](https://www.npmjs.com/package/hrnet-p14-modal) | `jquery.modal.js` | [`packages/react-modal`](./packages/react-modal) |
| [`hrnet-p14-data-table`](https://www.npmjs.com/package/hrnet-p14-data-table) | DataTables | [`packages/data-table`](./packages/data-table) |
| [`hrnet-p14-select`](https://www.npmjs.com/package/hrnet-p14-select) | jQuery UI selectmenu | [`packages/select`](./packages/select) |
| [`hrnet-p14-date-input`](https://www.npmjs.com/package/hrnet-p14-date-input) | jQuery datetimepicker | [`packages/date-input`](./packages/date-input) |

```bash
npm install hrnet-p14-modal hrnet-p14-data-table hrnet-p14-select hrnet-p14-date-input
```

## Development

```bash
bun install
bun run test      # tests of every package (Vitest + Testing Library)
bun run build     # builds dist/ in every package
```

## Publishing a package to npm

Run these commands from the package's folder:

```bash
cd packages/data-table

npm login                  # log in to your npm account (Bun has no login command)
bun pm whoami              # check which account you are logged in as

bun pm version patch       # bump the version (patch | minor | major)
bun publish                # builds dist/ through prepublishOnly, then publishes
```

`bun publish` reuses the credentials that `npm login` saves in `~/.npmrc`. Alternatively, set the `NPM_CONFIG_TOKEN` environment variable to an npm access token, which also works in CI without npm.

`bun publish --dry-run` lists the files that would be published without uploading anything. The registry refuses to publish a version that already exists, so bump the version before each publish.
