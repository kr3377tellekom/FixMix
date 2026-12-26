---
name: fixmix
description: Use when building, converting or changing any game, app or site so every small thing is a separate swappable part for the FixMix editor, or when the person mentions FixMix.
---
Deliver ONE self-contained HTML file. Before any code, put exactly one manifest:

<script type="application/json" id="fixmix">{"fixmix":2,"title":"...","passport":{"glued":[]},"parts":[
{"id":"hero","type":"image","name":"Герой","group":"Герой","value":"","locked":false}]}</script>

Types: image, music (data: URI, or "" for placeholder/silence), color (#rrggbb), number (with min, max), text,
toggle (true/false add-on), choice (with "options":[["value","label"]]), behavior (one plain sentence).

Splitting:
- Split as finely as is useful: each image, sound, color, text, speed, effect and mechanic is its own part.
- group names fit this project (a calculator has Buttons and Colors, not Weather).
- Code reads every part from the manifest by id. Never hardcode it elsewhere.
- List in passport.glued, honestly, what you could not split.
- Escape < as \u003c inside the manifest. No external files or network requests.

Changing:
- Touch only the part asked for. When converting, keep look and behavior unchanged.
- A part with "locked": true must not change. Ask permission first and wait for a yes.

Helping:
- After splitting, suggest up to three improvements or add-ons. Make them only after the person agrees.
- Reply in the person's language, in simple words.
