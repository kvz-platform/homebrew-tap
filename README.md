# kvz's old Homebrew tap

kvz now installs from
[breezyindustries/homebrew-quark](https://github.com/breezyindustries/homebrew-quark):

```sh
brew install breezyindustries/quark/kvz
```

If you installed kvz from this tap, `brew update` moves it to the new one, because of
[`tap_migrations.json`](tap_migrations.json). Keep this repository: without it, those installs stop
getting updates.
