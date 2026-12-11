---
name: xxd-panel-401
description: "XXD Panel 401｜Station-Line Travel Poster: keeps the photograph above and redraws its subject and setting below as a monochrome travel illustration on warm ivory. A vivid hue from the photo fills solid silhouettes, while uniform monoline outlines reduce the surroundings to geometric facades and a one-point-perspective corridor; occasional gingham checks add a patterned accent. The symmetrical composition grounds the subject in a foreground band and balances it with a large condensed title, a small caption and an English word. Text may be in any language, with Chinese in simplified characters. Suits clear subjects and scenes with strong depth, including food, street objects, people, flowers and architecture. Outputs PNG top-bottom or left-right comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-401 or asks for monochrome line-art travel posters, station-sign titles or nostalgic photo illustrations."
---

# XXD Panel 401

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The lower design turns the photograph's subject and spatial structure into a monochrome line-art travel poster on warm ivory, while the photograph remains above. A one-point perspective draws the eye into a central depth, with stacked geometric facades on both sides and the subject arranged as a horizontal foreground band. The subject is rendered as a solid silhouette; the background stays in outlines, with occasional gingham-check fills. Uniform-weight monoline vector strokes and hard-edged flat fills keep the forms crisp, while alternating positive and negative shapes separate the subject from the surrounding linework. Use one colour throughout, taking its hue from the photograph's most striking saturated colour and keeping it vivid against the warm ground, for a lively, nostalgic feeling. Keep the composition symmetrical around the central axis, with the foreground weight balanced by the title above and the artwork running to the edges. Set one large, condensed title across the top, drawn from a concrete place or object in the photograph and filling the width like lettering on a station name sign. Place a small exhibition-label annotation beneath it, paired with one English word. Text may be in any language; Chinese, when used, is in simplified characters. Keep the caption factual and concise, without reflective musings. Reject multicolour illustration, sketchy or variable-weight outlines, empty unstructured backgrounds, off-centre layouts, decorative gradients, additional title blocks, reflective copy, or imagery that abandons the photograph's subject and spatial arrangement.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-401/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-401-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
