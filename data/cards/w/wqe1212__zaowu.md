# wqe1212/zaowu

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/wqe1212/zaowu) · 个人维护 · 中文 README

**给创作者的本地桌面多智能体工作流工作室，明文 SOP 驱动图文视频生产**

基于 Electron 的本地优先桌面应用，把图像与视频创作流程写成可读可改的 .sop.json 文件，内置 8 套开源工作流模板（短剧、电商、公益等）。三大工作区：Agent 对话调度、专家画布（含 requiresReview 审核与 reject 驳回返工边）、无限画布/3D 导演台。BYOK 设计，支持多协议模型接入与本地 Ollama，依赖本机 FFmpeg 合成 1080P 成片。当前仅提供 Windows x64 安装包，未购买 EV 代码签名证书。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 工作流以明文 .sop.json 存放，可对话生成、界面直改与版本管理
- 人工审校打回闭环：requiresReview 卡点与 reject 驳回边
- 多协议模型中心：OpenAI/Anthropic/Gemini/DashScope 兼容接口与本地 Ollama
- 内置 FFmpeg 与无头 Chromium 渲染，纯文本驱动直出 1080P 成片

## 适用场景

- 短剧、电商投流素材的品牌短片批量生产
- 团队内按 SOP 表单分工出片并共享工作流
- 接入本地 Ollama 在无云端算力环境跑工作流

## 场景标签

`多智能体` `工作流自动化` `视频生成` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L4: *Desktop multi-agent studio for image and video creation, with plain-text workflow files and human review loops.*
> L29: **造物（ZaoWu）反其道而行之。** 这是一款完全本地桌面化、开源白盒的**多智能体内容创作与 SOP 自动化工作台**，围绕一条不可动摇的第一性原理构建（详见 《产品哲学与理念》 与 《品牌定位与首要产品哲学宪章》）：
> L93: - **多协议模型中心（Model Hub）**：原生兼容 `OpenAI Chat`、`OpenAI Responses`、`Anthropic Messages`、`Google Gemini`、阿里云百炼 `DashScop

## 星数曲线

```mermaid
xychart-beta
    title "wqe1212/zaowu 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-09 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `8c85c142ba00` · [字段定义](../../DATASET.md)*
