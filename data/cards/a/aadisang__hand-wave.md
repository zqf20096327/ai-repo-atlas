# aadisang/hand-wave

⭐ 23 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/aadisang/hand-wave) · [官网](https://handwave.sh) · 个人维护

**把手语拼打识别为语音的智能眼镜移动应用**

手语（ASL 手指拼打）识别系统，含 Web 与 iOS 客户端和一个 Python 推理服务。模型从 GitHub Releases 下载并校验 SHA-256 后使用，后端部署在 Modal 上；仓库引用多项手指拼打识别研究与 FSBoard 数据集。安装需 pnpm、Node 22+、Python 3.11/3.12、uv 与 moon，合并 main 后自动发布 TestFlight 与网站。README 未说明服务端收费或许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Web 与 iOS 客户端配合 Python 推理服务
- 模型经下载脚本获取并做 SHA-256 校验
- 后端运行于 Modal，开发时自动隔离启动
- 引用 MiCT-RANet 等手指拼打识别研究与 FSBoard 数据集

## 适用场景

- 让听障用户通过手语拼打生成语音
- 在 iOS 或网页端体验手语识别

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: Sign recognition for web and iOS, backed by a small Python inference service.
> L38: - Questure Tracker

## 星数曲线

```mermaid
xychart-beta
    title "aadisang/hand-wave 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-23 23 → 2026-12-22 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `b6eb5d5748e0` · [字段定义](../../DATASET.md)*
