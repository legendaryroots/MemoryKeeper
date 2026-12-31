# Memory Keeper — individual tiddler handoff

These are the modified code tiddlers for issues [#121](https://github.com/clsturgeon/MemoryKeeper/issues/121), [#133](https://github.com/clsturgeon/MemoryKeeper/issues/133) and [#162](https://github.com/clsturgeon/MemoryKeeper/issues/162), supplied in importable formats so they can be integrated without merging a pull request.

## Files

| Issue | Importable JSON | Individual tiddlers | Readable text diff |
| --- | --- | --- | --- |
| #121 — ages in ancestral/descendant lists; individual current-age setting in pedigree | [2 tiddlers](121/issue-121-tiddlers.json) | [macros](121/macros.tid), [relationship/macros](121/relationship-macros.tid) | [diff](121/changes.diff) |
| #133 — Age column in the Family Group Sheet children list | [1 tiddler](133/issue-133-tiddlers.json) | [relationships](133/relationships.tid) | [diff](133/changes.diff) |
| #162 — omit the newborn's age in birth-event infoboxes and timelines | [2 tiddlers](162/issue-162-tiddlers.json) | [infobox/macros](162/infobox-macros.tid), [template/timeline](162/template-timeline.tid) | [diff](162/changes.diff) |

[All three issues — five tiddlers in one JSON import](all-three-issues-tiddlers.json)

All five titles start with `$:/plugins/cls/mk/`. The files contain only the modified code tiddlers, not a complete wiki or any private family records. Original titles and metadata are preserved. Each issue touches different tiddlers; the combined import contains their union.

## Import and integration

1. Work on a backup/test copy of your wiki.
2. Compare the affected tiddlers with any changes already made in your working release. **These are complete replacement tiddlers, not automatic merge patches.** Use the small per-issue diffs to apply the changes manually if you have concurrent edits.
3. Download either an issue's JSON file or its individual `.tid` files using GitHub's **Raw / Download raw file** control. Drag the downloaded files into TiddlyWiki, review the titles in the import dialog and import them. Alternatively, use the combined five-tiddler JSON. There is no need to import both formats.
4. Save the wiki and reload it before checking the views.

These exports match the submitted fixes based on upstream commit [109a2346095ca529dd3f70d597434a5d0fd5f20a](https://github.com/clsturgeon/MemoryKeeper/commit/109a2346095ca529dd3f70d597434a5d0fd5f20a). **They have not been tested against the unpublished 1.0.07-rc01 working release.**

## Verification

- Verified each local source HTML blob against its published PR head and confirmed that only the intended tiddlers differ from the public baseline.
- Passed TiddlyWiki's native JSON and `.tid` deserialization checks for all five tiddlers, preserving titles, text and metadata.
- Imported each issue separately and all five together into clean copies of the public demo, saved each copy and reloaded it.
- Reran the existing browser regression checks offline in Chromium against the baseline, each individual import and the combined import: **9 runs passed**.

Checks cover birth-event subject/parent ages and non-birth controls; ancestral/descendant lists and opt-in current-age settings; and the children table's existing cells, new ages and year-only dates. The handoff changes packaging, not the previously submitted implementation.

## Original review references

- #121: [PR #267](https://github.com/clsturgeon/MemoryKeeper/pull/267), head `799832dabe719496d1b5335d11f699c60cc5ce07`
- #133: [PR #266](https://github.com/clsturgeon/MemoryKeeper/pull/266), head `cc607239cb1a834a508f9b217fa2280ad17fb8e5`
- #162: [PR #265](https://github.com/clsturgeon/MemoryKeeper/pull/265), head `740b7b18dda15f7aab124153c1ad9d0c89fdf621`

The PRs retain the earlier descriptions/screenshots, but no PR merge is required to use these exports. The existing project's licensing and notices continue to apply.
