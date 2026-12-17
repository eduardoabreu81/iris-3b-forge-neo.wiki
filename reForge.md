# Iris 3B on reForge

The extension runs on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) with the same install as on Forge Neo. It adds Iris 3B, its sampler and its two schedules to reForge in memory, when the WebUI starts, and changes no reForge file. Removing the extension leaves reForge as it was.

## Setup

| Part | File | Folder |
| :--- | :--- | :--- |
| Iris checkpoint | `iris-3b_int8_convrot` or `iris-3b_bf16` | `models/Stable-diffusion` |
| Text encoder | `qwen3vl_4b_fp8_scaled` | `models/text_encoders` |
| Turbo and upscaler LoRAs (optional) | `iris-3b-turbo_r2-1000`, `iris-3b-upscaler_r128` | `models/Lora` |
| Depth checkpoint (optional) | `iris-3b-depth_int8_convrot` or `iris-3b-depth_bf16` | `models/Stable-diffusion` |

With **Text Encoder** on **Automatic**, reForge looks for `qwen3vl_4b_fp8_scaled`. If yours is another one, choose it in that list. There is no VAE to choose.

| Use | Sampler | Schedule type | Steps | CFG |
| :--- | :--- | :--- | :--- | :--- |
| Images | Iris DPM++ 2M | Iris | 50 | 3 |
| Turbo LoRA at weight 1, or the Turbo checkpoint | LCM | Iris Turbo | 4 | 1 |
| Restore x4 and Depth | set by the extension | - | - | - |

**Restore x4** and **Depth** are in the **Iris 3B** accordion in img2img, as on Forge Neo.

## Examples

Both made on reForge with `iris-3b_int8_convrot`, 1344x768.

<table><tr><td align="center" valign="top"><a href="images/reforge-promenade.jpg"><img src="images/reforge-promenade.jpg" alt="A woman on roller skates pulled by a dog along the Copacabana promenade, 50 steps" width="420"></a><br><sub>50 steps, seed 42, about 35 s on an A40 once loaded</sub></td><td align="center" valign="top"><a href="images/reforge-promenade-turbo.jpg"><img src="images/reforge-promenade-turbo.jpg" alt="The same scene with the Turbo LoRA in 4 steps" width="420"></a><br><sub>Turbo LoRA, 4 steps, seed 43, about 5 s</sub></td></tr></table>

```text
A young woman in her mid twenties on roller skates races along the wave-patterned black and white stone promenade of Copacabana beach in Rio de Janeiro, pulled by an excited caramel-colored mixed-breed dog on a taut red leash. She leans back laughing, curly dark hair flying, wearing a yellow T-shirt, denim shorts, knee pads and white roller skates. A green coconut with a straw has just slipped from her hand, and coconut water splashes through the air beside her. Behind them the turquoise sea, the beach with colorful umbrellas and the rounded green hills under a clear blue sky. Low camera angle, bright late afternoon sunlight, sharp action photograph, the dog's paws off the ground.
```

## Compared with Forge Neo

- **50 steps** - the same prompt and seed give nearly the same picture, not the same pixels
- **Turbo LoRA** - the same seed gives another composition of the same scene
- **Restore x4** and **Depth** - practically the same result
- **Hires. fix** works on reForge; on Forge Neo it is not supported yet

On both, the Turbo LoRA can draw an extra arm or leg in a busy action scene. Try another seed, or use the 50 steps.
