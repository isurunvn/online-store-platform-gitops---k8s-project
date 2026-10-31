# Simple GitOps delivery

1. Publish an application manually with its `build-image.yml`. It scans an ARM64
   archive before pushing and prints the immutable deployment reference.
2. In a GitOps branch, replace only that application's `image:` in
   `apps/<application>/base/deployment.yaml`. Open a PR and include the publishing
   run link and scan result. Do not use `BUILD_REQUIRED`, tags or invented digests.
3. `validate-gitops.yml` renders the production root, discovers active Applications
   pointing to this repository, and renders each local source. It rejects known
   placeholders and checks the backend/frontend/notification images against their
   approved OCIR repository plus a 64-character SHA256 digest. Other dependencies
   retain their existing version-tag policy. Inactive directories are not scanned.
4. Trivy reports configuration findings on the rendered local resources. This is
   an explicit advisory baseline; existing findings are not hidden. Scanner errors
   fail. Rendering is not Kubernetes API schema validation, registry existence
   verification, or proof of application behavior. External NGF Helm and Gateway
   API CRD sources are not rendered by this local-source check; review their pinned
   upstream versions separately when upgrading them.
5. Review and merge the PR. Argo CD automatically reconciles approved Git state.
   Verify rollout and application behavior afterward through your existing access.

The legacy direct-main promotion workflow and Python helper are removed. There are
no GitHub Apps, promotion scripts, signing framework or cluster credentials in CI.
Manual review must verify the build run, digest and ARM64 platform. CI does not
cryptographically verify that evidence in this deliberately small implementation.

To roll back, open a reviewed PR selecting a previous known-good image digest.
Do not rebuild merely to roll back. Database/schema compatibility still needs review.

The previous interrupted task pushed `devsecops/secure-delivery` and opened PR #1.
That PR is superseded by this LOCAL simplification branch and must not be merged
as-is. No remote PR or GitHub setting was changed during simplification. Previously
applied main protections still require GitOps validation and one human approval.
The optional evidence check mentioned in the old implementation is no longer needed.

Protected backup/recovery instructions remain in docs/TRIAL-RECOVERY.md; they are
manual instructions, not CI automation. No manifests or deployed digests changed.
