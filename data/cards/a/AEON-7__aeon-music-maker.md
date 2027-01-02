# AEON-7/aeon-music-maker

⭐ 15 · Python · MIT · 推送 2026-11-13 · [GitHub](https://github.com/AEON-7/aeon-music-maker) · 个人维护

**包装 ACE Step 1.5 的命令行音乐生成与母带处理工具**

以 ComfyUI 为后端的 CLI 客户端：向 ComfyUI HTTP API 发送工作流，调用 ACE Step 1.5 XL 生成音乐，并经一条保留动态的母带链（HPF→EQ→磁带饱和→LUFS 增益匹配→真峰值限制）输出 48 kHz 无损 FLAC。提供 5 种 ACE Step 变体（50 步全质量到 8 步蒸馏）、6 个按提示词自动选择的母带预设、歌词演唱、seed 复现。需自备运行中的 ComfyUI 实例、Python 3.10+ 与约 30 GB 模型磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 种 ACE Step 变体经单个 CLI 参数切换
- 6 个母带预设按提示关键词自动选取或 --master 固定
- seed 复现：同提示同 seed 输出字节一致的音轨
- 支持 SSH 隧道远程调用 GPU 机器上的 ComfyUI

## 适用场景

- 文本提示生成带母带处理的完整音乐曲目
- 让 ACE Step 按给定歌词演唱
- 本地笔记本远程编排 GPU 服务器上的生成任务

## 场景标签

 · 领域:音频/音乐生成

## 证据(README 行号)

> L4: > Standalone music generator with studio-grade dynamics-preserving mastering. Wraps ACE Step 1.5 XL (full-quality AP
> L43: This tool is a **client** for a ComfyUI server — it sends workflow JSON to ComfyUI's HTTP API and receives back the

## 星数曲线

```mermaid
xychart-beta
    title "AEON-7/aeon-music-maker 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `28a2fe1de433` · [字段定义](../../DATASET.md)*
