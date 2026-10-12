# Turbo LoRA

The [Iris-3B Turbo LoRA](https://huggingface.co/pentacoxian-dev/iris-3b-turbo-lora) (`r2-1000`, saved as `iris-3b-turbo_r2-1000.safetensors`): LCM, schedule Iris Turbo, 4 steps, CFG 1, 1024×1024, seed 42, `iris-3b_int8_convrot`. About 4 seconds per image on the RTX 2070.

### Glitter portrait

<table><tr><td align="center" valign="top"><a href="images/portrait-int8.jpg"><img src="images/portrait-int8.jpg" alt="base" width="420"></a><br><sub>base model, 50 steps, CFG 3</sub></td><td align="center" valign="top"><a href="images/portrait-turbo.jpg"><img src="images/portrait-turbo.jpg" alt="turbo" width="420"></a><br><sub>Turbo LoRA, 4 steps, CFG 1</sub></td></tr></table>

```text
Close-up portrait of a young woman with silver glitter freckles and iridescent makeup, soft pastel background, high fashion beauty photography <lora:iris-3b-turbo_r2-1000:1>
```

The face, the glitter and the makeup hold up; the background follows "soft pastel" less closely - the Turbo LoRA trades some variety for speed.

### Red fox

<table><tr><td align="center" valign="top"><a href="images/fox-turbo.jpg"><img src="images/fox-turbo.jpg" alt="turbo" width="420"></a><br><sub>Turbo LoRA, 4 steps</sub></td><td align="center" valign="top"><a href="images/fox-4-steps-no-lora.jpg"><img src="images/fox-4-steps-no-lora.jpg" alt="no LoRA" width="420"></a><br><sub>the same 4 steps without the LoRA</sub></td></tr></table>

```text
a red fox sleeping in fresh snow, golden hour, soft light, detailed fur <lora:iris-3b-turbo_r2-1000:1>
```
