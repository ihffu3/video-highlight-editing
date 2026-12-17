# Video highlight editing with a multimodal model

[中文](README_CN.md) · [Editing example](docs/example.md) · [Yuchang Zhu](https://github.com/ihffu3)

**National First Prize · 2nd place overall in the track**

2026 全球校园人工智能算法精英大赛 · 产业命题赛道

A highlight editor makes two linked decisions. It must pick the part of the action worth keeping and keep the subject in frame when the output aspect ratio changes. The competition system combined temporal selection and spatial cropping under a 9B-parameter deployment limit.

## How the editor works

```mermaid
flowchart LR
    A[Video] --> B[Temporal student]
    B --> C[Highlight intervals]
    C --> D{Output format}
    D --> E[Wide to portrait]
    D --> F[Portrait to wide]
    D --> G[Same aspect ratio]
    E --> H[Validate output]
    F --> H
    G --> H
```

- **Time selection.** Distillation turned a 20-pass teacher procedure into one student pass for the full sequence. Five rounds of preference alignment reduced the fraction of selected frames from 48.4% to 41.3%, trimming lead-in footage.
- **Framing.** Separate crop strategies handle wide-to-portrait, portrait-to-wide and unchanged aspect ratios. [A worked example](docs/example.md) shows why the same crop can fail across shots.
- **Deployment.** Vocabulary pruning and staged weight merging combined seven checkpoints into a single rank-112 adapter. The loaded model used **7.902B parameters**.

## Recorded checks

| Measurement | Result | Scope |
| --- | ---: | --- |
| Output validation | 890 / 890 | Semifinal videos with non-empty output meeting format and budget checks |
| BF16 processing time | 1.19 s/video | Single A800, project benchmark |
| INT8 processing time | 0.95 s/video | Single A800, project benchmark |

The validation count measures output compliance. Editing quality was evaluated separately in the competition. The latency figures refer to the project's test setup and video mix.

This is a technical overview of a team entry. The implementation, model weights, contest media and original submission files are excluded.
