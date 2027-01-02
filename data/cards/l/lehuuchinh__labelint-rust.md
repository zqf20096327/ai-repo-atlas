# lehuuchinh/labelint-rust

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/lehuuchinh/labelint-rust) · [官网](https://crates.io/crates/labelint) · 个人维护

**CV 数据集的 Rust 静态检查器：找坏标注与切分泄漏**

用 Rust 编写的计算机视觉数据集检查工具，覆盖 YOLO、COCO、Pascal VOC 检测格式、CVAT/Label Studio/LabelMe 导出、语义分割掩码、MOT 跟踪视频和类文件夹/CSV 分类数据集。检查项包括丢弃的标签、越界框、重复/冲突框、无效掩码、缺失文件、track id 跳变及 train/val 泄漏（--deep 用感知哈希加像素比对）。单二进制、无需 Python/GPU，输出规则名、file:line、JSON 报告与 CI 退出码；另有 convert 格式转换、fix 自动修复和 MCP server 供编码 agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 YOLO/COCO/Pascal VOC/MOT/分割掩码/分类文件夹等多格式检查
- --deep 用感知哈希与像素比对检测 train/val 近重复泄漏
- fix 命令对四类规则给出可审查的最小修改（含 unified diff 输出）
- 提供 MCP server，可由 Claude Code/Cursor 等编码 agent 调用

## 适用场景

- 训练前审计目标检测数据集的标签质量
- 排查 train/val 切分中因视频帧或增强副本造成的泄漏
- 在 CI/GitHub Actions 中对数据集做回归检查
- 在检测/分割/姿态格式之间转换数据集

## 场景标签

 · 领域:机器学习工具/数据质量

## 证据(README 行号)

> L5: **A fast linter for computer-vision datasets.** labelint checks YOLO, COCO and
> L26: It is a single binary with no Python, no GPU and no setup. It works like

## 星数曲线

```mermaid
xychart-beta
    title "lehuuchinh/labelint-rust 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-14", "2026-12-16", "2027-01-02"]
    y-axis "stars" 7 --> 14
    line [8, 9, 10, 13, 13]
```

2026-12-09 8 → 2027-01-02 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f690dcba722f` · [字段定义](../../DATASET.md)*
