# Asset Taxonomy

Use this file when classifying assets, judging independent assets vs state variants, assigning priority, or building the asset table.

## First-Principles Test

Treat an item as an independent asset when at least one strong condition is true:

1. It carries story causality.
2. It appears repeatedly.
3. It needs close-up recognition, handling, transfer, damage, concealment, reveal, or state continuity.
4. It has high identity or continuity risk.
5. It has a unique design that should not be randomly generated.
6. It affects later scene blocking, action, evidence logic, or edit continuity.

If none of these are true, keep it as a prompt detail or mark it P3.

## Asset Categories

### Character Base Asset

Use for stable character identity:

- face structure
- age range
- body type and height impression
- hairstyle and hair color
- skin tone
- distinguishing facial points
- baseline temperament
- difference from other characters

Major recurring characters usually need at least one base character asset.

### Character Costume or Stage Variant

Split variants only when the visual state affects continuity:

- wedding, banquet, work, secret action, hospital, escape, prison, uniform
- major age jump
- long-term injury, disfigurement, burn, blood, or dirt state
- disguise or identity change
- clear visual transformation across story stages

Prefer this naming pattern:

`角色名｜服装或剧情阶段版｜使用集数`

### Scene Asset

Use for stable spatial structure and camera direction.

Record:

- interior or exterior
- space function
- entrances and exits
- door and window position
- major furniture and large props
- main view and reverse view
- performance/blocking areas
- time of day or lighting state
- relationship to adjacent spaces

If only lighting changes, usually keep one base scene asset and describe time of day in shot prompts. Create a separate time-state scene only when lighting, set dressing, or use state changes substantially and recurs.

### Prop Asset

Prioritize:

- key evidence
- frequently handled object
- identity marker
- relationship symbol
- crime tool
- hidden device
- close-up readable object
- item with cross-scene position, damage, or ownership continuity

### Document, Photo, and Screen Evidence Asset

Includes contracts, wills, medical reports, surveillance captures, notices, bank records, phone screens, news pages, identity files, and photo evidence.

Check:

- whether text must actually be readable in the generated image
- whether only layout is needed and text can be added later
- whether people, cars, costumes, and locations match other assets
- whether language and region match the project

Default: do not render Chinese text, Chinese UI, Chinese captions, Chinese file names, or Chinese road signs inside generated images. Use English only when text must appear. Prefer blank or replaceable text areas for long documents.

### Vehicle Asset

Make a vehicle asset when it is:

- a main character's recurring vehicle
- involved in accident, chase, kidnapping, escape, surveillance, or evidence
- repeated across scenes or episodes
- damaged in a way that must remain consistent

### Special Visual Asset

Use cautiously for:

- monster or non-human character
- special weapon
- ritual device
- large machine
- unique scar or injury
- supernatural mark
- fictional brand or organization mark

Ordinary smoke, fire, water, dust, rain, and debris usually belong in scene or shot prompts, not independent asset images.

## Independent Asset vs State Variant

Usually use one base asset and describe temporary states in generation prompts.

Examples:

- intact, torn, or blood-stained document: same base asset unless the altered state is core evidence
- normal, crashed, or wet car: same base car asset unless damaged versions recur or need exact recognition
- necklace worn, removed, or broken: same necklace base asset unless broken state is key evidence

Split state variants only when:

- the structure changes so much that the base object becomes unrecognizable
- two states recur across multiple scenes
- the state itself carries core causality or evidence recognition
- generation is likely to fail unless separate visual references are locked

## Priority Scale

### P0 Core Asset

Use for assets that:

- decide story causality
- appear frequently
- must be accurately recognized
- have high continuity risk
- anchor identity, evidence, or location logic

### P1 Important Asset

Use for assets that:

- appear multiple times
- have clear actor interaction or close-up use
- affect multiple generated shots

### P2 Support Asset

Use for assets that:

- have some recognizability
- appear limited times
- may be made later if needed

### P3 Do Not Make Separately

Use for:

- ordinary background objects
- one-off generic items
- temporary stains, rain, smoke, dust, or action states
- objects that can be directly written into a scene or shot prompt
- items with no story or continuity value

## Asset Table Notes

For each asset, record:

- stable name
- category
- first appearance
- later appearances
- story function
- usage mode
- independent asset decision
- priority
- required reference
- current status

Merge aliases for the same object. Do not duplicate an asset because different scenes call it by different names.
