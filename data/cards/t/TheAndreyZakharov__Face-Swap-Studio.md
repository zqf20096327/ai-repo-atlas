# TheAndreyZakharov/Face-Swap-Studio

⭐ 13 · Python · Apache-2.0 · 推送 2026-06-22 · [GitHub](https://github.com/TheAndreyZakharov/Face-Swap-Studio) · 个人维护

**macOS 本地人脸换脸模型对比测试桌面应用**

在单一本地界面中集成多个外部换脸模型（InSwapper、SimSwap、Ghost 系列等）与后处理工具（GFPGAN 人脸修复、Real-ESRGAN 放大），提供人脸检测、批量目标图选择、可视化人脸映射、模型选择对比、结果预览与导出归档。应用层由本项目提供，模型文件需另行获取；数据存于临时会话目录并在退出时删除。面向学习本地 AI 图像处理流程的学术与教育用途，附明确负责任使用声明。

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

- 集成 9 种换脸模型后端与 GFPGAN/Real-ESRGAN 后处理
- 可视化源脸到目标脸的逐脸映射与批量目标选择
- Apple Silicon 本地运行，临时数据随关闭自动清理
- 通过 GitHub Release 分发分片打包的 macOS 应用包

## 适用场景

- 在同一界面里对比测试多种换脸模型的输出效果
- 批量处理多张目标图并逐脸定义替换关系
- 学习模型集成、UI 设计与 macOS 打包流程

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L8: Face Swap Studio is a macOS application for testing and comparing several face-swap models in one local interface.
> L10: The project combines multiple external neural-network models, a face-detection pipeline, optional post-processing t
> L55: Face Swap Studio starts a local backend server and opens a dedicated macOS application window.

## 星数曲线

```mermaid
xychart-beta
    title "TheAndreyZakharov/Face-Swap-Studio 星数(近 3 点)"
    x-axis ["2026-12-07", "2026-12-18", "2026-12-26"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-07 12 → 2026-12-26 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `19616294bc2e` · [字段定义](../../DATASET.md)*
