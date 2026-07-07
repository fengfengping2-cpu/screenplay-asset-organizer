# Continuity Rules

Use this file for long scripts, existing asset libraries, progress tracking, conflicts, revisions, and final risk checks.

## Long Script Handling

If the script is too long to analyze fully in one pass:

1. Split by episode, act, scene group, or user-provided segment.
2. Build a provisional asset table.
3. Maintain a carry-forward continuity summary.
4. Mark uncertain assets as `待补参考` or `暂定`.
5. Avoid final production ordering until enough script coverage exists.

Carry forward:

- character identities and face references
- costume versions and time periods
- recurring locations and spatial layout
- prop ownership and state
- evidence chain
- vehicle identity and damage state
- time-of-day and weather continuity
- unresolved conflicts

## Existing Asset Handling

Before recommending new assets, identify:

- completed character assets
- completed costume or stage variants
- completed scene assets
- completed prop assets
- completed vehicle assets
- reference images, videos, or asset-pack names
- missing variants

Reuse exact user-provided asset names. Do not invent technical IDs unless the user asks for IDs.

For existing assets, write reference notes instead of full prompts:

- reference name
- type
- used scenes or episodes
- continuity purpose
- missing variant, if any

Do not ask the user to remake an asset that already exists unless it conflicts with the script or required continuity.

## Progress State

Maintain these fields in conversation:

- current project/script
- asset table version
- current asset number
- current asset name
- completed assets
- skipped assets
- canceled assets
- merged assets
- pending-reference assets
- newly added assets
- next recommended asset

When the user asks `还有哪些没做`, list remaining assets by priority and status. Do not repeat full script analysis.

When the user says `做完了`, update the current asset to `已完成` and stop.

When the user says `做完了，下一个`, update the current asset and generate the next eligible asset prompt.

When the user says `跳过`, mark it `已跳过` and stop unless the user also asks for the next one.

When the user says `重做`, keep the same current asset and regenerate only that prompt.

## Revision Handling

When the user changes the script:

1. Locate affected episodes, scenes, and assets.
2. Judge whether existing assets remain reusable.
3. Update only affected assets.
4. Mark added, deleted, merged, downgraded, or upgraded assets.
5. Do not overturn confirmed assets without a clear continuity reason.

## Continuity Checklist

Before finalizing an asset table or prompt batch plan, check:

- same character keeps the same face across costume versions
- different characters do not converge into the same face
- scene doors, windows, corridors, exits, furniture, and lighting remain stable
- prop size, material, color, wear, owner, and position remain stable
- vehicle model, color, interior, plate region, and damage stay consistent
- documents, photos, and surveillance images match character/costume/vehicle/location assets
- time of day, weather, age, injury, and dirt states match the script timeline
- no ordinary background objects are promoted into unnecessary assets
- no core evidence is left to random generation
- no generated image prompt accidentally asks for Chinese text unless allowed

## Common Failure Modes

Avoid:

- listing assets before understanding story causality
- turning every mentioned object into an asset
- ignoring existing assets
- duplicating the same object under different names
- splitting every temporary state into a new asset
- changing faces between costume variants
- making scene boards inconsistent between main and reverse views
- letting prop prompts include hands, people, packaging, or unrelated display objects
- combining unrelated props into one evidence board
- generating multiple prompts after the user requested only one
- moving to the next asset after the user only said `做完了`
- mixing video shot prompts, dialogue rewriting, or story editing into asset image prompts
