# HaoyueQin/dsh-better-reasoning-effort

⭐ 76 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/HaoyueQin/dsh-better-reasoning-effort) · [官网](https://awesome-dsh-plugin.com/p/HaoyueQin/dsh-better-reasoning-effort) · 个人维护 · 中文 README

**为 DeepSeek Harness 第三方模型配置推理等级与输入类型**

DeepSeek Harness 的插件：第三方模型默认缺少思考等级选择器，且手写声明需逐条查厂商文档。本插件内置覆盖 15 家厂商 108 条目的模型知识库，结合线协议推断与同源 /models 探测，通过官方 Models 页控件一键写入各模型的推理等级与输入类型（Auto-adapt），并在官方模型菜单内提供 effort 滑杆与按模型默认等级。依赖官方页面 DOM 注入，官方升级可能导致注入暂停。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 108 条目 / 15 厂商知识库 + 协议推断，建议值标注置信度
- Auto-adapt 通过官方 Models 页控件写入，随卡片 Save 提交
- Composer 内 reasoning-effort 滑杆与按模型默认等级
- 中英双语界面

## 适用场景

- 为接入 DeepSeek Harness 的第三方模型补全思考等级声明
- 为支持视觉的模型勾选 Image 输入类型
- 在模型菜单里快速切换各会话的推理强度

## 场景标签

 · 领域:LLM 基础设施/工具插件

## 证据(README 行号)

> L13: Reasoning levels **and input types** for **third-party models** in DeepSeek Harness, entered into the official Mode
> L21: The `llm-pi-ai` adapter takes per-model `reasoningEfforts` and `input` declarations, but nothing tells you what a t

## 星数曲线

```mermaid
xychart-beta
    title "HaoyueQin/dsh-better-reasoning-effort 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 70 --> 77
    line [71, 72, 73, 74, 75, 74, 75, 76, 76]
```

2026-12-04 71 → 2027-01-02 76（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `750360787417` · [字段定义](../../DATASET.md)*
