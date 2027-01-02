# yeufonic/yeufonic

⭐ 92 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/yeufonic/yeufonic) · [官网](https://yeufonic.com) · 个人维护

**在本地 PC 用 YuE2 生成歌曲、翻唱与音乐视频的 Web 应用**

为开源音乐模型 YuE2 提供的 Web 界面：从提示词写歌、翻唱自己的录音、做纯音乐，支持可编辑乐谱、声部提取、和声、卡拉OK与音乐视频。引擎可选 ComfyUI（YuE2 节点）或 yue2.cpp（GGUF，适配较小显卡），LoRA 与音色可自训或导入。Windows 提供安装包，macOS 走 Apple silicon 磁盘镜像（经 Metal 用 GPU），Linux/Docker 亦可部署，全部本地运行、无云无账号；歌词外接 LLM 为可选项。许可为个人非商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双引擎：ComfyUI + YuE2 节点或 yue2.cpp (GGUF)
- 本地 LoRA 训练与录音音色训练（Docker/Windows）
- MCP 服务器（默认关闭）允许 Claude Code 等 agent 操作作曲、翻唱
- 卡拉OK歌词强制对齐覆盖 1,130+ 语言（MMS-FA + uroman）

## 适用场景

- 在自己的 GPU 上从提示词或录音生成整首歌曲与翻唱
- 训练自己的风格 LoRA 或音色并导入使用
- 给曲目生成对口型、有分镜的音乐视频
- 通过 MCP 让 AI agent 用自然语言代为创作与管理曲库

## 场景标签

`微调` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L31: A web interface for YuE2, the open music
> L36: - **Choose your engine:** ComfyUI with the YuE2 nodes, or yue2.cpp (GGUF) for smaller GPUs.
> L72: Everything runs on one machine, in two parts: the app and the engine. With Docker they are two

## 星数曲线

```mermaid
xychart-beta
    title "yeufonic/yeufonic 星数(近 4 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 83 --> 93
    line [84, 88, 92, 92]
```

2026-12-27 84 → 2027-01-02 92（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `f9b6709b1294` · [字段定义](../../DATASET.md)*
