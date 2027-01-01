# xXIlRizzoXx/adetailer-ultimate

⭐ 16 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/xXIlRizzoXx/adetailer-ultimate) · 个人维护

**Stable Diffusion WebUI 修复扩展：检测脸部/手部并进行局部重绘**

Bing-su/adetailer 的非官方分支，作为 AUTOMATIC1111、Forge、Forge Neo 与 reForge 的扩展运行：检测图片中的脸部、手部及其他部位，并对检测框进行局部重绘（inpainting）以增加细节。相对原版新增类别过滤器（仅重绘选定的检测类别）、命名预设与导入导出、重启后记忆各标签页设置、跨标签页复制粘贴、对已有图片或整个文件夹执行检测与重绘而不重新生成、每个类别独立的 prompt 块、以及独立 checkpoint/VAE/text encoder 配置。以 AGPL-3.0 发布，保留原作者署名，声明与原作者无从属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类别过滤器：多类检测器中仅重绘选定的类别，或排除选定类别
- 对已有图片或整个文件夹运行检测与重绘，不重新生成
- 命名预设、跨标签页复制粘贴、重启后恢复各标签页设置
- 每类独立的 prompt 块与 [CLASS] 语法、分类顺序处理

## 适用场景

- 生成的图片中脸或手部细节失真，需要局部重绘修复
- 批量处理已有图片文件夹，只检测重绘其中的脸和手
- 多模型混用时为重绘环节指定独立 checkpoint 与 VAE

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5:  ADetailer Ultimate: finds faces, hands and other parts in your pictures and redraws them with more detail, for AUTO
> L9: > **Unofficial fork of Bing-su/adetailer, the extension that finds faces, hands and other parts in your pictures and
> L61: 1. 🟢 **Class filter** — detail only the classes you pick from a multi-class detector, for example only face and han

## 星数曲线

```mermaid
xychart-beta
    title "xXIlRizzoXx/adetailer-ultimate 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-31 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `88e99918ce36` · [字段定义](../../DATASET.md)*
