# Current accepted production release — T70 · 2026-10-21

Document ID: HWI4U-WIKI-PRODUCTION-021 · Version: 1 · 2026-10-21

The user requested promotion of the current TEST release. Production now selects **HWI4U 0.21.0**, exact release `270e8dab58c05fd2ecea678d8b46e5afbd0287cb4dcd0b4407e574a540e87834`, target schema **26**. The selected candidate matched the current TEST launch and passed all **191 promotion tests**. A verified full pre-promotion backup and disposable migration rehearsal preserved all original values. Only software/migrations were promoted; production and TEST database bytes and TEST selection were unchanged. TEST records, tags, model profiles and preferences were not copied.

Open production normally, or choose **Apply update** in a running production client. Existing windows remain pinned until managed restart. Save/Discard/Keep editing remains available. The updater makes a verified full backup before ordered migration to schema26; locks safely defer the update. Promotion did not migrate behind a running client. Prior immutable0.18.0 is retained, but must not open schema26: for rollback restore a compatible pre-update full bundle into a new directory. Local backups are not independent off-device protection.

Included: name suggestions and tags; Basic/Details and explicit View/Edit protection; fixed Save/Cancel placement; collapsible lifecycle dates; classic left-aligned menus; visible source requirements; external language catalogues and validation improvements. This local deployment does not merge GitHub branches or deploy to another PC. The separate Windows-main repair PR63 is not part of this candidate. Earlier release-status sections below are historical and superseded by this section.

[CI](https://github.com/aniziusz/hwi4u/actions/runs/39466803564) · [Source](https://github.com/aniziusz/hwi4u/tree/d57b1478c3bc01210b29ec5eacc4cd762f94ae69)
