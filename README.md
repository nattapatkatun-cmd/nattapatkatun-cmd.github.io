# nattapatkatun-cmd.github.io

Holds one file, `.well-known/assetlinks.json`. Android reads it to confirm that the
[Kindee](https://github.com/nattapatkatun-cmd/Kindee) phone app and website belong together, so the app
opens the site full screen. It has to be at the root of the domain, which is why it is not in the Kindee
repository.

It lists the app's package name and the SHA-256 of its signing key. Both are public by design. If the key
changes, update the file. `.nojekyll` keeps GitHub Pages from leaving out the `.well-known` folder.
