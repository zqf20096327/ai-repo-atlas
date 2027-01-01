# jianghubujian/ComfyUI-Anima-Translator

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/jianghubujian/ComfyUI-Anima-Translator) · 个人维护 · 中文 README

**ComfyUI 中文→Danbooru 标签离线翻译节点**

面向 Anima 模型的 ComfyUI 自定义节点：把中文画面描述翻译为 Danbooru 标签（正面+负面），先查 65,308 条本地词典，未识别残片在开启 use_llm 后交给工作流已有的 CLIP（如 Qwen3-0.6B）补译，不额外下载模型。附带 LoRA 触发词面板（读取 .safetensors 元数据列出触发词与训练标签）和 14 节点示例工作流。零第三方依赖，纯离线；词库穷举匹配，未收录表达需依赖补译或列入报告。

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

- 65,308 条离线词典 / 18 分类，零第三方依赖
- 未识别残片复用工作流 CLIP 大模型补译，不额外下载模型
- 读取 .safetensors 元数据提取 LoRA 触发词与训练标签并一键插入
- 18+ 模式开关控制成人标签过滤

## 适用场景

- 在 ComfyUI 里用中文描述直接生成 Anima 风格提示词
- 为 LoRA 快速查找并插入触发词与训练标签
- 离线环境下做提示词翻译，不依赖在线翻译服务

## 场景标签

`提示工程` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L3: 面向 Anima 模型的提示词翻译节点：把中文画面描述翻成 Danbooru 标签（正面 + 负面），**纯离线**；先查本地词典，翻不出来的残片再交给工作流里的 CLIP 大模型（如 Qwen3-0.6B）补译。附带 LoRA 触
> L37: |`Anima 提示词翻译器`|输入中文 → 输出 `positive` / `negative` / `report` 三段文本；底部按钮可选 LoRA、提取触发词|

## 星数曲线

```mermaid
xychart-beta
    title "jianghubujian/ComfyUI-Anima-Translator 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-16 10 → 2027-01-01 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c388bff53cdb` · [字段定义](../../DATASET.md)*
