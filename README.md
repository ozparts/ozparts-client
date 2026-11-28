# ozparts-client

Browser helpers shared by Ozparts storefronts. Today it exports one function:

```js
import { checkUserCountry } from "ozparts-client";

// Country from the browser languages; when none matches and checkOnServer is true,
// asks api.ozparts.eu. With allowedCountries, only one of those is returned.
// Returns "" when nothing matches, so the caller picks its own default.
const country = await checkUserCountry(true, ["PL", "DE"]);
```

## Installing

Depend on the release tarball, not on the git repo:

```json
"ozparts-client": "https://github.com/ozparts/ozparts-client/releases/download/v1.1.0/ozparts-client-1.1.0.tgz"
```

A git dependency ships only TypeScript sources, so the package manager has to
install this package's dev dependencies and build it during every install of
the consuming project. In yarn 1 that nested install shares the cache with the
main one and fails at random in CI (`ENOENT` while extracting a tarball). The
tarball holds the built `dist/` and nothing else.

## Development

```sh
npm ci
npm run typecheck
npm run lint
npm test
npm run build
```

## Releasing

1. Bump `version` in `package.json` (and `package-lock.json`: `npm version <x.y.z> --no-git-tag-version`) and merge it to `master`.
2. Tag that commit and push the tag:
   ```sh
   git tag v1.2.0
   git push origin v1.2.0
   ```
3. The `release` workflow checks the tag matches the version, runs the checks,
   packs the tarball and attaches it to a GitHub Release.
4. In the consuming project, point the dependency at the new tarball URL.

A release is immutable: to change it, bump the version and tag again.
