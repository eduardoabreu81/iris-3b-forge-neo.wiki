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

Both made on reForge with `iris-3b_int8_convrot`. Times on an A40, once the model is loaded.

### 50 steps

<a href="images/reforge-promenade.jpg"><img src="images/reforge-promenade.jpg" alt="A woman on roller skates with a dog on a leash on the Copacabana promenade" width="720"></a>

1344x768, seed 53, about 35 s.

```text
A young woman in her mid twenties glides on white quad roller skates along the wave-patterned black and white stone promenade of Copacabana beach in Rio de Janeiro, beside a happy caramel-colored mixed-breed dog that trots ahead of her on a red leash. She holds the leash in one hand and laughs, curly dark hair in the wind, wearing a yellow T-shirt, denim shorts and black knee pads. Behind them the dry sand with colorful beach umbrellas, the calm turquoise sea and the rounded green hills under a clear blue sky. Full body view from the side, bright late afternoon sunlight, natural photograph.
```

### Turbo LoRA, 4 steps

<a href="images/reforge-lisbon-turbo.jpg"><img src="images/reforge-lisbon-turbo.jpg" alt="A couple running down a street in Lisbon in the rain, with a yellow tram behind them" width="520"></a>

1024x1024, seed 42, about 5 s.

```text
A candid 35mm photograph of a couple in their twenties running downhill and laughing in the rain on a steep cobblestone street in Lisbon. She wears a mustard raincoat and holds his hand, he wears a soaked denim jacket and shields his head with a folded newspaper. Behind them a yellow tram climbs the hill with its headlight on, tiled facades and wet laundry line the street, and the stones reflect the warm light of the shop windows. Motion in their hair and clothes, shallow depth of field <lora:iris-3b-turbo_r2-1000:1>
```

## Compared with Forge Neo

- **50 steps** - the same prompt and seed give nearly the same picture, not the same pixels
- **Turbo LoRA** - the same seed gives another composition of the same scene
- **Restore x4** and **Depth** - practically the same result
- **Hires. fix** works on reForge; on Forge Neo it is not supported yet

On both, the Turbo LoRA can draw an extra arm or leg, or a broken leash, in a busy scene. Try another seed, or use the 50 steps.
