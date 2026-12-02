# Beacon plugin template

This wiki tells you how to write a plugin for [Beacon](https://github.com/maris-development/beacon) with the template repository.

A plugin adds these items to Beacon:

| Item | Example in the template | Page |
| --- | --- | --- |
| Native scalar functions, in Rust | `example_add_one`, `example_hypot`, `example_in_box`, `example_round` | [Scalar functions](Scalar-Functions) |
| Planner hooks for native functions | `example_add_one`, `example_in_box` | [Planner hooks](Planner-Hooks) |
| SQL functions | `example_add_two` | [Scalar functions](Scalar-Functions#sql-functions) |
| File formats, in Rust | `example_tsv` | [File formats](File-Formats) |
| Table types, in Rust | `example_memory` | [Table types](Table-Types) |

## Pages

1. [Getting started](Getting-Started): make a repository from the template, rename the plugin and choose the Beacon version.
2. [Scalar functions](Scalar-Functions): write native and SQL functions.
3. [Planner hooks](Planner-Hooks): let Beacon prune files for a filter on a plugin function.
4. [File formats](File-Formats): let Beacon read and write a new type of file.
5. [Table types](Table-Types): let a table read from and write to another system.
6. [Testing](Testing): test the plugin without a Beacon server, then in Beacon.
7. [Packaging and releasing](Packaging-and-Releasing): pack the plugin and publish a GitHub release.
8. [Installing](Installing): install, update and remove a plugin in Beacon.
9. [Troubleshooting](Troubleshooting): find the cause of an error message.

## The short path

1. Click **Use this template** on GitHub. Clone the new repository.
2. Rename the plugin. See [Getting started](Getting-Started#rename-the-plugin).
3. Write your code in `native/src/` and `sql/functions.sql`.
4. Run `cargo test --manifest-path native/Cargo.toml`.
5. Push a tag `v<version>`. The release workflow builds the archives.
6. In Beacon, run `INSTALL <name> FROM 'github:<owner>/<repo>@v<version>'`.

## Versions

This wiki is for Beacon `v2.1.0-rc4`: SDK ABI 7 and DataFusion 55.
This tag is a release candidate. Beacon marks plugins as beta.
The plugin format, the SQL statements and the SDK can change in a new Beacon release.

The Beacon repository has the reference documents:

- [SDK README](https://github.com/maris-development/beacon/blob/v2.1.0-rc4/beacon-db/beacon-plugin/beacon-plugin-sdk/README.md)
- [Registry README](https://github.com/maris-development/beacon/blob/v2.1.0-rc4/beacon-db/beacon-plugin/beacon-plugin-registry/README.md)
