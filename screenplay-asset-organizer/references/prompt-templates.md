# Prompt Templates

Use this file when generating an asset image prompt.

## Global Prompt Rules

Generate exactly one asset per response unless the user explicitly asks otherwise.

Write the final prompt in Chinese by default and place it in a fenced `text` code block.

The image should be a production reference asset, not a poster, ad, magazine layout, concept collage, or story scene unless the user asks for a different style.

Important text rule: section names in the prompt are instructions for the generator and must not appear inside the generated image. Tell the model not to render titles, captions, labels, watermarks, UI text, Chinese characters, document text, or decorative typography unless the user explicitly requires readable text.

For any asset that needs actual text, prefer English placeholder text or blank replaceable areas.

## Prompt Preflight

Before writing the prompt, verify:

1. Asset name and category.
2. Story function.
3. Required references and related assets.
4. Whether this is an independent asset or state variant.
5. Fixed visual traits.
6. Forbidden additions.
7. Whether image text should be blank, English-only, or explicitly readable.

## Base Template

Adapt this template to the asset category. Do not mechanically copy irrelevant fields.

```text
生成一张专业影视资产设定图，用于短剧/影视项目中【资产名称】的连续性参考。

画面比例16:9横版，纯白或极浅灰背景，真实影视美术资料风格，清晰、克制、可用于制作部门核对。画面中不得出现标题、栏目名、说明文字、中文字符、字幕、UI文字、水印、商标化广告排版或杂志海报风格。

剧情定位：【说明资产在剧情中的身份、用途、首次出现位置、连续性作用】

强制参考：【列出必须一致的人物、服装、场景、车辆、道具或用户参考图；没有则写“无”】

核心视觉设定：【尺寸比例、材质、颜色、结构、磨损、空间关系、身份识别点】

设定图内容：【根据资产类型安排主视图、反向视图、侧面、全身、局部细节、功能结构或空间视角】

一致性要求：【明确不能改变的识别点，以及和其他资产之间的对应关系】

禁止项：【禁止无关人物、重复角色、额外物件、错误文字、中文字符、广告化陈列、空间扩展、布局草图、与剧情冲突的设计】
```

## Character Asset Prompt

Include:

- one character only
- front view, three-quarter view, side view, and full body when suitable
- fixed face structure and body type
- age range, hairstyle, skin tone, costume, shoes, accessories
- restrained expression
- no duplicate person, no extra people, no exaggerated acting
- distinguish from all other characters

Use costume or stage variant only when continuity requires it.

## Scene Asset Prompt

Include:

- stable spatial structure
- main view and reverse view if useful
- key doors, windows, entrances, exits, furniture, lighting fixtures
- performance and camera blocking areas
- time or lighting state only if it is part of the asset
- no people
- no floor plan, blueprint, loose sketch, or map unless the user requests a layout asset
- no expansion into unrelated adjacent rooms or streets

## Single Prop Asset Prompt

Include:

- the prop only
- front view plus back/side/detail views when useful
- fixed material, color, size relationship, wear, marks, and recognition points
- no hands, no people, no wearing on body
- no packaging, decoration, display stand, or unrelated objects unless required by story
- no product advertisement style

## Evidence Combination Prompt

Use only when multiple items form one inseparable evidence unit.

Include:

- why the items belong together
- evidence logic and causality
- fixed relationship to characters, vehicles, costumes, time, and location
- no invented evidence
- blank or short English text zones if text is needed
- no commercial poster layout

Do not combine separate props into one board just for convenience.

## Vehicle Asset Prompt

Include:

- vehicle type, year impression, color, body shape
- front 45-degree view, rear 45-degree view, side view, driver interior if needed
- fixed wheels, lights, windows, mirrors, license-plate region
- fixed damage or wear if continuity requires it
- no people
- no other vehicles
- no car advertisement style

## Output Shape

For a single asset prompt, output:

1. Asset decision note: why this asset is being made.
2. Prompt code block.
3. Continuity note.
4. Updated progress snapshot.
