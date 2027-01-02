# SaltyFishClub/SaltToast

⭐ 26 · Dart · MIT · 推送 2026-12-31 · [GitHub](https://github.com/SaltyFishClub/SaltToast) · 组织维护 · 中文 README

**NovelAI 第三方跨平台客户端与 AI 对话绘画工作台**

基于 Flutter 的 NovelAI 非官方客户端，支持 Windows/macOS/Linux/Android。图像侧适配 NovelAI Diffusion V5/V4.5/V4/V3 及 Furry 模型，提供精准参考、Vibe Transfer、多角色定位、局部重绘，并可经 PromptToolkit AI Bridge 连接本地 ComfyUI。对话侧接入 OpenAI/Anthropic/Gemini 接口，AI 可调用工作台工具（调参、生图、检索词库），支持 SKILL.md 技能包与 MCP 服务。使用需自备 NovelAI 账号，API 费用自理。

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

- NovelAI Diffusion V5/V4.5/V4/V3 协议适配与 Anlas 计费提示
- AI 对话中调用工作台工具：调整参数、生图重绘、管理词库
- 内置 Danbooru 离线词库与 SD/NAI 语法互转
- 支持 SKILL.md 技能包与 HTTP/Stdio MCP 服务接入

## 适用场景

- 在桌面与移动端调用 NovelAI 生成与重绘图片
- 通过对话让 AI 操作工作台完成生图流程
- 离线补全 Danbooru 标签并管理提示词组合

## 场景标签

`图像生成` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  基于 Flutter 的跨平台 NovelAI 客户端与 AI 对话绘画工作台，支持 Windows、macOS、Linux 和 Android。
> L36: - **多协议 LLM 接入**：支持 OpenAI Chat / Responses、Anthropic Messages 和 Google Gemini Interactions 接口，支持流式输出、思考强度切换、多模态看图、
> L37: - **工作台工具协同**：AI 可在对话中调用工作台能力，包括调整参数、生图与重绘、查看画板和批注、检索标签与管理词库，并支持按预设配置工具权限与批量编排。

## 星数曲线

```mermaid
xychart-beta
    title "SaltyFishClub/SaltToast 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 25 --> 27
    line [26, 26]
```

2027-01-01 26 → 2027-01-02 26（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `405073c5bb74` · [字段定义](../../DATASET.md)*
