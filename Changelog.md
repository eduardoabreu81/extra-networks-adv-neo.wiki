# Changelog

See also the [releases](https://github.com/eduardoabreu81/extra-networks-adv-neo/releases).

## v0.1.1 - reForge Support

- **Every Extra Networks tab on reForge (Gradio 6)** - the advanced search now also works in the tabs opened after the page loads (img2img, and txt2img's LoRA tab when it is opened later); Forge Neo is unchanged

## v0.1.0 - First Release

A search that finds the model you mean, a folder filter that stays a folder filter, and base model chips.

- **Find models by their Civitai name and trigger words** - a LoRA saved as `1.safetensors` or a UUID shows up when you type its name or its trigger
- **Words match at the start of a word** - `flux` finds `flux_dev` and no longer `superflux`; `_` `-` `.` count as spaces, and the hash and the description no longer get in the way
- **Search syntax** - `"exact words"`, `-exclude`, `a | b`, `*anywhere`, and `name:` `folder:` `tag:` `base:` `hash:` `desc:` for one field only
- **Real folder filter** - click a folder for only that folder, Ctrl+click to add more, Alt+click to exclude one; folders never go into the search box
- **Filter bar** - result count, the folders you picked, and base model chips (SDXL, Flux.1, Anima, Krea...) with counts
- **On/off switch** that applies right away; add it to Quicksettings for a switch in the top bar
