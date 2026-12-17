<p align="center">
  <a href="https://qrdx.dev"><img src="https://raw.githubusercontent.com/qrdxinc/.github/main/profile/assets/qrdx-mark.svg" width="64" height="64" alt="QRdx"></a>
</p>

<h1 align="center">QRdx</h1>

<p align="center">Open-source QR codes, for people who print them and developers who build with them.</p>

<p align="center">
  <a href="https://qrdx.dev/playground"><strong>Make a code</strong></a> ·
  <a href="https://qrdx.dev/docs">Docs</a> ·
  <a href="https://github.com/qrdxinc/qrdx">Source</a> ·
  <a href="https://discord.gg/856fWMrYBm">Discord</a>
</p>

### Make a code

The [playground](https://qrdx.dev/playground) designs QR codes and downloads them as PNG, SVG, PDF or EPS. It's free, with no account, watermark or limit, and it checks the scan score before you print. Sign in for dynamic codes you can point somewhere else after printing, with hosted pages and scan analytics.

### Build with it

| Tool | What it does |
| --- | --- |
| [Image API](https://qrdx.dev/docs/developers/image-api) | A URL is the image, with no key: `https://api.qrdx.dev/v1/qr?data=…` |
| [MCP server](https://qrdx.dev/docs/developers/mcp) | `https://mcp.qrdx.dev/mcp` lets an AI assistant design a code and check that it scans |
| [REST API](https://qrdx.dev/docs/developers/rest-api) | Dynamic codes, scan analytics and webhooks under `https://api.qrdx.dev/v1` |
| JavaScript | [`qrdx`](https://www.npmjs.com/package/qrdx) for React, [`@qrdx/cli`](https://www.npmjs.com/package/@qrdx/cli), [`@qrdx/react-native`](https://www.npmjs.com/package/@qrdx/react-native) and the [`@qrdx/api`](https://www.npmjs.com/package/@qrdx/api) client |
| [Other languages](https://qrdx.dev/docs/developers/sdks) | Python, Dart and Flutter, Go, PHP, Ruby, Java and Kotlin, and .NET |

The browser extension is in the [Chrome Web Store](https://chromewebstore.google.com/detail/bpepiomjdoicpmbihlohodghdglkhicc) and [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/qrdx-qr-code-for-this-page/). There's also a [Raycast extension](https://www.raycast.com/ritesh_bucha/qrdx-raycast) and a [Google Workspace add-on](https://workspace.google.com/marketplace/app/qrdx_%E2%80%93_qr_code_generator/645635853844) for Docs, Sheets and Slides.

### Repositories

- **[qrdx](https://github.com/qrdxinc/qrdx)**: the web app, the QR engine, the CLI, the SDKs and the plugins, in one monorepo. You can run the app on your own server. The app is AGPL-3.0, the library, the CLI, the SDKs and the plugins are MIT, and the business features in its `ee/` folders are under the QRdx Commercial License.
- **[qrdx-php](https://github.com/qrdxinc/qrdx-php)**: a read-only mirror of the PHP SDK, for Packagist.

Issues and pull requests go to [qrdxinc/qrdx](https://github.com/qrdxinc/qrdx); [CONTRIBUTING.md](https://github.com/qrdxinc/qrdx/blob/main/CONTRIBUTING.md) covers setup. Report security issues privately to [support@qrdx.dev](mailto:support@qrdx.dev), with `[security]` at the start of the subject.
