# renarchi/Re-SISR

⭐ 32 · JavaScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/renarchi/Re-SISR) · [官网](https://renarchi.github.io/Re-SISR/) · 个人维护

**面向动漫/图像放大的超分辨率模型集合**

renarchi 训练的一组超分辨率模型仓库，收录 4 个模型：marina（开发中，988 参数 GLSL 着色器）、Adore、Fallin（Soft/Strong 变体，标记为 legacy）、Alchemy，覆盖 2× 与 4× 放大，分别面向动漫实时放大、通用放大与压缩伪影去除。权重以 ONNX、GLSL、PTH 格式随 Release 发布，附各模型说明。许可按发布时间分为 CC BY-NC-SA 4.0 与 CC BY 4.0 两档，另有商业授权说明文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 个模型，覆盖 2×/4× 放大，格式含 ONNX/GLSL/PTH
- marina 为 988 参数的实时动漫放大着色器
- 权重随 Release 提供，附模型专属说明

## 适用场景

- 动漫视频/图片的实时 2× 放大
- 通用图像放大并去除压缩伪影
- 着色器环境（GLSL）下使用轻量放大模型

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L7: Super-resolution models trained by renarchi.
> L11: ## Models

## 星数曲线

```mermaid
xychart-beta
    title "renarchi/Re-SISR 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-22", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 32]
```

2026-12-03 32 → 2027-01-02 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ed025a5634ef` · [字段定义](../../DATASET.md)*
