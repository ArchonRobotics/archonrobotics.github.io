# Anchor 1 demo assets

Source: [Anchor 1 official project page](https://www.archon.tech/research/anchor1). Checked on 2026-12-08.

Full source clips, with no added speed-up, trimming, cropping, or reverse playback. GIFs loop indefinitely. Frame sampling is 10–12 fps; GIF timing is rounded to centiseconds. Single-scene and benchmark GIFs are 400 px wide; operator/device comparisons are 640 px wide.

The benchmark animations are motion examples from the website, not real-robot controller demonstrations.

## Suggested README selection

Start with bending, kneeling, small lateral steps, fine ankle control, PICO bending, and one operator/device comparison. Link to the remaining assets to keep initial loading manageable.

## Available GIFs

| Demo | Category | GIF duration | Dimensions | Size (MB) | Original video |
| --- | --- | ---: | --- | ---: | --- |
| [Bending to reach the floor](bending-to-reach-the-floor-04.gif) | Real robot | 7.58 s | 400 × 225 | 1.85 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/bending-to-reach-the-floor-04.mp4) |
| [Kneeling reaches](kneeling-reaches.gif) | Real robot | 12.66 s | 400 × 225 | 3.81 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/kneeling%3Dreaches.mp4) |
| [Small lateral steps](small-lateral-steps.gif) | Real robot | 10.33 s | 400 × 225 | 3.46 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/small-lateral-steps.mp4) |
| [Touching the ankle](touching-the-ankle.gif) | Real robot | 6.25 s | 400 × 209 | 2.13 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/touch-ankle-03.mp4) |
| [Fine ankle control](fine-ankle-control.gif) | Real robot | 8.58 s | 400 × 209 | 3.08 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/fine-ankle-control-03.mp4) |
| [PICO - bending](pico-bending.gif) | PICO | 8.16 s | 400 × 225 | 2.77 | [MP4](https://static-yuancefuture-official.oss-cn-shanghai.aliyuncs.com/blog/anchor1/pico-bending.mp4) |
| [PICO - lateral steps](pico-lateral-steps.gif) | PICO | 13.30 s | 400 × 225 | 3.16 | [MP4](https://static-yuancefuture-official.oss-cn-shanghai.aliyuncs.com/blog/anchor1/pico-lateral-steps.mp4) |
| [Upper-body movements](operators-upper-body.gif) | Different operators | 6.66 s | 640 × 360 | 3.59 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/upper-body-movements.mp4) |
| [Bending & reaching](operators-bending-reaching.gif) | Different operators | 8.58 s | 640 × 360 | 4.79 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/bending-and-reaching.mp4) |
| [Squatting & low reaches](operators-squatting.gif) | Different operators | 12.50 s | 640 × 360 | 4.57 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/squatting-and-low-reaches.mp4) |
| [Kneeling & recovery](operators-kneeling-recovery.gif) | Different operators | 5.00 s | 640 × 360 | 2.89 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/kneeling-and-recovery.mp4) |
| [Standing & bending](devices-standing-bending.gif) | Four input devices | 10.20 s | 640 × 360 | 5.50 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/standing-and-bending.mp4) |
| [Low reaches & recovery](devices-low-reaching-recovery.gif) | Four input devices | 9.80 s | 640 × 360 | 4.92 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/low-reaches-and-recovery.mp4) |
| [Combine Stepping, Bending, and Reaching](benchmark-stepping-bending-reaching.gif) | In-house benchmark | 10.25 s | 400 × 425 | 1.18 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/01_Chingmu_Sequence_REC-12848_BVH_Take_002_huchuanxiang.mp4) |
| [Single Forward Step](benchmark-single-forward-step.gif) | In-house benchmark | 4.08 s | 400 × 425 | 0.39 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/02_Chingmu_Mobile_REC-11593_BVH_Take_002_pujianzhong.mp4) |
| [End-Effector Stability](benchmark-end-effector-stability.gif) | In-house benchmark | 13.58 s | 400 × 425 | 0.70 | [MP4](https://assets.archonrobotics.tech/blog/anchor1/05_Chingmu_End-Effector-Stability_REC-13792_BVH_Take_003_dingzhihao.mp4) |

## Longer candidates not converted

The following clips were measured but left out of this short-clip batch; no arbitrary excerpts were cut.

| Demo | Original duration | Source |
| --- | ---: | --- |
| Tracing ANCHOR on a real robot | 104.51 s | [MP4](https://assets.archonrobotics.tech/blog/anchor1/20261101-161141.mp4) |
| Climbing stairs | 18.73 s | [MP4](https://assets.archonrobotics.tech/blog/anchor1/landing-6.mp4) |
| Deep Squat | 16.52 s | [MP4](https://assets.archonrobotics.tech/blog/anchor1/01_deep_squat__rw_x%2B030_y%2B000_z090__pose_expanded_a5.mp4) |
| Standing | 16.52 s | [MP4](https://assets.archonrobotics.tech/blog/anchor1/07_standing__rw_x%2B030_y%2B000_z130__pose_expanded_a0.mp4) |

## Embedding example

```html
<img src="https://raw.githubusercontent.com/ArchonRobotics/archonrobotics.github.io/main/Anchor1/small-lateral-steps.gif" alt="Small lateral steps" width="400">
```

The remote URL becomes usable after the files are pushed to the repository.
