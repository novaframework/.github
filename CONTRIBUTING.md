# Contributing

Thanks for helping. These make a pull request quick to merge:

- Open an issue first for anything bigger than a bug fix, so we agree on the approach before you write it.
- Add or update tests with every change.
- Keep CI green. In Erlang projects that is `rebar3 fmt --check`, `xref`, `dialyzer`, `eunit`, `ct` and ELP eqWAlizer with no errors.
- Build on the latest OTP release.
- Title the pull request as a [conventional commit](https://www.conventionalcommits.org) (`fix:`, `feat:`, `docs:`). The title becomes the changelog entry and decides the version bump.

Report security issues privately, as the [security policy](https://github.com/novaframework/.github/blob/main/SECURITY.md) describes.
