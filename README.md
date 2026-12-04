# Evochora media

Media files of the [Evochora](https://github.com/evochora/evochora) project that are too large for its
repository or are loaded from a fixed address.

- `homepage/` holds the files the homepage at [evochora.org](https://evochora.org) loads from here.
  A file in this directory is public the moment it is pushed, and renaming one breaks the page that loads it.
- `readme/` holds the screenshots the README of Evochora shows. The README is part of every distribution,
  so it loads them from here rather than from its repository. As in `homepage/`, a file is public the
  moment it is pushed, and renaming one breaks the README.
- `originals/` holds the sources those files were made from. Nothing loads them. They are kept so that a
  file can be produced again in another size or quality.

## License

The files in this repository are dedicated to the public domain under [CC0 1.0](LICENSE), as the
published experiments of Evochora are. Evochora itself is open source under the
[MIT License](https://github.com/evochora/evochora/blob/main/LICENSE).
