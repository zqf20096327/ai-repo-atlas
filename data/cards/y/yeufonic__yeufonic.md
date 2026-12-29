# yeufonic/yeufonic

⭐ 88 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/yeufonic/yeufonic) · [官网](https://yeufonic.com) · 个人维护

**本地运行 YuE2 模型写歌、翻唱并制作 MV 的 Web 应用**

为开源音乐模型 YuE2 提供的本地 Web 界面，可从提示词生成歌曲、转录并翻唱自己的录音、制作纯音乐与音乐视频。架构分两部分：应用容器（localhost:8090）与引擎容器（ComfyUI+YuE2 节点或 yue2.cpp/GGUF），全部在单机运行，无云端和账号。支持乐谱编辑、LoRA 训练与导入、录音声线训练、人声/鼓/贝斯分轨、卡拉OK、和声、母带处理机架，并提供默认关闭的 MCP 服务器供 AI agent 调用。许可证为个人非商业用途。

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

- 两种引擎可选：ComfyUI+YuE2 节点或 yue2.cpp（GGUF，适合较小 GPU）
- 从提示词生成乐谱计划并编辑渲染，或转录录音后改编旋律与和弦
- 训练或导入风格 LoRA 与录音声线，做人声和声（最多 6 层）
- 内置 MCP 服务器（默认关闭）让 Claude Code 等 agent 控制创作

## 适用场景

- 在自己电脑上从歌词和风格提示生成完整歌曲
- 把录制的演唱或哼唱翻唱成新版本并导出分轨给 DAW
- 训练自己的声线或风格 LoRA 后批量产出翻唱
- 用无主唱伴奏轨和同步歌词做卡拉OK

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L31: A web interface for YuE2, the open music
> L36: - **Choose your engine:** ComfyUI with the YuE2 nodes, or yue2.cpp (GGUF) for smaller GPUs.
> L72: containers; the Windows installer runs the same two natively. No cloud and no accounts; an

## 星数曲线

```mermaid
xychart-beta
    title "yeufonic/yeufonic 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 83 --> 89
    line [84, 88, 88]
```

2026-12-27 84 → 2026-12-29 88（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `14c6794a7662` · [字段定义](../../DATASET.md)*
