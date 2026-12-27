# kvz's old Homebrew tap

kvz now installs from
[breezyindustries/homebrew-quark](https://github.com/breezyindustries/homebrew-quark):

```sh
brew install breezyindustries/quark/kvz
```

If you installed kvz from this tap, move it to the new one to keep getting updates:

```sh
brew tap breezyindustries/quark
brew trust breezyindustries/quark/kvz
brew reinstall kvz
```

`brew update` prints these commands too, because of
[`tap_migrations.json`](tap_migrations.json), so keep this repository.
