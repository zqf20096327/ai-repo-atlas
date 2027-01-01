# iGerman00/spillover

⭐ 82 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/iGerman00/spillover) · [官网](https://spillover.igerman.cc) · 个人维护

**本地歌曲分离为人声/鼓/贝斯/其余四轨的 Rust 桌面应用**

基于 egui 与 wgpu 的跨平台桌面应用（Windows/macOS/Linux），将歌曲拆分为 vocals、drums、bass、other 四个 WAV 文件，可拖入 DAW。使用 Facebook Research 的 Stem Fission 网络以 Rust 重写，不依赖 Python 与 PyTorch，全部本地运行。提供 GUI 与 spillover-cli 命令行两种方式，支持 Small/Large 两种模型；GPU 失败时可回退到处理器继续运行。构建需 Rust 1.95+，Linux 需 ALSA 头文件。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Stem Fission 网络的 Rust 重写，无 Python/PyTorch 依赖
- GUI 与 CLI 双入口，输出四轨 WAV 可拖入 DAW
- 支持 Vulkan/Metal/Direct3D 12 的 GPU，失败时回退 CPU
- Small/Large 双模型，支持按需选择 stems 与输出目录

## 适用场景

- 把歌曲拆成伴奏与人声用于翻唱或混音
- 在 DAW 中对四轨分别处理做音乐制作
- 无网络环境下本地批量提取歌曲分轨

## 场景标签

 · 领域:音频/音乐制作工具

## 证据(README 行号)

> L2:  Splits songs into vocals, drums, bass and the rest.
> L11: Drop a song and get four WAV files to drag into your DAW. Everything runs on your computer. The networks are Stem F

## 星数曲线

```mermaid
xychart-beta
    title "iGerman00/spillover 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 18 --> 87
    line [23, 70, 82]
```

2026-12-30 23 → 2027-01-01 82（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `faef2da251be` · [字段定义](../../DATASET.md)*
