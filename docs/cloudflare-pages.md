# Deploy to Cloudflare Pages

This site produces static files in `build/` with `@sveltejs/adapter-static`. GitHub Actions builds them and uploads them to the Cloudflare Pages project `hedderich-pro` with `wrangler pages deploy`. Cloudflare runs no build of its own.

## How deployments run

On every push to `main`, the `deploy` job in [`.github/workflows/ci.yml`](../.github/workflows/ci.yml) starts after `check` passes and runs `mise run deploy` with `MISE_ENV=production`. The task builds the site, then uploads `build/` to the Pages branch `main`, which Pages serves on the production domain. Pull requests run `check` only.

Each deployment also gets its own `<hash>.<project>.pages.dev` URL, printed at the end of the deploy step's log.

## One-time setup

### Cloudflare

The project was created with Git integration, and Cloudflare does not convert Git-integrated projects to Direct Upload. Turn off its automatic builds instead, so only Wrangler deploys:

1. Open **Workers & Pages**, select `hedderich-pro`, then **Settings** > **Build** > **Branch control**.
2. Turn off **Enable automatic production branch deployments**.
3. Set **Preview branch** to **None (Disable automatic branch deployments)**.
4. Save. The build command, build output directory, and build variables are no longer used.

Create an API token under **My Profile** > **API Tokens** > **Create Token** > **Custom token**, with the permission **Account** > **Cloudflare Pages** > **Edit**, restricted to this account. Copy the account ID from the dashboard's account home.

### GitHub

In the repository, open **Settings** > **Environments** and create `production`. Under **Deployment branches and tags**, allow only `main`. Add these environment secrets:

| Secret                  | Value                     |
| ----------------------- | ------------------------- |
| `CLOUDFLARE_API_TOKEN`  | The token created above   |
| `CLOUDFLARE_ACCOUNT_ID` | The Cloudflare account ID |

## Deploy from a laptop

Log in once with `bun run wrangler login`, then run `mise -E production run deploy`. The task asks before it uploads. Without `-E production`, it fails instead of deploying.

## Verify

1. Push to `main` and check that the `deploy` job succeeds.
2. Check the homepage, static assets, and direct navigation to a blog post on the production domain. Routes use trailing slashes and produce `route/index.html` files.

## Troubleshooting

- **Cloudflare still builds on push**, or its `Cloudflare Pages` check fails on new commits: automatic deployments are still on. Repeat the Cloudflare steps above.
- **Authentication error**: the `production` environment is missing a secret, or the token lacks **Cloudflare Pages: Edit** on this account.
- **Project not found**: the project name in the `deploy` task in `mise.toml` must match the Pages project.
- **`task requires confirmation`** in CI: the deploy step must set `MISE_YES: '1'`.
- For local inspection without deploying, run `mise run build` followed by `mise run preview`.
