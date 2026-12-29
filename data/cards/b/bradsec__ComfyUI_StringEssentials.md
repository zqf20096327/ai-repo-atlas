# bradsec/ComfyUI_StringEssentials

⭐ 38 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bradsec/ComfyUI_StringEssentials) · 个人维护

**ComfyUI 字符串处理自定义节点集，用于修改提示词与 LLM 输出文本**

为 ComfyUI 提供六个字符串操作节点：多行文本框、删除字符串、多组替换、条件追加、包含判断与预览。支持大小写敏感开关、全词匹配、正则替换、保留标点等选项，可用于清理 LLM 输出（如 Ollama、Claude.ai、ChatGPT 生成的提示词或图像描述）或按关键词触发条件分支（如按提示词加载 LoRA）。无额外 Python 依赖，通过 ComfyUI Manager 或 git clone 到 custom_nodes 目录安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个字符串节点：textbox/strip/multi replace/conditional append/contains any/preview
- 支持正则匹配、大小写与全词匹配开关、保留标点与特殊语法
- Contains Any 节点输出布尔与首个匹配串，可驱动条件工作流
- 无额外 Python 依赖，兼容 V3 API 注册并回退 V1

## 适用场景

- 清理或改写 LLM 生成的提示词文本
- 根据提示词关键词条件加载特定 LoRA
- 确保提示词中包含特定关键词且不重复追加

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: Simple string manipulation nodes for ComfyUI (strip/remove text strings, search and replace text strings, preview mo
> L108: ### ComfyUI Manager (recommended)

## 星数曲线

```mermaid
xychart-beta
    title "bradsec/ComfyUI_StringEssentials 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-09", "2026-12-29"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-11-30 37 → 2026-12-29 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `7cdd7ef9d478` · [字段定义](../../DATASET.md)*
