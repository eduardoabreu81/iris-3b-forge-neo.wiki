# Changelog

See also the [releases](https://github.com/eduardoabreu81/iris-3b-forge-neo/releases).

## v0.4.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.4.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6): text to image, img2img, batches, the Turbo and upscaler LoRAs, **Restore x4** and **Depth**. No reForge file is changed
- **Iris sampler and schedules on reForge** - **Iris DPM++ 2M**, **Iris** and **Iris Turbo** are added to its lists
- **Forge Neo unchanged** - the same pictures as v0.3.0, pixel for pixel

## v0.3.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **Iris 3B** and shows in Forge's **Preset Editor**, where you can change it or save your own variants
- **Base and Turbo suggestions for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, a **Base** profile (Iris DPM++ 2M, Iris, 50 steps, CFG 3) and a **Turbo** profile for the Turbo checkpoint (LCM, Iris Turbo, 4 steps, CFG 1) are suggested

## v0.2.1 - Works Alongside Other Extensions

- **Plays well with other extensions** - the Forge check no longer breaks when another extension, such as MOSS-Image, loads first and hooks the loader.

## v0.2.0 - Restoration, Depth and Turbo

- **Restore x4** - a small or blurry picture restored and enlarged four times, in img2img.
- **Depth** - a depth map of any picture, in img2img.
- **Turbo LoRA** - a 1024x1024 image in 4 steps, with its own **Iris Turbo** schedule.
- **Iris DPM++ 2M** sampler - the sampler Iris was made with, now in the **iris** preset.
- **Older GPUs** - works on cards without bf16 (RTX 20xx), tested on an 8 GB RTX 2070.

## v0.1.0 - First Release

- **Iris 3B in Forge Neo** - checkpoint and text encoder load through the usual **VAE / Text Encoder** selector.
- **Iris 3B UI preset** - sampler, schedule, steps and CFG ready to generate.
- **Iris schedule** - the steps the model was trained on.
