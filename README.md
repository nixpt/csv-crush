# csv

Pure-Crush RFC 4180 CSV/TSV parser and writer with quoted fields, escaped quotes, and header-to-map records (zero capabilities).

## Use

Add it to your `capsule.toml`:

```toml
[[dependencies]]
name = "csv"
git  = "https://github.com/nixpt/csv-crush"
tag  = "v0.1.0"
```

then `import csv` in your program. The library needs no capabilities unless its
`capsule.toml` says otherwise.

## Tests

The tests are in `tests/`; run them with `crush run` (see the files there).

Part of the Crush capsule libraries, listed in the [capsules](https://github.com/nixpt/capsules) index.

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache License 2.0](LICENSE-APACHE) at
your option.
