# Ararararararaki/TK-Prompt-Canvas

⭐ 3 · HTML · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Ararararararaki/TK-Prompt-Canvas) · [官网](https://github.com/Ararararararaki/TK-Prompt-Canvas/releases/latest) · 个人维护 · 中文 README

**Windows AI 绘图提示词工作台：图生提示词并接 ComfyUI 生图**

面向 Windows 桌面端的提示词工作流工具：用 WD14 对参考图打标，经视觉 LLM 精修为自然语言或 Danbooru 标签，再把提示词提交给本地 ComfyUI 生图。核心机制包括拼图工作台与节点连线画布、角色/服装/动作卡复用与批量换角、场景排版与 MOSS Layout 编译、提示词历史与生图参数复用。便携版内置 Python 运行时与 CPU 推理依赖，无需另装 Node.js 或 Python；WD14 模型、视觉 LLM 连接与 ComfyUI 需在软件内自行配置。源码构建需 Node.js 22+ 与独立 Python 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WD14 CPU 本地预打标 + 视觉 LLM（OpenAI 兼容 API 直连或本地桥接）精修提示词
- 角色卡/服装/动作卡复用，支持多人批量换角
- 画布框选与视觉 LLM 细分框编译官方 MOSS Layout
- 内置受控 Agent/MCP 接口，默认待审模式，操作可撤销

## 适用场景

- 从参考图反推提示词并与历史版本对比
- 保留构图与服装，批量替换画面中的角色
- 在画布上排布人物位置后导出 MOSS Layout 生成
- 用中文联想搜索 Danbooru 标签并浏览多源画廊

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: **TK Prompt Canvas** 是 Windows 上的开源 AI 绘图提示词工作台。用 WD14 给参考图打标，让视觉大模型精修成自然语言或 Danbooru 标签，再把提示词发给 ComfyUI 生图。可以换角色、复用
> L67: - 可选用本机 CPU WD14 预打标，再交由视觉 LLM（支持 OpenAI 兼容 API 直连或本地桥接）生成独立文生图描述；支持自定义本机 `SKILL.md` 扩写规则。
> L68: - 在工作台点「生图」直接提交给本地 ComfyUI。可预览采样进度、切换原图与生成图，也可导入 API 格式工作流 JSON。

## 星数曲线

```mermaid
xychart-beta
    title "Ararararararaki/TK-Prompt-Canvas 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9c38824abb60` · [字段定义](../../DATASET.md)*
