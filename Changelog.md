# Changelog

See also the [releases](https://github.com/eduardoabreu81/krea2-edit-forge-neo/releases).

## v0.2.3 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.2.2 - Edits With Any Seed

- **Cleaner edits with the seed that made the picture** - editing a picture with the seed and size that made it left traces of what was to change (a silver jacket turned green kept pink, purple and blue patches) and a slightly harsher picture. Any seed works now, on Forge Neo and on reForge. Edits with the same seed and settings as before come out different; text-to-image pictures stay the same, pixel for pixel
- **With the accordion open** - the fix is part of the extension's own edit. With the accordion closed, the edit is Forge's and comes out as before

## v0.2.1 - Quiet On reForge

- **No "not verified" notice on reForge** - reForge lists the extension among its verified third-party scripts, so the "is not verified with third-party scripts" notice it writes on every generation of other families no longer names it
- **Forge Neo unchanged** - the same pictures as v0.2.0, pixel for pixel

## v0.2.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6), which loads Krea 2 on ComfyUI's code; the extension adds only what reForge lacks and changes no reForge file
- **Pictures in reForge's Reference images field** - up to three; the last one is the subject
- **Every V2 control** - boosts, placement, fit and grounding, with the layout the V2 LoRAs were trained on (text, references, result) instead of reForge's own reference order
- **Forge Neo unchanged** - edits work as in v0.1.0

## v0.1.0 - First Release

- **Krea 2 Edit V2 accordion** in txt2img and img2img
- **Subject and scene boost** - how hard the result follows each picture (upstream's `ref_boost` / `ref_boost_a`)
- **Placement** - aligned, beside or bag of features, for the subject and for the scene (`ref_position` / `ref_position_a`)
- **Fit** - pictures of other proportions are fitted in pixels, the way the V2 LoRAs were trained, instead of resized as latents
- **Grounding size** - the longest side the text encoder sees each picture at, and the pictures shown with the negative prompt too
- Saved in the generation info and restored by **PNG Info → Send to**
