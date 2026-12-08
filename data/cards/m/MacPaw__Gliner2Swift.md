# MacPaw/Gliner2Swift

⭐ 43 · Swift · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/MacPaw/Gliner2Swift) · 组织维护

**为 Swift/iOS 开发者提供的 GLiNER2 信息抽取 Swift/MLX 实现**

GLiNER2 框架的 Swift/MLX 移植，将 Python 版信息抽取能力带到 Apple 平台：通过一个 API 支持 GLiNER2（span）与 GLiNER2.5（boundary）两类检查点，覆盖实体识别、文本分类、结构化 JSON 抽取、关系抽取与长文档分块抽取。模型权重从 HuggingFace 自动下载或本地加载，支持 LoRA 适配器加载时合并、int8 编码器量化（约省 40% 内存），基于 MLX 运行于 Metal GPU。当前为推理全对齐状态，训练循环与部分 v1 变体尚未实现。需要 macOS 14+/iOS 17+ 与 Apple 芯片。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 API 支持 span 与 boundary 两类架构，按 checkpoint config 自动选择
- 支持 LoRA 适配器加载时合并，结果与 Python 实现数值一致
- int8 编码器量化约减少 40% 内存
- 经 70/69/70 个用例与 gliner2 2.0.0 做预测对齐测试

## 适用场景

- 在 iOS/macOS 应用中离线做命名实体识别
- 按 JSON schema 从文本抽取结构化字段
- 在 Apple Silicon 上做文本分类与关系抽取
- 加载 Python 侧训练的 LoRA 适配器在本地推理

## 场景标签

 · 领域:自然语言处理/信息抽取

## 证据(README 行号)

> L11: Swift/MLX implementation of GLiNER2 - a unified schema-based information extraction framework.
> L17: - GLiNER2 (span) and GLiNER2.5 (boundary) checkpoints behind one API, with the
> L26: - Native Apple Silicon support via MLX (Metal GPU)

## 星数曲线

```mermaid
xychart-beta
    title "MacPaw/Gliner2Swift 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-11-08 43 → 2026-12-08 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `af238a9bbf92` · [字段定义](../../DATASET.md)*
