# ExhibitOS spec

Public Open Exhibition contracts: OES artwork and exhibition documents, OEX
portable archives, OED deployment descriptors, and consumer conformance fixtures.

Current status: reproducible synthetic baseline fixtures and integrity checks are
available. OES Artwork, Exhibition and Lifecycle 1.0.0-draft.1 schemas and local validators
are available, along with OEX/OED1.0.0-draft.1 package/deployment validation.
Consumer conformance and draft package distribution are available. Stable release remains pending. Read [agent instructions](AGENTS.md) before editing and
[foundation research](docs/research/foundation.md) for the proposed approach.

This repository must be usable without access to private Capture implementations
or project operations. Only original synthetic assets may be used in its fixtures.

## 검사 도구 사용법

[규격 검사 시작하기](docs/usage/cli.md)에서 검사 대상별 명령, 버전 구분과
선택형 `--help`/`--human` 안내를 읽습니다. 기본 JSON protocol은 유지합니다.

## Synthetic baseline

Read [fixture scope, hashes and reproduction commands](fixtures/synthetic/README.md).
Use Node 24.21.0/npm 11.19.0, run `npm ci --ignore-scripts`, then `npm run check`.
Code and documentation use Apache-2.0; listed original synthetic assets and their
manifest use CC0-1.0. See [licensing scope](LICENSE).

## Artwork draft

Read [OES Artwork rules and validator usage](oes/v1/README.md) and the
[version compatibility ADR](docs/adr/0001-artwork-contract-version.md).

## Exhibition and lifecycle draft

Read [spatial references, publication/freeze and validation scopes](oes/v1/exhibition.md)
and [lifecycle ADR](docs/adr/0002-exhibition-lifecycle.md).

## Portable package and deployment draft

Read [OEX layout, bounds and rights](oex/v1/README.md), [OED secret references](oed/v1/README.md)
and [package/deployment ADR](docs/adr/0003-package-deployment-profile.md).
The optional draft.8 resource profile is described in [recorded footsteps](oex/v1/footstep-resources.md).

## Public draft package

Package `@exhibitos/spec@0.1.0-draft.41` is an ESM Node package; OES wire contracts
include the existing draft.1 and an explicit provisional display draft.2, and OEX
has explicit optional profiles through candidate draft.21 (with draft.20 reserved). Earlier schema identities are unchanged.
Validator package draft.41 gives three existing Studio exhibition extensions
larger [document envelopes](oes/v1/exhibition.md#hash-and-json-profile)
without changing wire formats. Older validators may refuse documents that use
the larger envelopes.
Use Node 24.21.0/npm 11.19.0. No stable release or
npm registry publication exists. Clone this public repository, run
`npm ci --ignore-scripts`, `npm run build`, `npm run check`, then
`npm run artifact:check`. The versioned tarball and SHA-256 are written to `dist/`.
Dependencies come from public npm; offline install needs a populated cache.

A consumer can vendor the tarball and checksum, verify SHA-256, then install it:

```sh
npm install --ignore-scripts --save-dev ./vendor/exhibitos-spec-0.1.0-draft.41.tgz
npm ci --ignore-scripts
npx --no-install exhibitos-conformance
```

Keep the consumer lockfile, tarball digest and source commit together. `private`
in the package prevents registry publishing; local tarball installation works.
Read the [distribution decision](docs/adr/0004-contract-distribution.md) and
[release/change checklist](docs/contract-release.md) in the public source.

```js
import { readFile } from 'node:fs/promises';
import { runConformance, fixtureURL, schemaURL, validateArtwork } from '@exhibitos/spec';
const result = await runConformance(); // {valid, cases: [{id,valid}], errors}
if (!result.valid) throw new Error('Contract conformance failed');
const artwork = JSON.parse(await readFile(fixtureURL('oes/v1/examples/sculpture.json')));
const checked = validateArtwork(artwork); // {valid, errors: [{code,path,message}]}
const schema = JSON.parse(await readFile(schemaURL('artwork')));
```

Root exports: `validateArtwork`, `validateArtworkFiles`, `validateExhibition`,
`validateExhibitionFiles`, `validateLifecycle`, `validateLifecycleFiles`,
`validateOex`, `validateOexManifest`, `validateOed`, `adaptOexManifest`,
`sealDraft`, `revisionHash`, `assetInventory`, version constants, `HASH_PROFILE`,
`runConformance`, `fixtureURL`, `schemaURL`. File APIs take an explicit asset root.
`validateOex` takes Buffer or Uint8Array bytes via a zero-copy bounded parser view. API callers must handle thrown I/O or
invalid API argument errors; normal document validation returns bounded errors.
Types `Artwork`, `Exhibition`, `Lifecycle`, `OexManifest`, `OedDeployment` describe
wire structure, while runtime validators enforce semantic/binary constraints.
Schema aliases `@exhibitos/spec/schemas/artwork.json` (and exhibition, lifecycle,
oex, oed) retain original identities; Node JSON import needs its import attribute.

Installed CLIs return one JSON result and exit 0 for accepted input, 1 for rejection:
`exhibitos-artwork document.json [asset-root [publication-UTC]]`,
`exhibitos-exhibition revision|draft|publication|freeze document.json` with existing
`--assets`, `--at`, `--revision`, `--publication` options, and
`exhibitos-package oex|oed file` or `identity-adapter manifest.json target-version`.
`exhibitos-conformance` accepts no arguments. Validation does not authorize
runtime publication, perform archive extraction or provision infrastructure.

`fixtureURL` accepts only these exact public fixture paths:

- `oes/v1/examples/{sculpture,painting,exhibition,draft,publication,freeze}.json`
- `oex/v1/examples/{manifest,media-manifest}.json`, `oex/v1/examples/{synthetic,synthetic-media}.oex`
- `oed/v1/examples/{local,ssh}.json`
- `fixtures/synthetic/{sculpture.glb,painting.png,audio.wav,manifest.json,reference-scene.json}`

Braces above describe choices, not literal API inputs. Other paths are rejected.
The same 18 conformance cases check original GLB/PNG bytes, Exhibition,
publication/freeze, OEX and OED plus invalid version, scale, rights, dangling room,
leap second, corrupted archive and raw credential fields. This is Node consumer
conformance, not native iOS, image decoding, accessibility or browser evaluation.
Code, schemas and document metadata use Apache-2.0; the five files explicitly
listed in LICENSE use CC0-1.0. Both original license texts ship in the tarball.

OEX draft.2 adds complete typed artwork/media inventories and bounded PCM16 WAV.
Public `readOex` and deterministic `writeOex` return validated in-memory data, never
extract files. See [media profile and caller safety budgets](oex/v1/media.md).
`schemas/oex-media.json` is a separate export; original schema aliases and draft.1
fixtures retain exact bytes. `OEX_VERSION` still means draft.1; use
`OEX_MEDIA_VERSION` for draft.2. Both profiles are accepted without migration.

## Optional Spatial Scripting v1

Package draft.3 adopts the optional `org.exhibitos.runtime/spatial-scripting`
namespace. Existing OES wire versions, reserved disabled `scripts`, original
fixtures and OEX media draft.2 retain their previous semantics and bytes.
Read [the public profile](oes/v1/spatial-scripting.md). The public Node validator
checks a closed program, exact current Exhibition UUID targets and bounded JSON.
A valid declaration does not grant publication rights, sound permission or host
capabilities, and this package executes no actions. Browser hosts require their
own independently verified runtime and explicit sound consent.
`validateSpatialProgram`, `validateSpatialEvent`, `validateSpatialProfile`,
`parseSpatialProgram`, `spatialScopeFor`, `SpatialProgram`, `SpatialEvent`,
`SpatialAction` and `SpatialScope` are public exports. The schema alias is
`schemas/spatial-scripting.json`; fixture locators additionally accept
`oes/v1/examples/spatial-program.json` and `spatial-exhibition.json`.

## Optional provider contracts

[Auth session observation and Capture producer extension contracts](providers/v1/README.md) are additive opt-in `@exhibitos/spec/providers` interfaces. Two public synthetic OES producers use the existing artifact validator. These contracts neither grant resource authorization nor prove an alternate deployed authentication provider or physical Capture compatibility.

## Optional entrance space still

[Space-still version1](oes/extensions/space-still.md) adds one separately inventoried, rights-bound PNG through an opt-in extension. OES/Draft1 schemas and audio meanings are unchanged. An archive containing the extension uses explicit OEX `1.0.0-draft.4`; ordinary profile1/2 fixtures remain unchanged. This source line does not include the separately frozen experimental furnishing profile3. An unsupported consumer rejects the new profile rather than dropping its asset.

The opt-in OEX `1.0.0-draft.6` carries used furnishing models in the existing furnishing-visuals namespace, with typed existing bench, pedestal, light or opening hosts and exact selected UTF-8 CC0 notice resources. It composes with the existing space-still and floor resource inventories. Catalogue eligibility, functional placement, rendering and mobile budgets remain consumer responsibilities; a catalogue record alone does not qualify those behaviors. Older profile schemas, fixtures and default exports retain their original versions and bytes.

The opt-in [file-backed OEX consumer profile](oex/v1/README.md#explicit-file-backed-consumer-profile) retains existing in-memory and offline limits; consumers must independently implement and verify staging, authorization, resource budgets, and compatibility.

## Workspace material descriptor candidate

`schemas/workspace-material.json` and `schemas/workspace-material-bindings.json`
are early structural candidates for personal workspace floor/wall materials.
The validator checks bounded descriptors and typed references only; it does not
check bytes, rights at use time, workspace ownership, Studio persistence, or
rendering. The candidate draft.12 OEX profile includes exact workspace map bytes and
export-rights checks; deployed Platform and Manager runtimes do not yet support it. Existing OEX profiles and their byte identities remain unchanged.

Workspace furnishing visual placements v2 add the explicit stool kind. The v1 descriptor and draft.13 archive profile remain unchanged; v2 uses draft.14. Older consumers reject the unknown extension version rather than reinterpret it. A stool is a visual model only and does not establish seating or collision behavior.

Workspace furnishing visual placements v3 add explicit partition, information stand, barrier and display case kinds and use OEX draft.15. Earlier v1/v2 profiles are unchanged. These are visual placements only; collision, room division, content attachment, interactive doors and seating are not implied.

## Measured straight miter frame candidate

Package `0.1.0-draft.31` adds source-bound straight miter frame extension v9 and
OEX `1.0.0-draft.21`. Package draft.30, extension v8 and OEX draft.20 are reserved
for the separate ceiling rail history and are not imported here. See the
[frame v9 contract](oex/v1/README.md#source-bound-straight-miter-frame-v9).
The new family requires producer geometry qualification and consumer rendering
checks; this public package alone does not establish live-owner or browser use.

## Passive ceiling rails, current v11

Workspace kind `ceiling-rail` uses the common descriptor with a source-bound measured fit receipt (`passive-ceiling-rail-v1`, actual transformed `min`/`max`). Version11 preserves version10 frame/image-contact fields and adds a bijection of `ceilingAttachments` to rail placements. Each attachment names the existing ceiling plus surface-local anchor, yaw and gap; its matrix must exactly reconstruct the stored unit placement. Actual measured corners must fit the ceiling and room. Bounds are visual geometry, not a mechanical, collision or electrical claim. No source SHA is an import eligibility rule. OEX uses explicit draft23. Existing files and prior examples remain unchanged; see `fixtures/rail-v11` for the named CC0 source example.
