# SuYu Boundless · 素玉无界

A minimalist **60 : 30 : 10** eye-care theme for **Antigravity** — crafted for 10-hour daily focus, reading, and coding.

专为每天长时间专注对话、阅读与编码打磨的极简护眼主题，昼夜双模自动配对，全程保持 **Default** 对比度即可获得最佳体验。

![SuYu Boundless Day and Night Preview](preview/01_hero.jpg)

## 30-Second Install · 30 秒极简安装

**Step 1 — Clone into Antigravity's plugins folder:**

```bash
git clone https://github.com/anytimeatvibe/antigravity-theme-suyu-boundless.git ~/.gemini/config/plugins/suyu-boundless
```

*(No git? Download the latest ZIP from [Releases](https://github.com/anytimeatvibe/antigravity-theme-suyu-boundless/releases) and move the unzipped folder to `~/.gemini/config/plugins/suyu-boundless`.)*

**Step 2 — Enable & apply:**
1. Open Antigravity → **Plugins** → confirm **SuYu Boundless · 素玉无界** is enabled.
2. Go to **Settings → Appearance → Preset** and select **SuYu Boundless · 素玉无界**.
3. Keep **Contrast** on **Default**, and optionally set **Appearance → Advanced Settings → Conversation width** to **Narrow** for the calmest reading rhythm.

## Highlights · 设计亮点

- **Zero Glare · 零眩光护眼** — No `#FFFFFF` white glare, no `#000000` black smear (`OLED RGB >= 18` on chat canvas, nocturnal short-wave blue `B <= 240`, balanced Day/Night WCAG AAA `~11.0:1`).
- **Boundless Four-Plane Space · 真无界四层空间** — Soft-feathered Warm Jade Day (`#ECE6DA` / `#F6F2EA`) and cool moonlit ink × warm candlelit reading pool Night (`#161B22` / `#2B251E`), paired with a single-layer borderless floating composer.
- **Void-and-Cluster Blue-Noise Tactility · 蓝噪声绒砂纸感** — Toroidal Ulichney blue-noise paper & matte ink-stone textures (`-87%` Day / `-79%` Night low-frequency clumping vs. standard grain, `1.49 MB` lossless indexed bundle).
- **Flexoki-Balanced CVD-Safe Syntax · 彩墨等重与色弱友好语法** — Equal perceptual lightness across all 18 Prism tokens (`L` span `0.049` Day / `0.060` Night), mineral celadon-teal `builtin`, cool slate/silver JSON `property`, and verified Deutan/Protan-safe Diff & string separation.

<details>
<summary>More Previews &amp; Palette · 更多实机预览与色值表</summary>

| Day · 昼（素玉羊脂） | Night · 夜（冷月暖烛） |
| :---: | :---: |
| ![Day Chat](preview/02_day_chat.jpg) | ![Night Chat](preview/03_night_chat.jpg) |

![Optical Architecture](preview/04_craft.jpg)

| Role | Day (Light) | Night (Dark) |
| :--- | :--- | :--- |
| **Canvas (60%)** | `#ECE6DA` | `#161B22` |
| **Sidebar (30%)** | `#E4DCCD` | `#0E1116` |
| **Floating Card (30%)** | `#FBF8F1` | `#2F2923` |
| **Body Ink** | `#322D26` | `#D8D0C0` |
| **Primary (10%)** | `#2650A4` | `#7AA3F0` |
| **Inline Code** | `#8E4316` | `#E8AF74` |
| **Keyword / Function** | `#254FA4` / `#9C4410` | `#88AEF0` / `#E8AC6E` |
| **Builtin / Property** | `#19636E` / `#3E4A5C` | `#76C2C7` / `#B6C3D6` |
| **Class / Tag / String / Number** | `#7B3B8E` / `#544496` / `#2A6B42` / `#9C384E` | `#C89AE0` / `#A99FF0` / `#88CCA5` / `#E396A4` |
| **Diff Inserted / Deleted** | `#166D5B` / `#A5332E` | `#74CCB0` / `#E68B82` |

</details>

## License

[MIT](LICENSE)
