# bradsec/ComfyUI_StringEssentials

⭐ 38 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/bradsec/ComfyUI_StringEssentials) · 个人维护

**ComfyUI 字符串处理节点集：清洗与变换提示词和 LLM 输出文本**

一组 ComfyUI 自定义节点，提供 6 个节点：多行文本框、字符串剔除、多重替换、条件追加、包含检测与预览。支持大小写/整词匹配、保留标点与特殊语法、可选正则、最长优先替换排序、多关键词条件分支（如按提示词关键词加载 LoRA）。通过 V3 API 或 V1 NODE_CLASS_MAPPINGS 注册，无额外 Python 依赖。安装方式为 ComfyUI Manager 或 git clone 到 custom_nodes 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个字符串节点：textbox/strip/multi replace/conditional append/contains any/preview
- 支持大小写与整词匹配、正则替换、保留标点与括号等特殊语法
- Contains Any 节点返回布尔值与首个命中子串，用于条件工作流
- 无额外 Python 依赖，兼容 ComfyUI V3/V1 两套注册 API

## 适用场景

- 清理或改写 LLM 生成的提示词文本
- 确保提示词中包含特定关键词且不重复
- 根据提示词关键词触发条件分支（如加载特定 LoRA）

## 场景标签

 · 领域:AI 图像工作流工具插件/文本处理

## 证据(README 行号)

> L1: # String Essentials - Custom nodes for ComfyUI
> L3: Simple string manipulation nodes for ComfyUI (strip/remove text strings, search and replace text strings, preview mo

## 星数曲线

```mermaid
xychart-beta
    title "bradsec/ComfyUI_StringEssentials 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-09", "2027-01-02"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-03 37 → 2027-01-02 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `35eab409e3fc` · [字段定义](../../DATASET.md)*
