# morriszdweck/liquid-agent

⭐ 47 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/morriszdweck/liquid-agent) · 个人维护

**macOS/Linux 本地运行的私人 AI 代理，完全离线执行**

在 Mac/Linux 本机运行 LFM3 1.7B 与 LFM3 Omni 2B 模型的代理应用，通过浏览器界面提供聊天、语音对话（含摄像头画面）、文件读写、命令执行、网页搜索与截图等能力。内置三级安全模式，其中 Approve for Me 由 Auto 150M 分类器自动批准安全操作；项目绑定文件夹配合 sandbox-exec/bubblewrap 沙箱限制文件访问范围。支持从 Hugging Face 加载自有 GGUF 模型，提供 Apple silicon/Intel 安装包与 Linux 安装脚本，数据全部留在本机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LFM3 Omni 2B 单模型完成听、说、看的一体化语音交互
- Auto 150M 分类器自动批准安全操作的安全模式
- 项目文件夹绑定与 sandbox-exec/bubblewrap 沙箱执行
- 支持从 Hugging Face 链接加载自定义 GGUF 模型

## 适用场景

- 在本地离线与 AI 对话并让它操作电脑上的文件和应用
- 通过语音+摄像头与模型实时交流，可随时打断
- 把代理限制在指定项目文件夹内安全地执行任务
- 用手机通过加密隧道远程控制家里电脑上的代理

## 场景标签

`AI 助手` `语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L3: A private AI agent for your Mac or Linux computer that runs **LFM3 1.7B** and **LFM3 Omni 2B** entirely on your comp
> L10: - **Three safety modes**: *Ask for Approval*, *Approve for Me* and *Full Auto*. Approve for Me needs the Auto 150M 
> L90: - `server/agent.js` runs the agent loop. LFM3 writes tool calls in its native format; `server/toolparser.js` reads 

## 星数曲线

```mermaid
xychart-beta
    title "morriszdweck/liquid-agent 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-02", "2026-12-05", "2026-12-13", "2026-12-17", "2026-12-21"]
    y-axis "stars" 41 --> 48
    line [42, 43, 44, 45, 46, 47, 47]
```

2026-11-22 42 → 2026-12-21 47（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e094e300c88e` · [字段定义](../../DATASET.md)*
