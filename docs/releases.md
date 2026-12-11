# Versioned releases

The canonical version is `plugin.json`'s `version`. Every host manifest that
declares a DSpec version must match it, including experimental adapters such as
Cursor when present. Marketplace catalogs without a version field do not need
one. Version synchronization does not add a host to release support; other host
adapters still need explicit packaging and verification.

While DSpec is pre-1.0, use patch bumps for compatible fixes and minor bumps for
features or incompatible workflow changes. Explain breaking changes in release
notes. Version 1.0 requires a stable contract for skill names, parameters, output
paths, and report formats. Do not change published artifacts under the same tag.

## Prepare a candidate

1. Update `plugin.json` and every host manifest (`.claude-plugin/plugin.json`,
   `.codex-plugin/plugin.json`, `.cursor-plugin/plugin.json`, and
   `.plugin/plugin.json`) to the same version in a reviewed PR.
   `scripts/prepare_release.py` rejects a tag when any of them differs.
2. Run `pytest tests/unit`. Include any migration notes in the PR.
3. A version change in `plugin.json` on `main` starts **Prepare draft release**.
   It tests and packages that commit before creating an annotated
   `vMAJOR.MINOR.PATCH` tag. An existing tag must point to the same commit.
4. To prepare a draft manually, create and push an annotated tag on a reviewed
   `main` commit, then dispatch **Prepare draft release** from `main` with that
   tag. Never move an existing release tag.
5. Review the draft's two runtime ZIPs, `SHA256SUMS`, the provenance bundle
   (`dspec-vMAJOR.MINOR.PATCH.intoto.jsonl`), and source commit.
   Verify both ZIP attestations as described below. Replace
   placeholder notes with changes, compatibility/migration details, and exact
   artifact host-verification evidence. Unverified hosts remain unverified.
6. Publish the draft manually only after review. Directory publication is separate.

The workflow creates drafts and leaves publication to a maintainer. It does not
overwrite releases or run paid live tests. A duplicate release attempt fails
instead of replacing an existing release. Fix a failed build before creating a
new candidate version.
For local preparation, use a fresh output directory:

```sh
python scripts/prepare_release.py --tag v0.1.0 --commit "$(git rev-parse HEAD)" --output /tmp/dspec-0.1.0-candidate
```

The local command checks manifest versions and builds artifacts. It does not
verify the caller-supplied source SHA, Git tag ancestry, or tests. Those checks
belong to the workflow. Publish only workflow-built candidates after
exact-artifact checks. Local builds remain diagnostic candidates.
Exact installed-bundle verification remains tracked in
[#60](https://github.com/FikriNasarudin/dspec/issues/60).

## Launch v0.2.0 on OpenAI

The v0.2.0 candidate includes engineering `dspec-lite` (merged in #438) and adds
document-first `dspec-in-chat` to the existing DSpec OpenAI plugin.
Keep the `DSpec` package name and the
[existing public listing](https://chatgpt.com/plugins/plugins_6aeb90f47ec88191a3c107e01d3eb357).
The private preview is a test fixture, not the listing to publish.
Merging the PRs or publishing a GitHub release does not update OpenAI.

### Changes for the release notes

- Use one OpenAI package for ChatGPT web and desktop, with nine skills.
- Add `dspec-lite` for small repository-backed engineering tasks and explicit
  checklist, execution, and review phases. Goldfish review still requires
  verified fresh-context subagents.
- Add document brainstorming, drafting, and same-context review through
  `dspec-in-chat`, without requiring a shell or repository.
- Check the current chat's tools before full DSpec workflows start. Independent
  review still requires verified fresh-context subagents and artifact access;
  repository workflows also require repository access and command execution.
- Keep the Claude archive and repository-based coding-harness installs at
  eight skills, including `dspec-lite`. Existing skill names remain unchanged.

### Release and publication checklist

- [ ] Before merging #464, build a local v0.2.0 candidate using
  `scripts/prepare_release.py` and the reviewed commit. Complete the web and
  desktop host checks required by the design and attach the results to the
  PR. Local preparation does not require creating a Git tag.
- [ ] Merge the design (#435), then the implementation (#464), through native
  [stack #472](https://github.com/FikriNasarudin/dspec/stack/472),
  after the required reviews and implementation checks.
- [ ] Confirm all five versioned manifests are `0.2.0`. A maintainer creates
  the annotated `v0.2.0` tag on the merged main commit and runs **Prepare draft
  release** from `main` with that tag, as described above.
- [ ] Download `dspec-openai-0.2.0.zip`, `SHA256SUMS`, and the provenance bundle
  from the resulting GitHub draft release. Verify checksums and attestations.
  Use this workflow-built archive for final host verification and OpenAI upload.
- [ ] Install that exact archive in clean ChatGPT web and desktop chats.
  Record its checksum, host version or date, installation, skill discovery,
  document brainstorm/draft/review, and missing-capability behavior. Verify
  full `dspec-brainstorm`, `dspec-draft`, and `dspec-review` on a capable desktop
  host, including native reviewer-isolation evidence. Verify `dspec-lite`'s
  engineering workflow on a capable host too. Earlier private-preview
  smoke tests do not complete this check.
- [ ] Replace the GitHub draft's placeholder notes with the changes above,
  compatibility details, and exact-archive test results. Publish the GitHub
  release after maintainer review.
- [ ] In the [OpenAI plugin submission portal](https://platform.openai.com/plugins),
  the authorized publisher opens the existing DSpec submission in its owning
  organization and creates a new draft version. Upload
  `dspec-openai-0.2.0.zip`; do not create another plugin or use the private
  preview's identity.
- [ ] Verify the saved draft's `DSpec` identity, version, nine skills (including
  both `dspec-lite` and `dspec-in-chat`), listing,
  icons, four listing URLs, verified publisher, and saved country settings.
  Resolve validation errors and complete the portal's required attestations.
  This is a skills-only plugin; it adds no MCP connection or credentials.
- [ ] Submit the saved draft for review. Record its version, submission
  reference, and actual review state. Upload success alone is not submission
  or publication.
- [ ] After approval, the authorized publisher publishes that approved
  version. Check the existing public listing and install from it in fresh web
  and desktop chats to verify the released skill inventory and behavior.
  Record publication evidence before calling v0.2.0 launched.

The source version and local archives are release candidates until these
steps are complete. Portal access, saved submission metadata, host tests,
review approval, and publication must be verified at their owning surfaces.
See OpenAI's [submission workflow](https://developers.openai.com/plugins/deploy/submission).

## Verify downloads

Download both ZIPs, `SHA256SUMS`, and the provenance bundle into one directory.
With GitHub CLI installed, run these commands from that directory:

```sh
sha256sum -c SHA256SUMS
for archive in dspec-claude-*.zip dspec-openai-*.zip; do
  gh attestation verify "$archive" --repo FikriNasarudin/dspec \
    --signer-workflow FikriNasarudin/dspec/.github/workflows/release.yml \
    --source-ref refs/heads/main || exit 1
done
```

The workflow signs both ZIP digests and stores provenance in GitHub before
creating a draft. The same attestation is attached to the release as
`dspec-<tag>.intoto.jsonl`. It is not listed in `SHA256SUMS`. To verify a ZIP
against that downloaded bundle, pass it with `--bundle`:

```sh
gh attestation verify dspec-claude-0.1.2.zip --repo FikriNasarudin/dspec \
  --bundle dspec-v0.1.2.intoto.jsonl
```

Add the same `--signer-workflow` and `--source-ref` flags as above.

Signing failure blocks draft creation. Local preparation does not create
attestations. The build job uses `id-token: write` to request a signing
certificate and `attestations: write` to store the result. It cannot write releases.

The provenance identifies the workflow run from `main`. The tagged source checked
out during that run can be a different commit. Check the release notes for that
source SHA and inspect the workflow run before publication. Attestations do not
establish host support or prove that the code is safe.
