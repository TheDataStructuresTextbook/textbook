# Public release manifests

The Data Structures Textbook — Volume I, Chapters 1–15

The JSON Schema in this folder describes the version 1 public release manifest. It supersedes the initial placeholder manifest template. The authoritative per-release asset is release-manifest.json, attached to the corresponding official GitHub Release. A copy in Git, named release-YYYY.MM.DD.N.json, records the same metadata at the release tag.

Each release is a complete distribution snapshot, with four complete volumes, 60 individual chapter PDFs and any approved public student source ZIPs or Core lecture materials. The manifest contains metadata only; binary distribution files belong in GitHub Releases, not Git history. Instructor-only materials do not belong in either.

- schema_version: 1.
- release_tag: vYYYY.MM.DD.N, independent of the revisions printed in the books.
- publication_date: null when prepared before public release, or the verified actual date in YYYY-MM-DD format. The authoritative actual publishing timestamp is GitHub's published_at; the website displays its America/New_York calendar date.
- summary and changes: author-approved public release notes. Each change has summary, and optionally edition, chapter, issue_numbers (positive public issue IDs).
- artifacts: each public artifact's kind, edition, volume, filename, version, size_bytes and SHA-256 digest; chapter where applicable. Volume and chapter PDF revisions are independently identified as v. YYYY.MM.DD.N. Null is permitted only for source packages and slides without a verified standalone revision.
- volumes: verified membership for all four volume PDFs, including each of their 15 chapter revisions and the corresponding standalone chapter SHA-256. The membership records are author attestations, not a claim that PDF concatenation is byte-identical to the individual files.
- kinds: volume, chapter, starter, slides, slides-bundle. Edition IDs: core, cpp, java, python. Core slides only in this schema.

The preparation and synchronization tools additionally verify artifact uniqueness, coverage, actual calendar dates, cross-record membership, exact upload list, and matching hashes. The JSON Schema alone cannot perform all these cross-file checks. The site and manifest use exact tag-specific downloads rather than mutable latest links. If a chapter's printed revision is retained in a later release, its identical file bytes should be retained. Release notes and public GitHub issue references do not substitute for a verified artifact revision.

Find the releases at https://github.com/TheDataStructuresTextbook/textbook/releases and the website at https://thedatastructurestextbook.com.

For corrections, report a public issue with edition, chapter, location and your file revision. The author records the fixed chapter/volume revision, release tag, and actual public date when the correction is released. Prior published releases remain available for historical reference.
