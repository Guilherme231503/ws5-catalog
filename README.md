# Windows Station Store catalog

The official catalog of games and apps for **Windows Station 5**. WS5 Release
builds only install titles listed here.

| File | Purpose |
|---|---|
| `catalog.json` | Catalog entries (games and apps), categories, versions |
| `catalog.json.sig` | Ed25519 signature of `catalog.json` made with the store key |
| `schema/catalog.schema.json` | JSON Schema of `catalog.json` |

WS5 downloads `catalog.json` and `catalog.json.sig` from
`https://raw.githubusercontent.com/Guilherme231503/ws5-catalog/main/` and
rejects the catalog if the signature does not verify with the store public key
built into WS5. Every package is verified again after download (SHA-256 from
the catalog entry, plus the package's own store signature).

**The catalog is currently empty.** No games or apps have been published yet.

## Publishing a title

Packages are built with `ws5c` from the Windows Station 5 repository. Host the
package files as assets of a GitHub Release of this repository (or any HTTPS
location), then add them to the catalog and sign it:

```powershell
# 1. build and sign the package (writes my.game.ws5key: keep it private)
ws5c build path\to\my-game -o my.game.ws5

# 2. upload my.game.ws5 to a release, then add it to the catalog
ws5c catalog add --catalog catalog.json --package my.game.ws5 --url https://github.com/Guilherme231503/ws5-catalog/releases/download/my.game-1.0.0/my.game.ws5 --license-mode required --license-url https://publisher.example/buy

# 3. sign and commit
ws5c catalog sign catalog.json
git add catalog.json catalog.json.sig
git commit -m "Add my.game 1.0.0"
```

`--license-mode`:

- `free`: the package is built with `"license": "none"` (signed, not encrypted).
- `required`: buyers need a `.license` issued to their WS5 ID
  (`ws5c license --key my.game.ws5key --account <WS5 ID>`).

## Pre-download

1. Build the pre-download package: `ws5c build my-game --predownload` (the
   manifest must set `release_at`). It contains the encrypted data without the
   executable(s).
2. Publish it with `ws5c catalog add ...`. Users can download it before release;
   WS5 shows it as *Pre-downloaded* and refuses to start it.
3. At release, build the release patch with
   `ws5c release-patch --package my.game.ws5 --key my.game.ws5key --game-dir my-game\game`,
   upload `my.game.ws5r`, and add it to the version with
   `--release-patch my.game.ws5r --release-patch-url <url>`. WS5 downloads it,
   verifies the store signature and the build, and the title becomes playable
   after `release_at`.

## Entry format

```json
{
  "id": "com.studio.game",
  "name": "Game",
  "kind": "game",
  "publisher": "Studio",
  "categories": ["action"],
  "description": "...",
  "age_rating": "12+",
  "artwork": { "icon": "https://...", "cover": "https://...", "hero": "https://...", "logo": "https://...", "grid": "https://..." },
  "license": { "mode": "required", "price": "", "url": "https://..." },
  "versions": [
    {
      "version": "1.0.0",
      "released": 1700000000,
      "notes": "",
      "package_url": "https://...",
      "size": 123456,
      "sha256": "...",
      "predownload": false,
      "release_at": 0,
      "release_patch_url": "",
      "release_patch_sha256": ""
    }
  ]
}
```
