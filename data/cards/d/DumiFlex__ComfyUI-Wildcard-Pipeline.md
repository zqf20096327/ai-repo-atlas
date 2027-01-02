# DumiFlex/ComfyUI-Wildcard-Pipeline

⭐ 17 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline) · [官网](https://wp.dumiflex.dev) · 组织维护

**ComfyUI 智能通配符与提示词库扩展，批量生图可控组合**

作为 ComfyUI 自定义节点集运行，核心是模块化提示词管理：加权通配符、规则约束互斥组合、依赖前序选择的派生值，经 WP Context 收集、WP Prompt Assembler 填充模板后送入常规文本编码器。附带可视化提示词库（模块/捆绑/模板）、多种子 Test Runner、库健康检查、Dynamic Prompts 等格式的通配符包导入，以及 WP Image Filter 选图续采样、WP Label Grid 标注网格、滑杆/开关画布控件。需 ComfyUI ≥0.11、Python ≥3.10；核心功能无需账号或语言模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则约束的通配符组合：控制哪些选项可同时出现
- WP Image Filter 暂停批次人工选图，将选中图像及匹配 latents/conditioning 传入下一段采样
- 可视化模块/捆绑库，支持导入 Dynamic Prompts、PPP、Impact Pack、Umi AI 通配符包
- 五个内置模板工作流，含批次 XY 对比与选图精修

## 适用场景

- 固定主体或风格，批量扫场景/光照/机位生成受控变体
- 批量出图后人工挑选，只对选中的图做放大精修
- 把已有 TXT/YAML/JSON 通配符包迁移进可视化库管理
- 生成故事板、写真集等成组序列图像

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Intelligent wildcards, a visual prompt library, and workflow automation — all inside ComfyUI.
> L19: Wildcard Pipeline gives you variety without giving up control. Build prompts that
> L172: **Modules choose values → WP Context collects them → WP Prompt Assembler fills the template.**
> L187: Wildcard Pipeline also includes a set of customizable tools for building better ComfyUI workflows. You can connect

## 星数曲线

```mermaid
xychart-beta
    title "DumiFlex/ComfyUI-Wildcard-Pipeline 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-12-03 15 → 2027-01-02 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `730eeb808217` · [字段定义](../../DATASET.md)*
