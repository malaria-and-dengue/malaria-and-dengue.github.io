# malaria-and-dengue.github.io

One file matters here: `.well-known/assetlinks.json`. It tells Android that the Majenda app and this website belong to the same owner, so the app shows with no address bar. It holds the app's package name and the fingerprint of its signing certificate, both public by nature. `_config.yml` makes GitHub Pages serve the `.well-known` folder.

If the app's signing key ever changes, put the new fingerprint here (`keytool -list -v -keystore widget.keystore`).
