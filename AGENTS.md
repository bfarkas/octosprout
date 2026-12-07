## Versioning and releases

- Use Semantic Versioning and Git tags named `vMAJOR.MINOR.PATCH`.
  Check the latest published release and tags before proposing a version.
- Use PATCH for compatible fixes, MINOR for compatible features, and
  MAJOR for breaking changes after 1.0. For 0.x, use a minor bump for
  breaking changes and call them out in the release notes.
- For user-facing changes, include the proposed bump and a one-line
  release note in the PR or handoff. Batch version bumps at release time.
- On a release task, update the documented version files together,
  run the release checks, and draft a GitHub Release for the exact
  tested commit on the default branch.
- Summarize what changed, include any upgrade or migration steps,
  and link to installable artifacts where available. Publish when
  explicitly requested. Leave published tags in place.
