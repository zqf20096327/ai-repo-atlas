# HaoyueQin/dsh-better-reasoning-effort

⭐ 75 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/HaoyueQin/dsh-better-reasoning-effort) · [官网](https://awesome-dsh-plugin.com/p/HaoyueQin/dsh-better-reasoning-effort) · 个人维护

**为 DeepSeek Harness 第三方模型补回推理力度与输入模态编辑的插件**

DeepSeek Harness 的 web 插件：官方 Models 页编辑器对第三方模型隐藏 reasoningEfforts 与 input 声明，本插件在该页模型卡片内注入编辑块，并内置 65 条/15 厂商知识库、线协议推断与同源 /models 探测做一键 Auto-adapt，建议带置信度标签。另在 composer 模型菜单替换为 effort 滑杆、提供每模型默认力度。注入依赖官方页 DOM，官方升级会暂停注入；headers 凭据在设置文档中不脱敏。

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

- 官方 Models 页卡片内编辑 reasoning effort / 输入模态，Save 提交、Cancel 回滚
- 知识库（65 条/15 厂商）+ 协议推断 + /models 探测的一键 Auto-adapt，按置信度标注
- composer 模型菜单内的 effort 滑杆与每模型默认力度
- bilingual 界面，防御式注入不破坏官方页

## 适用场景

- 给接入的第三方模型补上思考等级选择器
- 让手动声明的模型开启图像输入而非默认 text-only
- 免去手写 settings.yaml 配置块

## 场景标签

 · 领域:LLM 基础设施/模型配置工具

## 证据(README 行号)

> L13: Reasoning-effort **and input-modality** editing for **third-party models** in DeepSeek Harness, edited right inside
> L21: The `llm-pi-ai` adapter natively supports per-model `reasoningEfforts` and `input` declarations, but the official M

## 星数曲线

```mermaid
xychart-beta
    title "HaoyueQin/dsh-better-reasoning-effort 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 68 --> 76
    line [69, 70, 71, 72, 73, 74, 75, 74, 75, 75]
```

2026-11-24 69 → 2026-12-23 75（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `24bbf24867f5` · [字段定义](../../DATASET.md)*
