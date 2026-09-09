# Self-hosting PanPlay

This page covers running your own copy of PanPlay, step by step. If you just want a quick link without your own server, use the [PanPlay CDN](PanPlay-CDN) instead.

## Requirements

- A PHP-capable web server. The current stable release (Everlasting, 0.1.1.0) requires **PHP 7.0 or newer**.
- No database is required.
- Standard, commonly-enabled PHP extensions cover the built-in feature set. A few optional features reach out over the network on their own (for example, remote metadata analysis for direct audio files, or downloading the central Content Protection Mechanism filter list) and need outbound HTTPS access from the server to work — most hosting environments allow this by default.

## 1. Download a release

Every published version lives in its own folder in the repository, already containing everything it needs:

- [Current stable release (Everlasting, 0.1.1.0, Build 1030)](https://github.com/PangomNet/PanPlay/tree/main/Releases/0-1-1-0/1030)
- [All releases and their support status](https://play.pangom.net/version-all/)

Download the folder for the version you want and upload its contents to your server. There's no build step or install script to run.

## 2. Set your instance's identity (required)

This is the step that's easy to miss, and it matters: the files as downloaded still identify themselves as **Pangom's own PanPlay CDN**, since that's the default configuration they ship with. Before you make a self-hosted copy public, open `data/storage.php` and change at least the fields marked with `⚠` in the file, most importantly:

| Variable | What it controls |
|---|---|
| `$pro_eula_vendor` | The name of your site/organization, shown as the operator of this copy. |
| `$pro_eula_vendor_link` | The URL of your site/organization. |
| `$pro_imprint_link` / `$pro_privacy_link` | Where your imprint and privacy policy live (only used if the matching `*_useremotesopurce` flag is `true` — set it to `false` instead to use the built-in local text-file pages, see the comments in `storage.php`). |
| `$copyowner_mail` / `$copyowner_webmaster_mail` | Contact addresses shown in legal/error pages. |

Leaving these untouched means your self-hosted copy keeps presenting itself as part of Pangom's own CDN, which is both misleading to your visitors and factually wrong once it's running on your own server. The [MIT license attribution itself](https://github.com/PangomNet/PanPlay/blob/main/LICENSE) further down in the same file is protected and must stay as-is, only the identity fields above are meant to be changed.

_A guided first-run setup (similar to the initial setup step of tools like WordPress) is planned for a future PanPlay version, so this won't stay a manual file edit forever. For now, on every version up to and including the current PWF-based generation, editing `storage.php` directly is the way to do it._

## 3. Point your links at it

Once it's live on your own domain, build your playback links the same way as on the CDN: a `laut.fm` station via `?lfmstream=`, or a direct audio file/stream via `?webstream=`. See [PanPlay CDN](PanPlay-CDN) for the parameter reference, everything there applies the same way to a self-hosted copy.

## Staying up to date

A self-hosted copy does not update itself. When a new release comes out, download the new release folder and replace your files, carrying over your edited `storage.php` values (and anything else you customized) into the new version.

## Getting help

Questions and bug reports: [GitHub Issues](https://github.com/PangomNet/PanPlay/issues). The current state and support status of every release: [Version Overview](https://play.pangom.net/version-all/).
