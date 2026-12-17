<h1>
  <ruby>
    麦
    <rp>（</rp><rt>むぎ</rt><rp>）</rp>
    典
    <rp>（</rp><rt>てん</rt><rp>）</rp>
  </ruby>
  / Mugiten
</h1>

An offline Japanese dictionary app for Android.

## Screenshots

<p align="center">
  <img src="docs/images/search.png" width="250"/>
  <img src="docs/images/kanji_search.png" width="250"/>
  <img src="docs/images/radical_search.png" width="250"/>
</p>

<p align="center">
  <img src="docs/images/search_result.png" width="250"/>
  <img src="docs/images/kanji_result.png" width="250"/>
  <img src="docs/images/draw_search.png" width="250"/>
</p>

## Features

- Everything is offline
- Japanese <-> English word search, with optional fuzzy kana matching (i.e. `あめ` also finds `アメ`)
- Kanji lookup by handwriting, by radicals, and by school grade
- Kanji details with readings, meanings, JLPT level and animated stroke order
- Search history, and library lists for saving words to review later (double tap a word to add it to your quick-add list)
- Export and import of your history and lists

See [the changelogs](./docs/changelog/) for a more complete list of features.

## Download

APKs for each release are published in the
[package registry](https://git.pvv.ntnu.no/mugiten/-/packages/generic/mugiten).

At some point in the future, I may put the app up on more official app stores.

## Building

The application is designed to be built with nix.

```sh
nix develop

# Build the database separately
nix build git+https://git.pvv.ntnu.no/mugiten/jadb
cp result/jadb.sqlite assets/jadb.sqlite

flutter run # or: flutter build apk
```

See [docs/development](./docs/development/) for notes on the database and archive format.

## Related projects

The app is built on these projects, all part of the [mugiten](https://git.pvv.ntnu.no/mugiten) org:

- [jadb](https://git.pvv.ntnu.no/mugiten/jadb): the dictionary database and search library
- [tamerye](https://git.pvv.ntnu.no/mugiten/tamerye): SQLite extension for Japanese text normalization
- [kanimaji-dart](https://git.pvv.ntnu.no/mugiten/kanimaji-dart): stroke order animations
- [datasources](https://git.pvv.ntnu.no/mugiten/datasources): pinned copies of the upstream dictionary data

## License

The application code is GPL-3.0.

The dictionary data comes from several sources with their own licenses, see [jadb](https://git.pvv.ntnu.no/mugiten/jadb#sources).
