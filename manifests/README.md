# Public release manifests

Create one JSON manifest per published release, for example `release-2027.01.12.1.json` (illustrative name).

Record the GitHub release tag, actual publication date, each public artifact's filename, edition, artifact kind (chapter, volume, starter bundle, etc.), internal version, and SHA-256 if available. For each volume, record the chapter versions that were included in that exact build.

Retain the manifest in the corresponding release's assets and in the repository history. Do not invent version numbers: read the internal chapter and volume markings or the authoritative build records. The manifest is a record of what actually shipped, not a list of planned changes.

See [manifest-template.json](manifest-template.json) for a blank template. Create a new copy for each release; it is not itself a publication record.
