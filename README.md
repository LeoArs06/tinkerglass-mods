# tinkerglass-mods

Mod review for [tinkerglass](https://github.com/tinkerglass-org/tinkerglass). Mods run on the
goggles, which have no recovery mode, so a maintainer reviews a mod's source before the
marketplace trusts it.

1. **Submit:** open a [Mod review](../../issues/new?template=mod-review.yml) issue with the link to the
   release to review.
2. **Review:** a workflow first checks the release with `tg mod review`: the repository has the
   `tinkerglass-mod` topic, a stable release exists with `tinkerglass-mod[-variant].zip` archives
   of at most 32 MiB that are valid mod releases, and each has a build provenance attestation
   from the mod's own repository at that tag. The result is commented on the issue.
   Edit the issue, or comment `/recheck` (issue author or maintainer), to check again after the release changed.
   Only when a maintainer (maintain or admin permission) comments `/ai-review` on the issue, and the
   checks pass, an AI-assisted review runs on the source at the built commit (the [mod-review skill](.github/skills/mod-review/SKILL.md): malicious
   behaviour, anything that could brick the goggles). It is advisory; maintainers read the code
   and discuss findings in the issue.
3. **Attest:** if the review passes, a maintainer (maintain or admin permission) comments `/attest`.
   The `mod-attest` workflow checks the release again, requires it to be the one the checks comment
   showed, and signs a vouch statement for each archive with `tg mod attest` through Sigstore, as the
   workflow itself (the certificate names this repository's `mod-attest.yml` on `main`, which
   tinkerglass lists in `trusted_maintainers`). `/attest dry-run` does everything but the signing.
   The issue is labelled `review:attested` and closed as completed. Changed code is a new version
   and needs a new review.

## In the marketplace

- **Attested** mods are shown by default.
- **Unattested** mods are not trusted. They are listed only if untrusted mods are enabled in the
  development settings.
