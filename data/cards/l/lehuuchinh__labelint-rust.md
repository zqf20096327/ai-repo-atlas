# lehuuchinh/labelint-rust

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/lehuuchinh/labelint-rust) · [官网](https://crates.io/crates/labelint) · 个人维护

**给 CV 数据集做质检的 Rust linter：查坏标签与泄露**

单二进制的计算机视觉数据集检查工具，覆盖 YOLO、COCO、Pascal VOC 检测数据集与类目录分类数据集：检查被训练器丢弃的标签、越界框、重复/冲突框、缺失文件、train/val 泄露（--deep 用感知哈希比对八向翻转后像素确认）。提供 lint/convert/fix/split 子命令、JSON 与 HTML 报告、GitHub Actions 注解与 CI 退出码，并内置 MCP server 供编码 agent 调用。无需 Python、GPU 或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 YOLO/COCO/Pascal VOC/类目录四种格式的读取与互转
- --deep 用感知哈希跨划分检测近重复图像（split-leakage）
- 提供 MCP server 供 Claude Code 等编码 agent 调用 lint 与修复工具
- 可读取模型预测并与标签比对，报告 unlabeled-object 等三类分歧

## 适用场景

- 训练前检查目标检测数据集的坏标签与格式问题
- 排查 train/val 划分间的图像泄露导致的指标虚高
- 在 CI 中对数据集做回归检查（JSON 报告与退出码）
- 让编码 agent 通过 MCP 查看、解释并修复标注问题

## 场景标签

 · 领域:机器学习/数据质量工具

## 证据(README 行号)

> L3: **A fast linter for computer-vision datasets.** labelint checks YOLO, COCO and
> L17: It is a single binary with no Python, no GPU and no setup. It works like
> L170: Model Context Protocol server with tools to

## 星数曲线

```mermaid
xychart-beta
    title "lehuuchinh/labelint-rust 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-19"]
    y-axis "stars" 7 --> 14
    line [8, 9, 10, 13, 13]
```

2026-12-09 8 → 2026-12-19 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `0f0bb954467b` · [字段定义](../../DATASET.md)*
