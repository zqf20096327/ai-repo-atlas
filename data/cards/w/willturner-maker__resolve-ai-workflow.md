# willturner-maker/resolve-ai-workflow

⭐ 48 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/willturner-maker/resolve-ai-workflow) · 个人维护

**把本地 LLM 接入 DaVinci Resolve 的脚本化后期工作站安装方案**

以脚本形式打包的一套后期制作工作站配置：install.sh 与 start/stop 启动器在单台 Apple Silicon Mac 上组装本地 LLM 引擎、OpenCode agent、三个 Resolve MCP 服务器、无头 Blender 标题渲染管线与可观测性仪表盘。编辑路径不依赖云端与 API key，数据默认不出本机（可选 Brave 搜索除外）。要求 Resolve Studio（外部脚本权限）、≥48GB 统一内存，模型需一次性下载数十 GB。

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

- install.sh 一键安装并注册三个 Resolve MCP 服务器（合计 74 个工具）
- OpenCode 通过 MCP 操作 Resolve 时间线，带 dry-run/confirm-token 与 ffprobe 回读校验
- Splash 本地引擎提供 OpenAI 与 Anthropic 兼容 API，支持持久前缀缓存与 KV 管理
- 可选组件：Brave 搜索 MCP、Draw Things 本地图像生成、whisper.cpp 转录、视觉检测扩展

## 适用场景

- 在一台 Mac 上搭建不联网的 AI 辅助视频后期工作流
- 让 agent 读取时间线、规划剪辑并通过 MCP 执行与验证
- 本地生成 3D 标题与图像素材后导入 Resolve 作为序列片段

## 场景标签

`工作流自动化` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L11: A complete, scripted post-production workstation: **OpenCode driven by a
> L84: bash install.sh            # everything below, wired into OpenCode

## 星数曲线

```mermaid
xychart-beta
    title "willturner-maker/resolve-ai-workflow 星数(近 7 点)"
    x-axis ["2026-12-10", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 37 --> 49
    line [38, 40, 45, 46, 47, 48, 48]
```

2026-12-10 38 → 2026-12-27 48（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `6274e3b7ef29` · [字段定义](../../DATASET.md)*
