# Changelog

See also the [releases](https://github.com/eduardoabreu81/krea2-edit-forge-neo/releases).

## v0.1.0 - First Release

- **Krea 2 Edit V2 accordion** in txt2img and img2img
- **Subject and scene boost** - how hard the result follows each picture (upstream's `ref_boost` / `ref_boost_a`)
- **Placement** - aligned, beside or bag of features, for the subject and for the scene (`ref_position` / `ref_position_a`)
- **Fit** - pictures of other proportions are fitted in pixels, the way the V2 LoRAs were trained, instead of resized as latents
- **Grounding size** - the longest side the text encoder sees each picture at, and the pictures shown with the negative prompt too
- Saved in the generation info and restored by **PNG Info → Send to**
