# nullkelvin/mascaron

⭐ 17 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/nullkelvin/mascaron) · [官网](https://mascaron.dev) · 个人维护

**将人像照片转为可说话 3D 点云头像，供 AI agent 与应用使用**

由 maker 与 player 两部分组成：maker 将一张正面人像照片处理成约 240 KB 的 .masc 文件（用 MediaPipe 的三个小型网络定位面部 478 个关键点，再按固定规则与 3D 头部拟合生成点云与表情绑定）；player 以 9 种语言（JavaScript、Swift、Kotlin、Java、C#、Dart、Rust、Python、C++）加载该文件，提供 3D 转动、眨眼、微笑、42 种语言的口型同步及点云特效动画。同一照片在任意语言与 Intel/ARM 上生成逐字节相同的文件，首次运行后可离线工作，照片不上传。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人像照片一键生成 .masc 点云头像文件，maker 在设备本地运行
- player 支持 9 种语言绑定（Web 组件/SwiftUI/Jetpack Compose/WPF/Unity/Flutter/egui/Qt 等）
- 42 种语言的口型同步与表情指令（smile、laugh 等）
- 点云特效：如雨落下、碎裂、吹散、变心跳

## 适用场景

- 给 AI agent 加一个可说话的 3D 头像
- 在网页、游戏或应用中展示会动的点云人像
- 让用户用自己的照片在本地生成个性化头像

## 场景标签

 · 领域:开发者工具/创意编程

## 证据(README 行号)

> L3: Turn a portrait into an animated 3D face made of dots. The **maker** turns a photo into one small `.masc` file, and 
> L13: The face turns in 3D, blinks, smiles, laughs, talks in 42 languages and pulls faces. Its dots can rain in, shatter,
> L152: |1|`decode.rs`, `finder.rs`, `photo.rs`|Reads the photo, finds the face and 478 landmarks on it with three small n

## 星数曲线

```mermaid
xychart-beta
    title "nullkelvin/mascaron 星数(近 3 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 7 --> 18
    line [8, 17, 17]
```

2026-12-28 8 → 2027-01-01 17（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d48443e642bf` · [字段定义](../../DATASET.md)*
