# iGerman00/spillover

⭐ 88 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/iGerman00/spillover) · [官网](https://spillover.igerman.cc) · 个人维护

**桌面歌曲分离工具：拆出人声/鼓/贝斯/其他四轨**

基于 Rust 与 egui 的桌面应用（Windows/macOS/Linux），将歌曲分离为人声、鼓、贝斯与其他四个声部，输出 WAV/FLAC/MP3。核心网络 Stem Fission 由 Facebook Research 提供，本项目用 Rust 重写，不依赖 Python 或 PyTorch，全部在本地运行。提供大小两种模型（1.8 GB / 4.1 GB），GPU 通过 Vulkan/Metal/Direct3D 12 运行，GPU 失败时回退到 CPU；另有 spillover-cli 命令行工具与快捷键操作。源码构建需 Rust 1.95+，Linux 需 ALSA 头文件。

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

- Rust 重写的 Stem Fission 网络，无 Python/PyTorch 依赖，本地运行
- 支持 Vulkan/Metal/Direct3D 12 的 GPU，失败时自动回退 CPU
- GUI 与 spillover-cli 命令行两种使用方式，输出 WAV/FLAC/MP3
- 多种 GPU 上的处理时长与显存需求数据表

## 适用场景

- 为 DAW 制作准备分轨 WAV 素材
- 本地提取歌曲伴奏或人声
- 在无 Python 环境的机器上做 stem 分离

## 场景标签

 · 领域:音频/音乐工具

## 证据(README 行号)

> L2:  Splits songs into vocals, drums, bass and the rest.
> L11: Drop a song and get four WAV files to drag into your DAW, or save the mix as you set it as WAV, FLAC or MP3. Everyt

## 星数曲线

```mermaid
xychart-beta
    title "iGerman00/spillover 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 18 --> 87
    line [23, 70, 82, 82]
```

2026-12-30 23 → 2027-01-02 82（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `82f6e22a7b89` · [字段定义](../../DATASET.md)*
