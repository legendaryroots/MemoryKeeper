# Issue 162: birth subjects versus event-role participants

This correction suppresses an age only when **the event is tagged birth and the person is in that event's people field**. A doctor, midwife, or other person linked through an event-role retains their age when their own birth date and the event date are available.

## Files

- `162/issue-162-tiddlers.json` — both complete code tiddlers.
- `162/infobox-macros.tid` and `162/template-timeline.tid` — the same tiddlers individually.
- `162/incremental-from-prior-handoff.diff` — changes from the previous handoff, commit `47cc5f8c60b9e61becbf9b8c99149114dc30e4ff`.
- `162/baseline-to-corrected.diff` — the entire issue 162 fix against public upstream `109a2346095ca529dd3f70d597434a5d0fd5f20a`.

Only these two titles are replaced:

1. `$:/plugins/cls/mk/infobox/macros`
2. `$:/plugins/cls/mk/template/timeline`

No person, event, or test records are in these exports. Issues 121 and 133 are unchanged and are not included.

## Merging into the working 1.0.07 release

**These are full replacement tiddlers, not safe automatic overlays for an edited release.** Use the incremental diff if the earlier handoff has already been merged; use the baseline diff otherwise. Preserve unrelated 1.0.07 changes. The unpublished release was not available for testing.

For each primary-person and event-role age block, allow age rendering when the event is not a birth **or** the current person is not one of its primary people:

Infobox (capture `eventTitle` outside the person lists):

```text
<$list filter="[<eventTitle>!tag[birth]] [<eventTitle>!contains:people<currentTiddler>]" variable=none>
  ...existing age display...
</$list>
```

Timeline's `showage(eventdate,eventTitle)` macro:

```text
<$list filter="[<__eventTitle__>!tag[birth]] [<__eventTitle__>!contains:people<currentTiddler>]" variable=none>
  ...existing age display...
</$list>
```

Keep `variable=none`: the current tiddler must remain the person while finding their birth date. Wrap only the age display, not the person links, role labels, or line breaks. Keep the existing date checks and timeline `hideage` control.

The public timeline role branch also contains two older typos, corrected here. If they are still present in the working release, change:

- `contains:people{!!}get[date]` → `contains:people{!!title}get[date]`
- `death="$eventdate$title"` → `death="$eventdate$"`

Do not apply either replacement broadly outside this role-age branch.

For an unmodified public-base test copy, download JSON **or** both .tid files, import, save, and reload. Back up first and review the two titles. For the edited working release, merge the decoded diff instead of replacing whole tiddlers.

## What was verified

Synthetic records used two birth subjects, a doctor born 30 years earlier, a midwife born 20 years 2 months 5 days earlier, unknown/undated birth dates, multiple roles, and a role referencing multiple events.

| View | Previous public handoff | Corrected |
|---|---|---|
| Birth infobox: newborns | No age | No age |
| Birth infobox: doctor / midwife | Ages present | Ages present |
| Birth card in person Events timeline: newborns | No age | No age |
| Birth card in person Events timeline: doctor / midwife | Ages missing | 30y 0m 0d / 20y 2m 5d |
| Non-birth timeline: doctor / midwife | Ages missing | Ages present |
| Missing birth/event date | No invented age | No invented age |

The exact previous public infobox already shows the role ages. Thus the reported merged-release infobox failure was **not** reproduced from the public files. The role-age timeline failure was reproduced; its two typos are also present in the public baseline. The explicit per-person condition makes the intended suppression boundary clear for manual integration.

Native JSON and .tid deserialization both passed. Imports from each format, upgrading the prior handoff, and combining with the unchanged 121/133 tiddlers all passed native save/reload and browser checks: 44 synthetic view cases, zero failures. The original public checks for 162, 121, and 133 also passed (baseline and corrected combined package).

Testing used offline Chromium and the public baseline's bundled TiddlyWiki runtime. It does not certify unpublished 1.0.07, other browsers, or arbitrary custom templates. Existing role-label duplication and “birth of child” timeline labeling were left unchanged.
