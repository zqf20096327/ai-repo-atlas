# willturner-maker/resolve-ai-workflow

⭐ 51 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**本地 LLM 驱动 DaVinci Resolve 剪辑的工作站安装与启动脚本**

一套在 Apple Silicon Mac 上部署后期制作工作站的脚本集合：本地 LLM 引擎经 OpenCode agent 通过三个 Resolve MCP 服务器操作 DaVinci Resolve Studio，另有 Blender 无头渲染字幕/标题、实时仪表盘观测、可选 Brave Search 联网检索与安全层。README 给出 install.sh 与 start.sh 两条命令完成安装与启动，列出内存、Resolve Studio 版本、Homebrew/Python/Node 等前置条件。依赖 Resolve Studio 21.1+（外部脚本功能），免费版路径受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个 Resolve MCP 服务器合计 74 个工具，含 dry-run/confirm-token 防护
- 本地模型与 agent 全程不出机，编辑路径无需 API key
- 每次渲染经 ffprobe 探针校验帧数/编码/时长
- 可选视觉模块：YuNet/SFace 人脸检测与 MediaPipe 关键点

## 适用场景

- 在本地 Mac 上让 agent 读取时间线并执行剪辑、标记、渲染
- Blender 无头生成 3D 标题并导入 Resolve
- 本地 whisper 转录并写入字幕轨
- 用仪表盘与 macmon 观测本地引擎内存与缓存状态

## 场景标签

`语音识别` `人脸识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L29: |**Splash 1.9.3** (incoai/tap, brew)|Local LLM engine — daily default (trial from 2026-12-30) **Mistral 5 Nano UD-Q
> L31: |**Community `davinci-resolve` MCP** (samuelgursky/davinci-resolve-mcp, pinned 11.19.0)|The hands: 37 action-dispat

## 星数曲线

```mermaid
xychart-beta
    title "willturner-maker/resolve-ai-workflow 星数(近 9 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 37 --> 51
    line [38, 40, 45, 46, 47, 48, 49, 50, 50]
```

2026-12-10 38 → 2027-01-02 50（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 low · 依据 README sha `547c90654629` · [字段定义](../../DATASET.md)*
