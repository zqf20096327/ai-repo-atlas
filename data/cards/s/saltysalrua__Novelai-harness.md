# saltysalrua/Novelai-harness

⭐ 26 · Dart · MIT · 推送 2026-12-30 · [GitHub](https://github.com/saltysalrua/Novelai-harness) · 个人维护 · 中文 README

**面向 NovelAI 用户的第三方跨平台生图与 AI 对话客户端**

基于 Flutter 构建的 NovelAI 非官方第三方客户端，覆盖 Windows/macOS/Linux/Android。功能包括：V5/V4.5/V4/V3 系列生图协议适配、精准参考与局部重绘、多角色定位、Anlas 计费提示；多协议 LLM 对话（OpenAI/Anthropic/Gemini 接口）及工作台工具调用；Danbooru 离线词库与标签语法编辑；PNG 元数据回填与水印；可选 Cloudflare Workers 云同步。使用需自备 NovelAI 账号，API 费用用户自理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 NovelAI Diffusion V5/V4.5/V4/V3 及 Furry 系列模型
- AI 对话可调用工作台工具（调参、生图、词库管理等），支持 MCP 与 SKILL.md 扩展
- 内置 Danbooru 离线词库、SD/NAI 语法互转与 Token 计数
- 提供各平台预构建产物，附 SHA256 校验与 Artifact Attestations 溯源

## 适用场景

- 在桌面或移动端调用 NovelAI 生成图片并管理参数与画板
- 通过对话让 AI 调整生图参数并执行重绘等操作
- 离线补全 Danbooru 标签并做提示词语法编辑

## 场景标签

`图像生成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: 基于 Flutter 的 NovelAI 第三方跨平台客户端与 AI 对话工作台，支持 Windows、macOS、Linux 和 Android。
> L28: - **NovelAI 协议适配**：支持 NovelAI Diffusion V5 / V4.5 / V4 / V3 及 Furry 系列模型，提供 2D 分辨率画板、采样器与调度器配置、单并发排队和 429 重试。
> L34: - **多协议 LLM 接入**：支持 OpenAI Chat / Responses、Anthropic Messages 和 Google Gemini Interactions 接口，支持流式输出、思考强度切换、多模态看图、

## 星数曲线

```mermaid
xychart-beta
    title "saltysalrua/Novelai-harness 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-12", "2026-12-19", "2026-12-31"]
    y-axis "stars" 23 --> 27
    line [25, 24, 25, 26]
```

2026-12-01 25 → 2026-12-31 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2dce580261be` · [字段定义](../../DATASET.md)*
