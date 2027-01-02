# heshengtao/ai-daw

⭐ 26 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/heshengtao/ai-daw) · 个人维护 · 中文 README

**AI 原生桌面数字音频工作站，让 AI Agent 操作编曲混音**

本地运行的轻量级 DAW，提供多轨时间线、钢琴卷帘、混音台、自动化轨道、内置合成器与 VST3/CLAP/AU 插件宿主。应用捆绑一个 Skill，通过内置 MCP 服务器教会任意支持 Agent Skills 的 AI harness 操作运行中的应用——添加轨道、写音符、调混音、导出 WAV，所有编辑进入与 UI 相同的命令管线和撤销历史。音乐生成默认不内置，SoulX-Singer 歌声与变声模型按需下载；Inspire 页支持本地 YuE2/ACE-Step 权重及 Suno 等云服务。无账号、无 API key、音频不出本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 Skill + MCP 让任意 AI harness 操作运行中的 DAW
- 本地 YuE2/ACE-Step 与云服务（Suno/Mureka 等）统一生成入口
- VST3/CLAP/AU 插件宿主与插件管理器，18 个内置采样乐器
- 本地 AI：节拍检测、去噪、 stems 分离，CPU 默认可选 CoreML/DirectML

## 适用场景

- 让 AI agent 在真实 DAW 会话里编曲、写音符、调混音
- 一行描述生成歌曲小样并继续续写
- 测试模型对歌曲创作的实际能力并收集编辑轨迹
- 本地完成录音、编曲、混音、母带与导出

## 场景标签

 · 领域:音乐制作/AI 音频工具

## 证据(README 行号)

> L17: **AI DAW is a small, AI-native music studio for your desktop** — write, arrange, mix, and master in one lightweight
> L19: It is a real DAW: a multi-track timeline, a piano roll, a mixer with sends and buses, automation lanes, a built-in 
> L72: - **One dropdown, two engines** — local YuE2 / ACE-Step weights and any configured cloud service (Suno / Mureka / L

## 星数曲线

```mermaid
xychart-beta
    title "heshengtao/ai-daw 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 27
    line [10, 11, 12, 14, 15, 17, 18, 19, 20, 22, 23, 24, 25, 26, 26]
```

2026-12-04 10 → 2027-01-02 26（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `53a77a586766` · [字段定义](../../DATASET.md)*
