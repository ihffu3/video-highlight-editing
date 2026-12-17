# A cut can be well timed and still lose the subject

[English overview](../README.md) · [中文概览](../README_CN.md)

Consider an invented 12-second clip. The subject approaches the camera, jumps, then appears on the other side of the frame after a camera cut. Each column below represents one second.

```text
Second        0 1 2 3 4 5 6 7 8 9 10 11
Action        . . . x x x . . x x  x  .
First cut     . . x x x x . x x x  x  .
Tighter cut   . . . x x x . . x x  x  .
```

The first cut keeps eight seconds. Removing two seconds of lead-in retains all six seconds of action in this example. A shorter edit alone says nothing about quality unless the intended action is preserved.

## Framing after a camera cut

For a 1920 × 1080 source, consider a vertical 594 × 1056 crop. Below, horizontal positions use pixels from the left edge. Both crops have the same dimensions.

| Shot | Subject centre | Fixed crop | Adjusted crop |
| --- | ---: | --- | --- |
| First jump | 410 | 113–707 · visible | 113–707 · visible |
| Landing from another angle | 1480 | 113–707 · missed | 1183–1777 · visible |

The time intervals can be correct even when the fixed crop misses the landing. This is why temporal selection and framing need separate checks.

## 同一段高光，两个判断

这条虚构的 12 秒视频中，第一次剪辑保留了 8 秒，其中有 2 秒是动作前的铺垫。第二次剪辑保留了全部 6 秒动作。镜头切换后，主体中心从横向第 410 像素移到第 1480 像素，沿用第一个镜头的竖屏裁剪框会漏掉落地动作。时间区间和主体位置需要分别检查。

The numbers illustrate the problem only. They are independent of the competition data and scoring rules.
