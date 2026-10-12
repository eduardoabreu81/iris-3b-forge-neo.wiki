# Restore and Depth

img2img with the **Iris 3B** panel. Both tasks run in one pass and ignore the prompt text, steps, CFG and denoising.

## Restore x4

### From 256 px

<table><tr><td align="center" valign="top"><a href="images/fox-256.png"><img src="images/fox-256.png" alt="input" width="256"></a><br><sub>input, 256×256</sub></td><td align="center" valign="top"><a href="images/fox-restore-lora.jpg"><img src="images/fox-restore-lora.jpg" alt="LoRA" width="420"></a><br><sub>upscaler LoRA on iris-3b_int8_convrot</sub></td><td align="center" valign="top"><a href="images/fox-restore-official.jpg"><img src="images/fox-restore-official.jpg" alt="official" width="420"></a><br><sub>official upscaler</sub></td></tr></table>

```text
<lora:iris-3b-upscaler_r128:1>
```

The prompt of the official upscaler is left empty. The 0.5 GB LoRA and the 12 GB official upscaler give practically the same result. About 10 seconds each.

### Two tiles

<table><tr><td align="center" valign="top"><a href="images/fox-384x256.png"><img src="images/fox-384x256.png" alt="input" width="384"></a><br><sub>input, 384×256</sub></td><td align="center" valign="top"><a href="images/fox-restore-lora-wide.jpg"><img src="images/fox-restore-lora-wide.jpg" alt="result" width="600"></a><br><sub>1536×1024, two overlapping 1024×1024 tiles</sub></td></tr></table>

Upscaler LoRA on `iris-3b_int8_convrot`.

## Depth

<table><tr><td align="center" valign="top"><a href="images/fox-int8.jpg"><img src="images/fox-int8.jpg" alt="input" width="380"></a><br><sub>input</sub></td><td align="center" valign="top"><a href="images/fox-depth.png"><img src="images/fox-depth.png" alt="depth" width="380"></a><br><sub>iris-3b-depth_int8_convrot</sub></td></tr><tr><td align="center" valign="top"><a href="images/portrait-int8.jpg"><img src="images/portrait-int8.jpg" alt="input" width="380"></a><br><sub>input</sub></td><td align="center" valign="top"><a href="images/portrait-depth.png"><img src="images/portrait-depth.png" alt="depth" width="380"></a><br><sub>iris-3b-depth_int8_convrot</sub></td></tr></table>

Near is bright. The bf16 depth checkpoint gives the same maps. About 6 seconds each.
