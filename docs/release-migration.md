# Historical release mapping

The 26 published releases were renamed on 2026-12-22
as approved in [issue #156](https://github.com/valomedia/connect-four/issues/156#issuecomment-7926269703).
Each replacement tag points to the original release's commit.
Release titles use the same `v<version>` format as semantic-release.
`v1.0.0` is the latest stable baseline.

## Version calculation

Releases are ordered by publication date,
with each commit range analyzed from the previous release's commit to the current one.
All release commits form an ancestry chain.
The calculation uses the shared workflow's `conventionalcommits` preset and default release rules,
not the separate configuration used to release `valomedia/github-workflows` itself.
The analyzer and preset versions match the shared workflow's v3.0.1 lockfile:
`@semantic-release/commit-analyzer` 14.0.0
and `conventional-changelog-conventionalcommits` 10.4.1.

- The oldest release is `v0.1.0`.
- Patch changes increment the patch version.
- Minor changes increment the minor version.
- Breaking changes and ranges producing no release increment the minor version,
  keeping historical versions below `1.0.0`.
- The most recent release is explicitly `v1.0.0`.

The breaking/no-release exception applies only to this historical migration.
Future releases use the shared workflow's normal rules.

| Previous tag | Replacement tag | Commit | Version decision |
| --- | --- | --- | --- |
| v0.0.1 | v0.1.0 | `62264e9486b2979e7671d74327312b1878aec8a9` | Oldest release |
| v0.1.0 | v0.2.0 | `01472dc90de9e89f198d6b31bd57358e535158a6` | No release |
| v0.1.1 | v0.3.0 | `35fd3ca7f39806c858d03f709238cf14561ce011` | No release |
| v0.1.2 | v0.4.0 | `06bf14b2002ac47c6cb6cbf89bcc77c6216df9d8` | No release |
| v2026.07.08.0 | v0.4.1 | `8b1588e0505d48d142dd923cafaecf831dcfe58a` | Patch |
| v2026.07.17.0 | v0.5.0 | `957607241bc05a71e0083cb7f35d30865c08392f` | No release |
| v2026.07.24.0 | v0.6.0 | `1e496549d842024db58bdb8863040b40585045d0` | No release |
| v2026.07.31.0 | v0.7.0 | `34de02ee500770fb4a7b0d6b6528bd72d2ab461f` | No release |
| v2026.08.07.0 | v0.8.0 | `9c9026372346ced966334664dc9628b6986e4d72` | No release |
| v2026.08.14.0 | v0.9.0 | `f6defd7b647dc97570e29ded990ef7c3dbbc4aa7` | No release |
| v2026.08.21.0 | v0.10.0 | `0c2414d7d610e8ca48355bcb0b9df7172caf5ee2` | No release |
| v2026.08.28.0 | v0.11.0 | `5e03927e09f17f91881a5c79608c0e39a6651468` | No release |
| v2026.09.04.0 | v0.12.0 | `596735d74221ad59db5e382ae0d908ff9841f072` | No release |
| v2026.09.11.0 | v0.13.0 | `070cac1f0db66a4e1d934a16911ce350d082a124` | No release |
| v2026.09.18.0 | v0.14.0 | `47e1006c3edc7d4faf5ecc7aa588946395e354ec` | No release |
| v2026.09.25.0 | v0.15.0 | `4bcdef8dba875c67c0ee52973938045a7c41346c` | No release |
| v2026.10.02.0 | v0.16.0 | `40ef24dd6eddd87b80dad491d23fc3597ddf4e85` | No release |
| v2026.10.09.0 | v0.17.0 | `70c5770be09d375d2b000b232e2a9b71dde588f6` | No release |
| v2026.10.16.0 | v0.18.0 | `58ac95ea4db20c0b67147416eb9c0ec5819c87cf` | No release |
| v2026.10.23.0 | v0.19.0 | `e71e0ce7dc301d00a2854fdb2bff0773439e372c` | No release |
| v2026.10.30.0 | v0.20.0 | `e9e596d270469651b3ede16ac0c23cd268f6503a` | No release |
| v2026.11.06.0 | v0.21.0 | `974041bfb691d3300b3d1392d1832ef00464ee1b` | No release |
| v2026.11.13.0 | v0.22.0 | `439f68742071e01d373e25964393de2a4d517277` | No release |
| v2026.11.20.0 | v0.23.0 | `e710ae6f79efefb1ba708acb0817710d4541938f` | Minor |
| v2026.11.27.0 | v0.24.0 | `1f2766f2ac38e3c6bafa0cb55a4863875a9b20ae` | No release |
| v2026.12.04.0 | v1.0.0 | `66b1199f490b4d526fd5be5e55833330cf66893a` | Current release |

## Preserved release data

Existing GitHub release records and asset IDs are retained,
including publication timestamps and prerelease flags.
Release notes retain their content with comparison and commit links updated to the new tags.
The eight existing build assets have filenames matching their new versions;
their contents are unchanged.
The `v1.0.0` baseline has no uploaded build assets,
so CD keeps uploads disabled while retaining GitHub's automatic source archives.

Superseded tags are removed.
**`v0.1.0` now identifies different code:**
its former commit is available as `v0.2.0`.
For an existing clone,
refresh that tag explicitly before fetching the remaining tags:

```sh
git fetch origin +refs/tags/v0.1.0:refs/tags/v0.1.0
git fetch origin --tags
```

Remove any obsolete local tags listed in the table before pushing tags;
do not republish the superseded names.
