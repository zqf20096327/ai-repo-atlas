# saltysalrua/Novelai-harness

⭐ 25 · Dart · MIT · 推送 2026-12-23 · [GitHub](https://github.com/saltysalrua/Novelai-harness) · 个人维护 · 中文 README

**给 NovelAI 用户的第三方跨平台客户端与 AI 对话工作台**

基于 Flutter 的非官方 NovelAI 跨平台客户端，覆盖 Windows/macOS/Linux/Android，提供 V5/V4.5/V4/V3 生图、局部重绘、精准参考与多角色定位。AI 对话部分支持 OpenAI/Anthropic/Gemini 多协议接入，AI 可调用工作台工具完成参数调整、生图与词库检索；另支持 SKILL.md 技能包与 MCP 服务扩展。需自备 NovelAI 账号，Anlas 与外部 API 费用由用户承担，API 密钥仅存本地。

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

- NovelAI Diffusion V5/V4.5/V4/V3 协议适配，含局部重绘与多角色定位
- AI 对话调用工作台工具：调参、生图、检索词库，支持权限预设与批量编排
- 内置 Danbooru 离线词库、SD/NAI 语法互转与 T5/Qwen Token 计数
- 支持 SKILL.md 技能包导入与 HTTP/Stdio MCP 服务接入

## 适用场景

- 在桌面与移动端管理 NovelAI 生图与参数
- 通过对话让 AI 直接操作画板、生图和标签词库
- 连接本地 ComfyUI 下发参数出图
- 用端到端加密云同步在多设备同步提示词预设

## 场景标签

`图像生成` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: 基于 Flutter 的 NovelAI 第三方跨平台客户端与 AI 对话工作台，支持 Windows、macOS、Linux 和 Android。
> L28: - **NovelAI 协议适配**：支持 NovelAI Diffusion V5 / V4.5 / V4 / V3 及 Furry 系列模型，提供 2D 分辨率画板、采样器与调度器配置、单并发排队和 429 重试。
> L34: - **多协议 LLM 接入**：支持 OpenAI Chat / Responses、Anthropic Messages 和 Google Gemini Interactions 接口，支持流式输出、思考强度切换、多模态看图、

## 星数曲线

```mermaid
xychart-beta
    title "saltysalrua/Novelai-harness 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-12", "2026-12-19", "2026-12-25"]
    y-axis "stars" 23 --> 26
    line [25, 24, 25, 25]
```

2026-11-27 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c6d42e044346` · [字段定义](../../DATASET.md)*
