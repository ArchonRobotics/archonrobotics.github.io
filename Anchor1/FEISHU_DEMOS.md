# Additional PNL and PICO demos

Source: [开源github page素材](https://yuanceai.feishu.cn/wiki/Ehtpw8OgTiCMBtkInW6cn4HUn2c), document revision 49, retrieved 2026-12-08. Source access requires Feishu permission.

The input/reconstruction labels follow the source document. Each GIF contains the full source clip at its original speed, without trimming, cropping, or reverse playback. Encoding: 400 × 225, 10 fps, 64-color palette, no audio, infinite loop. Timing is rounded to 0.1 seconds.

The README embeds only the PICO input and Noitom PN Link input previews, labeled by device, and links to full MP4 playback. Reconstruction variants remain available in this catalog. The original full GIFs remain available for archival use.

| Demo | GIF | Duration | Size (MB) | Original attachment |
| --- | --- | ---: | ---: | --- |
| PICO input | [feishu-pico-input-full.gif](feishu-pico-input-full.gif) | 54.5 s | 9.69 | `file_v3_00185_7e622cf4-a02d-46e7-83b8-753b9cb4e0ag.mov` |
| PICO reconstruction | [feishu-pico-reconstruction-full.gif](feishu-pico-reconstruction-full.gif) | 57.7 s | 10.16 | `file_v3_00185_4cb22571-46b7-4085-9ede-4e33217dc4bg.mov` |
| PNL input | [feishu-pnl-input-full.gif](feishu-pnl-input-full.gif) | 116.3 s | 21.83 | `PNL_ref.mp4` |
| PNL reconstruction | [feishu-pnl-reconstruction-full.gif](feishu-pnl-reconstruction-full.gif) | 110.6 s | 23.78 | `2354460778.mov` |

## README previews and full playback

The preview GIFs are eight-second continuous excerpts, at original speed, 400 × 225, 8 fps and 64 colors. They loop; they are not the full single-take demonstrations. README captions explicitly link to the complete clips.

The full MP4s are derived from the existing full GIFs above, not the original camera files. They retain every source GIF frame, its full duration and 10 fps timing, without cuts or speed changes. H.264 / yuv420p encoding adds one bottom padding row (400 × 226) and places MP4 metadata first for progressive playback. Resolution and color detail are limited by the GIF sources; there is no audio.

| Demo | Preview interval | Preview GIF | Full MP4 | Full duration |
| --- | --- | --- | --- | --- |
| PICO · Input | 24–32 s | [Preview](teleop-pico-input-preview.gif) (1.11 MB) | [Watch full demo](https://archonrobotics.github.io/Anchor1/teleop-pico-input-full.mp4) (1.44 MB) | 54.5 s |
| PICO · Reconstruction | 24–32 s | [Preview](teleop-pico-reconstruction-preview.gif) (1.11 MB) | [Watch full demo](https://archonrobotics.github.io/Anchor1/teleop-pico-reconstruction-full.mp4) (1.49 MB) | 57.7 s |
| Noitom PN Link · Input | 16–24 s | [Preview](teleop-pnl-input-preview.gif) (1.01 MB) | [Watch full demo](https://archonrobotics.github.io/Anchor1/teleop-pnl-input-full.mp4) (3.42 MB) | 116.3 s |
| Noitom PN Link · Reconstruction | 16–24 s | [Preview](teleop-pnl-reconstruction-preview.gif) (1.28 MB) | [Watch full demo](https://archonrobotics.github.io/Anchor1/teleop-pnl-reconstruction-full.mp4) (3.36 MB) | 110.6 s |

The two previews embedded in the README total 2.12 MB, versus 65.46 MB for the previous four full GIF embeds (96.8% less). All four generated previews total 4.52 MB. Full MP4s load only when opened: the two linked input demos total 4.86 MB, and all four MP4s total 9.70 MB. Sizes use decimal MB.
