<p align="center">
  <a href="https://fantastic.dev"><img src="assets/fantastic-dev-logo.svg" width="80" height="80" alt="Fantastic.Dev" /></a>
</p>

<h1 align="center">Convex Env Sync</h1>

<p align="center"><strong>A shared foundation for Convex environment synchronization.</strong></p>

<p align="center">A <a href="https://fantastic.dev">Fantastic.Dev</a> Project</p>

<p align="center">
  <a href="https://fantastic.dev"><img src="https://img.shields.io/badge/Fantastic.dev-94C173?style=for-the-badge&amp;logoColor=0c0e13" alt="Visit Fantastic.Dev" /></a>
  <a href="https://github.com/FantasticDevHQ"><img src="https://img.shields.io/badge/GitHub-0c0e13?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Fantastic.Dev on GitHub" /></a>
  <a href="https://www.youtube.com/@FantasticDevHQ"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="Fantastic.Dev on YouTube" /></a>
  <a href="https://twitter.com/FantasticDevHQ"><img src="https://img.shields.io/badge/Twitter_%2F_X-0c0e13?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="Fantastic.Dev on Twitter / X" /></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@fantastic.dev/convex-env-sync"><img src="https://img.shields.io/npm/v/@fantastic.dev/convex-env-sync?style=flat-square" alt="npm version" /></a>
  <a href="https://www.npmjs.com/package/@fantastic.dev/convex-env-sync"><img src="https://img.shields.io/npm/dm/@fantastic.dev/convex-env-sync?style=flat-square" alt="npm monthly downloads" /></a>
  <a href="https://github.com/FantasticDevHQ/convex-env-sync/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/FantasticDevHQ/convex-env-sync/check.yml?branch=main&amp;style=flat-square&amp;label=checks" alt="Repository checks on main" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/FantasticDevHQ/convex-env-sync?style=flat-square" alt="MIT license" /></a>
  <a href="https://github.com/FantasticDevHQ/convex-env-sync/stargazers"><img src="https://img.shields.io/github/stars/FantasticDevHQ/convex-env-sync?style=flat-square&amp;label=stars" alt="GitHub stars" /></a>
</p>

<p align="center"><a href="#quick-start">Quick start</a> · <a href="#have-my-agent-set-this-up">Agent setup</a> · <a href="docs/architecture.md">Architecture</a></p>

---

Convex Env Sync delivers selected environment values from Doppler to Convex project defaults and exact deployments. Run it as a standalone CLI or call its JavaScript API from your own scripts and CI jobs. **Alchemy is optional**: a separate adapter lets an existing Alchemy stack invoke the same sync engine. Explicit mappings cover development, production, previews and anonymous local worktrees. Source adapters are replaceable; an optional Infisical adapter accepts a caller-owned client.

**Package version: 0.1.10.** See [npm](https://www.npmjs.com/package/@fantastic.dev/convex-env-sync) for currently published versions. Packed consumption and independent consumer acceptance cover local isolation, cloud development apply/rotation, preview initialization/override preservation and read-only development planning. Production mappings are tested with controlled provider responses; live production delivery has not been verified. The consumer acceptance used the non-Alchemy entrypoints; the Alchemy adapter has separate pinned-runtime tests. <!-- x-release-please-version -->

## Quick start

### Have my agent set this up

Copy this into your coding agent in your consuming application:

```text
Use the Convex Env Sync README and consumer guides to set up this consuming application:
https://github.com/FantasticDevHQ/convex-env-sync
https://github.com/FantasticDevHQ/convex-env-sync/blob/main/docs/package.md
https://github.com/FantasticDevHQ/convex-env-sync/blob/main/docs/configuration.md
https://github.com/FantasticDevHQ/convex-env-sync/blob/main/docs/cli.md

Read applicable AGENTS.md and AGENT.md files. Before changing files, inspect
existing code, Git status, the consuming app's package manager, committed
lockfile and Node.js 22.18+ prerequisite, and preserve existing work. Install
the exact npm version in the README into this consuming application with its
package manager and run its in-memory plan first to verify a concrete first
result.

For integration, identify explicit stages, source configs, selection manifests,
exact destination identities and existing credential loaders. Prepare the app's
integration PR with its required checks and evidence. Obtain authorization before
provider writes, provisioning, deployment or publication; the example does
not authorize those operations. Keep secret values out of source, state and proof.

Report changed files, commands run, checks passed, name-only expected
operations, the installed artifact and any unresolved requirements.
```

### Manual setup

Requires Node.js 22.18+. Runtime modules are JavaScript ESM; TypeScript declarations and CommonJS entrypoints are not supplied.

Install from npm in your application:

```sh
npm install @fantastic.dev/convex-env-sync@0.1.10 # x-release-please-version
# or: pnpm add @fantastic.dev/convex-env-sync@0.1.10 # x-release-please-version
```

Try a selection-only plan without credentials or provider access:

```sh
node --input-type=module <<'JS'
import { plan } from '@fantastic.dev/convex-env-sync';
console.log(JSON.stringify(plan({
  source: { APP_REGION: 'example-region' },
  selection: { defaults: '["APP_REGION"]', deployment: '[]' },
}), null, 2));
JS
```

The result is a name-only plan:

```json
{"defaults":[{"name":"APP_REGION","operation":"set"}],"deployment":[]}
```

This first example selects source keys in memory. To compare with an actual destination, configure the [CLI runtime](docs/cli.md) and run a read-only plan:

```sh
npx --no-install convex-env-sync plan --stage preview --config sync.json --runtime sync-runtime.mjs
```

After reviewing the plan, an authorized standalone apply uses the same configuration:

```sh
mkdir -p .env-sync
npx --no-install convex-env-sync apply --stage preview --config sync.json --runtime sync-runtime.mjs --ownership .env-sync/preview.json --approve
```

The [CLI guide](docs/cli.md) contains configuration and runtime examples; no Alchemy setup is required. For a JavaScript script, import `runStage` from `@fantastic.dev/convex-env-sync` and supply the same stage mappings and runtime callbacks. See [public imports and package consumption](docs/package.md). Maintainers can test a candidate before publishing using the [packed CLI fixture](docs/package.md#offline-cli-fixture).

## When secrets update

Changing a secret in Doppler leaves Convex unchanged until you run an apply. Each apply reads fresh selected source values, compares them with the destination, writes changes and verifies readback. A plan only observes and reports changes.

The package has no built-in watcher, polling schedule or webhook handler. Run the CLI or JavaScript API manually or in your existing deployment job. Automatic rotation requires a consumer-owned scheduled job or authenticated webhook handler that invokes an apply for the authorized targets. Updating project defaults alone does not rotate existing deployments; those need explicit updates.

## Optional Alchemy integration

If your application already uses Alchemy, install the documented peer `alchemy@2.0.0-beta.87` and import `Sync` and `syncProvider` from `@fantastic.dev/convex-env-sync/alchemy`. Register the provider in your stack and add a sync resource with explicit stage mappings. Each Alchemy apply invokes the same engine with fresh source reads. Resources that require these values during initialization must depend on the sync's `verified` output.

Only the `/alchemy` entrypoint requires Alchemy. Compatibility with other Alchemy versions is unverified. See the [optional Alchemy integration guide](docs/alchemy.md) for the stack example and dependency ordering.

## Configure a real application

Declare exact stage/source/destination mappings using the [configuration guide](docs/configuration.md). The package does not provision deployments. A cloud target includes its HTTPS URL, team, project, deployment ID and matching deployment type. Anonymous local targets use their checkout-owned identity and protected generated keys. Unknown stages fail before credential loading; there is no fallback to production.

In each Doppler config, provide both selection manifests as JSON array strings, including `[]` for an empty group:

```dotenv
SYNC_CONVEX_DEFAULT_KEYS=["APP_REGION"]
SYNC_CONVEX_DEPLOYMENT_KEYS=["SITE_URL"]
```

Selected keys must exist and the two lists must be disjoint. Invalid manifests, duplicate/conflicting names and unavailable selected values fail before writes. Source access tokens, Convex administrative credentials and control variables must not be selected as application values. Explicitly declare overlays or generated overrides for dedicated values such as a preview URL.

Project/type defaults seed new deployments; they are not live inheritance. An existing deployment changes only through an explicitly authorized update. Manage shared defaults separately from individual preview jobs, and authorize propagation to existing deployments separately.

Use trusted runtime callbacks to read fresh source values and load credentials from an existing secret loader or injected environment. Keep values out of config JSON, resource props, logs, snapshots and plaintext state. Plans and ownership metadata contain identities, names and results, never values or value hashes.

Run a read-only plan first. CLI apply requires `--approve` and a target-scoped `--ownership` file, and the operator must have authorization for that exact operation. Use one ownership path per target across cooperating applies. Unrelated keys are retained; deletion requires both prior ownership and an explicit deletion declaration. An omitted selection is not deletion permission. Apply verifies readback in memory before reporting success. Review the [CLI failure, locking and retry rules](docs/cli.md) before applying, and keep production credentials out of untrusted jobs.

## Documentation

- [Architecture and environment rules](docs/architecture.md)
- [Configuration and manifests](docs/configuration.md)
- [CLI plan/apply and ownership](docs/cli.md)
- [Package exports and consumption](docs/package.md)
- [Optional Alchemy integration and secret-state rules](docs/alchemy.md)
- [Roadmap](https://github.com/FantasticDevHQ/convex-env-sync/blob/main/docs/roadmap.md)
- [Development and worktrees](https://github.com/FantasticDevHQ/convex-env-sync/blob/main/docs/development.md)

## Contributing

Contributions are welcome. Read the
[contributing guide](https://github.com/FantasticDevHQ/.github/blob/main/CONTRIBUTING.md)
and [Code of Conduct](https://github.com/FantasticDevHQ/.github/blob/main/CODE_OF_CONDUCT.md),
and report vulnerabilities privately as described in the
[security policy](https://github.com/FantasticDevHQ/.github/blob/main/SECURITY.md).

Source development needs Node.js 22.18+ and pnpm 12.18.0.

```sh
pnpm install --frozen-lockfile
pnpm check   # core, adapter, package, PR-standard, release and worktree tests
```

See [docs/development.md](https://github.com/FantasticDevHQ/convex-env-sync/blob/main/docs/development.md)
for the full workflow and [AGENTS.md](https://github.com/FantasticDevHQ/convex-env-sync/blob/main/AGENTS.md)
for repository rules. Pull requests follow the
[PR standard](https://github.com/FantasticDevHQ/convex-env-sync/blob/main/docs/pull-request-standard.md);
reference the owning ticket or GitHub issue on each commit. This library
repository has neither an application backend nor frontend. Live integration
acceptance belongs in an authorized consuming application. Publication and
provider changes require owner authorization.

## License

[MIT](LICENSE).
