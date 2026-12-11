# Text to Image

The **Iris 3B** preset (**iris** on an older Forge Neo): Iris DPM++ 2M, schedule Iris, 50 steps, CFG 3, empty negative prompt, 1024×1024, seed 42. Text encoder `qwen3vl_4b_fp8_scaled`.

### Red fox

<table><tr><td align="center" valign="top"><a href="images/fox-int8.jpg"><img src="images/fox-int8.jpg" alt="INT8" width="420"></a><br><sub>iris-3b_int8_convrot</sub></td><td align="center" valign="top"><a href="images/fox-bf16.jpg"><img src="images/fox-bf16.jpg" alt="bf16" width="420"></a><br><sub>iris-3b_bf16</sub></td></tr></table>

```text
a red fox sleeping in fresh snow, golden hour, soft light, detailed fur
```

The two checkpoints give practically the same picture. On the RTX 2070, which has no bfloat16, the bf16 checkpoint runs in float16.

### Glitter portrait

<a href="images/portrait-int8.jpg"><img src="images/portrait-int8.jpg" alt="portrait" width="520"></a>

```text
Close-up portrait of a young woman with silver glitter freckles and iridescent makeup, soft pastel background, high fashion beauty photography
```

`iris-3b_int8_convrot`.
