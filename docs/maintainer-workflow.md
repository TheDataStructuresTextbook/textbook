# Maintainer workflow

## Issue triage

1. Review each report, search for duplicates, and verify the affected version(s).
2. Apply edition, type, and priority labels as appropriate. Form dropdowns expose the edition to the maintainer but do not automatically apply edition labels.
3. Set one workflow status label at a time. Use the status labels `status: needs review`, `status: confirmed`, `status: fixed - awaiting release`, and `status: published`.
4. A confirmed erratum belongs in ERRATA.md with its affected versions and verified correction. If it is not yet publicly fixed, mark it as awaiting publication.
5. Assign the issue to an upcoming release milestone if the target is known. Milestones represent planned releases, not proof of actual publication.

## Correction and release

1. Make the change in private authoring source and increment only the affected chapter versions.
2. Verify content, accessibility, and affected cross-language companions. Rebuild affected volumes and give them the correct volume version.
3. Build a complete release asset snapshot: include all public files expected at latest-release download links, including unchanged assets under stable filenames.
4. Record the exact chapter and volume versions, asset filenames and actual publication date in the release manifest. Prepare the release as a draft, attach files, inspect public/private boundaries, and publish only when ready.
5. Refer to the resolved issue number in release notes and CHANGELOG.md. Use ERRATA.md to record the confirmed correction and actual first public release.
6. Post a [resolution record](issue-resolution-template.md) as a comment, remove obsolete workflow labels, add the published status, and close the issue as completed. Reference the actual release URL. If the issue was not an error, use the appropriate closure reason instead.
7. Close the milestone when the associated work is done; move deferred issues to a later milestone.

Avoid auto-closing an issue when a source edit is merged: readers may still have no access to the corrected publication. Close it only when the correction has actually shipped.

## Version policy

- Chapter version: v. YYYY.MM.DD.N.
- Volume version: independent version of an assembled volume.
- GitHub release tag: vYYYY.MM.DD.N, representing a complete public snapshot.
- Advertise a stable latest release link and version-specific archived links.
- Never replace a previously published PDF with different bytes under the same immutable release tag; issue a new release.

## Before first publication

- Verify the organization's real name and URL.
- Approve the code-package licensing policy before making code public.
- Inspect the staged Git files and all release assets for private authoring materials or solutions.
- Populate the release manifest from verified data, not sample values.
