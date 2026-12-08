# Cospend links

Cospend project links look like `https://SERVER/index.php/apps/cospend/p/PROJECT`. ErdibanApp includes such a link when you share a settlement.

## Opening links in the app

- **Share to ErdibanApp** — in the browser (or any app), share the link, or a text containing it, and choose ErdibanApp. This works on every Android version.
- **Open with** — some apps offer an "Open with" choice for links.

If the project is already in ErdibanApp, it opens; otherwise the link opens in the browser.

## Opening links directly (Android 12+)

Since Android 12, web links open directly in an app only for domains approved for that app. The F-Droid build accepts links from any server, but Android cannot approve "any server", so links open in the browser and *Share to ErdibanApp* is the way to go.

If you build the app yourself, you can add your own server: put `cospendHost=your.server` in `local.properties` before building, then enable the domain in *Android settings → Apps → ErdibanApp → Open by default*. The server name stays in your local build only. See [[Building from source]].
