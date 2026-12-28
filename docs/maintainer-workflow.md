# Maintainer workflow

## Issue triage

1. Review each report, search for duplicates, and verify the affected revision(s).
2. Apply edition, type, and priority labels as appropriate. The edition dropdown in the issue form does not automatically apply edition labels.
3. Use one workflow status label at a time: `status: needs review`, `status: confirmed`, `status: fixed - awaiting release`, or `status: published`.
4. Add confirmed errata to [ERRATA.md](../ERRATA.md) with the verified affected revisions. Record the correction when known, the first corrected chapter and volume revisions, and the first public release and date; mark corrections awaiting release as such. Do not guess unknown versions.
5. Assign confirmed issues to a target release milestone when known. Milestones indicate plans, not publication.

## Correction and release

1. Correct the private authoring files and increment only the affected artifact revisions.
2. Verify the correction, accessibility, and any affected companion editions. Rebuild affected complete volumes and assign their independent volume revisions.
3. Prepare a complete public release snapshot. Include unchanged artifacts under their stable filenames and preserve their exact bytes and revisions.
4. Generate and verify the release manifest against the [schema and guide](../manifests/README.md). Record exact filenames, revisions, sizes, digests, and volume membership. A draft manifest may have a null publication date; GitHub's publication timestamp establishes the actual date.
5. Create a draft release. Inspect the complete asset list and the files themselves for accuracy and private or instructor-only content. Publish only after approval.
6. Record the actual release, publication date, and significant changes in [CHANGELOG.md](../CHANGELOG.md). Update [ERRATA.md](../ERRATA.md) for confirmed corrections.
7. Post the [resolution comment](issue-resolution-template.md), apply the published status label, and close the issue as completed only after its correction is publicly available. For reports that are not errors, use the appropriate closure reason.
8. Close the milestone when its work is complete; move deferred issues to a later milestone.
9. Synchronize, build, verify, and deploy the website from its separate private repository.

## Version policy

- Chapter revision: `v. YYYY.MM.DD.N`.
- Volume revision: independent revision of an assembled volume.
- GitHub release tag: `vYYYY.MM.DD.N`, representing a complete public snapshot.
- Public download links use exact release tags. Keep earlier releases available for readers using older materials.
- Never change the bytes of an artifact under a previously published immutable release tag. Publish a new release and increment the affected artifact revisions as necessary.

## Before each publication

- Verify content, internal revisions, accessibility, and volume membership.
- Review source-code and other licensing notices; preserve applicable third-party notices.
- Inspect all staged Git files and release assets. Exclude editable textbook masters, private audit reports, instructor solutions, and other restricted materials.
- Validate the release manifest and its digests against the exact staged assets.
- Verify that the release is complete, then publish it and confirm its actual publication date.

## Recording confirmed errata

For each entry, record the issue link, edition, chapter and location, verified
affected revision(s), correction, first corrected chapter and volume revisions
(as applicable), and first public release/date. Retain historical entries so
readers can identify and correct older copies.

## Recording release history

For each entry in CHANGELOG.md, include the tag, actual publication date,
release link, affected editions and chapters, significant changes, related
issue numbers where applicable, and a link to the exact release manifest.
Keep licensing-only or documentation-only clarifications distinct from
changes to downloadable assets.
