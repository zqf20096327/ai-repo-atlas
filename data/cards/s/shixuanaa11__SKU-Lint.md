# shixuanaa11/SKU-Lint

⭐ 3 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/shixuanaa11/SKU-Lint) · [官网](https://sku-lint.vercel.app) · 个人维护 · 中文 README

**跨境电商卖家/团队：本地检测商品图平台合规并写AI披露元数据**



## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令检测 5 个平台规则集（纯白背景、85% 主体占比、安全边距等）
- 浏览器 WASM 本地运行 MediaPipe face/hand 检测与 mobilenet 语义去重，不上传图片
- 无损向 JPEG/PNG 写入 Amazon XMP 与 IPTC DigitalSourceType AI 披露元数据
- 提供 CLI 与 MCP Server，可接入 CI/CD 与 AI agent 工作流

## 适用场景

- 上架前批量检查 SKU 图片是否符合 Amazon/GMC 等平台规范
- 为 AI 生成的商品图写入合规的 AI 披露元数据
- 对比实拍图与 AI 渲染图的色彩/结构漂移
- 在 CI 流水线中自动化图片合规门禁

## 场景标签

`图像视频处理` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Pre-flight compliance linter, auto-fixer, and AI drift auditor for e-commerce product images — local-first, open-s
> L45: ### 2. On-Device MediaPipe ML Inspection (`L1.5 · Browser WASM`)
> L82: |**L1 · Pixel & Format Engine**|Browser / Node (`@skulint/core`)|**Gradient-aware border flood-fill** traces connec

## 星数曲线

```mermaid
xychart-beta
    title "shixuanaa11/SKU-Lint 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-06 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `fb96175892a0` · [字段定义](../../DATASET.md)*
