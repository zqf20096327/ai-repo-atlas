# video-db/skills

⭐ 160 · MIT · 推送 2026-12-03 · [GitHub](https://github.com/video-db/skills) · [官网](https://docs.videodb.io) · 组织维护

**让 AI agent 用自然语言完成视频处理的服务端技能包**

video-db/skills 提供一组 SKILL.md 技能文件与 MCP 服务器配置，使 Claude、ChatGPT 及各类编码 agent 通过自然语言调用 VideoDB 的服务端视频能力：上传、转录、字幕翻译、搜索问答、剪辑裁切、时间线编辑、直播流处理与会议录制，结果以可播放流链接或下载形式返回。视频处理在 VideoDB 服务器端完成；本地文件上传、AI 生成、配音、沙箱计算需通过 Python SDK 在编码 agent 中执行。免费账户附带 $10 额度，SDK 运行需 Python 3.9+ 与 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 MCP 服务器提供 89 个工具（上传、转录、剪辑、直播、会议录制等）
- 六个技能覆盖搜索、剪辑、字幕、编辑、直播与 SDK 参考
- 支持 Claude/ChatGPT 一键接入，无需安装与 API key
- 隐私声明：插件本身不收集数据，视频处理在服务端完成

## 适用场景

- 粘贴 YouTube 链接让 agent 生成字幕、翻译与剪辑片段
- 为短视频平台生成竖版裁切与高光集锦
- 接入 RTSP 摄像头并在检测到人时触发 webhook
- 录制 Zoom/Meet/Teams 会议并检索内容

## 场景标签

`图像视频处理` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L12: VideoDB does the video work on its servers. The agent asks for it in plain language.
> L22: |**Any other MCP client** (Cursor, Claude Code, MCP Inspector, your own agent)|Connect `https://mcp.videodb.io/mcp`
> L118: Use the VideoDB connector tools when they are present. Load the skill that matches the job (the table above). With

## 星数曲线

```mermaid
xychart-beta
    title "video-db/skills 星数(近 17 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 137 --> 162
    line [140, 139, 140, 141, 143, 144, 147, 148, 150, 152, 153, 156, 157, 158, 159, 160, 160]
```

2026-11-02 140 → 2026-12-05 160（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `641e3be7d108` · [字段定义](../../DATASET.md)*
