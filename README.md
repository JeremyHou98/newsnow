![](/public/og-image.png)

English | [简体中文](README.zh-CN.md) | [日本語](README.ja-JP.md)

> [!NOTE]
> This is a demo version currently supporting Chinese only. A full-featured version with better customization and English content support will be released later.

**_Elegant reading of real-time and hottest news_**

## Features

- Clean and elegant UI design for optimal reading experience
- Real-time updates on trending news
- GitHub OAuth login with data synchronization
- 30-minute default cache duration (logged-in users can force refresh)
- Adaptive scraping interval (minimum 2 minutes) based on source update frequency to optimize resource usage and prevent IP bans
- support MCP server

```json
{
  "mcpServers": {
    "newsnow": {
      "command": "npx",
      "args": [
        "-y",
        "newsnow-mcp-server"
      ],
      "env": {
        "BASE_URL": "https://newsnow.busiyi.world"
      }
    }
  }
}
```
You can change the `BASE_URL` to your own domain.

## Deployment

### Basic Deployment (no login, no caching)

Recommended: Cloudflare Pages Git integration for auto-deploy on push.

1. Fork this repository to your GitHub account
2. Cloudflare dashboard → Workers & Pages → Create application → Pages → Connect to Git
3. Authorize and select the forked repo, click Begin setup
4. Configure build settings:
   - Project name: `newsnow` (determines domain `newsnow.pages.dev`, cannot be changed later)
   - Production branch: `main`
   - Framework preset: `None`
   - Build command: `pnpm run build`
   - Build output directory: `dist/output/public`
5. Add environment variables (both Production and Preview):
   - `NODE_VERSION` = `20` (**required**, dependencies need node >=20.19, otherwise build fails)
   - `ENABLE_CACHE` = `false` (disables cache, **and avoids needing a D1 binding**)
6. Click Save and Deploy, wait for first build to complete (~2-4 minutes)
7. Future pushes to `main` automatically trigger redeployment

> Basic deployment does **not** require creating a D1 database or GitHub OAuth App. With `ENABLE_CACHE=false`, [`getCacheTable()`](./server/database/cache.ts) returns early after `useDatabase()`, triggering no D1 operations. Login-related APIs automatically return 506 ([`server/middleware/auth.ts`](./server/middleware/auth.ts) disables login when OAuth vars are unset).

### Full Deployment (with GitHub login and caching)

In addition to the basic configuration above, complete the following steps:

#### Cloudflare Page Configuration

- Build command: `pnpm run build`
- Output directory: `dist/output/public`

#### GitHub OAuth Setup

1. [Create a GitHub App](https://github.com/settings/applications/new)
2. No special permissions required
3. Set callback URL to: `https://your-domain.com/api/oauth/github` (replace `your-domain` with your actual domain)
4. Obtain Client ID and Client Secret

### Environment Variables

Refer to `example.env.server`. For local development, rename it to `.env.server` and configure:

```env
# Github Client ID
G_CLIENT_ID=
# Github Client Secret
G_CLIENT_SECRET=
# JWT Secret, usually the same as Client Secret
JWT_SECRET=
# Initialize database, must be set to true on first run, can be turned off afterward
INIT_TABLE=true
# Whether to enable cache
ENABLE_CACHE=true
```

### Database Support

Supported database connectors: https://db0.unjs.io/connectors
**Cloudflare D1 Database** is recommended.

1. Create D1 database in Cloudflare Worker dashboard
2. Configure database_id and database_name in wrangler.toml
3. If wrangler.toml doesn't exist, rename example.wrangler.toml and modify configurations
4. Changes will take effect on next deployment

### Docker Deployment

In project root directory:

```sh
docker compose up
```

You can also set Environment Variables in `docker-compose.yml`.

## Development

> [!Note]
> Requires Node.js >= 20

```sh
corepack enable
pnpm i
pnpm dev
```

### Adding Data Sources

Refer to `shared/sources` and `server/sources` directories. The project provides complete type definitions and a clean architecture.

For detailed instructions on how to add new sources, see [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

- Add **multi-language support** (English, Chinese, more to come).
- Improve **personalization options** (category-based news, saved preferences).
- Expand **data sources** to cover global news in multiple languages.

**_release when ready_**
![](https://testmnbbs.oss-cn-zhangjiakou.aliyuncs.com/pic/20250328172146_rec_.gif?x-oss-process=base_webp)

## Contributing

~~Contributions are welcome! Feel free to submit pull requests or create issues for feature requests and bug reports.~~

The new version is coming soon and we will no longer accept contributions

~~See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines on how to contribute, especially for adding new data sources.~~

## License

[MIT](./LICENSE) © ourongxing

## Sponsorship

If you rely on this service, sponsorship is welcome to help it run for the long term. If you need customization or other help, you can also use the contact method below and include a note.

![](./screenshots/reward.gif)
