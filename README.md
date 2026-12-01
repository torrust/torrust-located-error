# Torrust Located Error

[![Testing](https://github.com/torrust/torrust-located-error/actions/workflows/testing.yaml/badge.svg)](https://github.com/torrust/torrust-located-error/actions/workflows/testing.yaml)

> [!NOTE]
> The [Torrust Tracker](https://github.com/torrust/torrust-tracker) no longer uses this crate. It decided
> that errors do not record source locations (see the
> [ADR](https://github.com/torrust/torrust-tracker/blob/develop/docs/adrs/20261118045443_errors_do_not_record_source_locations.md))
> and dropped the dependency in
> [torrust/torrust-tracker#2918](https://github.com/torrust/torrust-tracker/pull/2918). The future of
> this crate is under discussion in [#1](https://github.com/torrust/torrust-located-error/issues/1).

A library to provide an error decorator with the location and the source of the original error.

## Documentation

[Crate documentation](https://docs.rs/torrust-located-error).

## License

The project is licensed under the terms of the [GNU AFFERO GENERAL PUBLIC LICENSE](./LICENSE).
