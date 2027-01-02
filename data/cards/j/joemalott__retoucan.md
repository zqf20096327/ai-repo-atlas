# joemalott/retoucan

⭐ 13 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/joemalott/retoucan) · [官网](https://retoucan.com) · 个人维护

**给摄影师的本地 AI 批量修图工具，接入 Lightroom Classic**

面向婚礼、人像和活动摄影师的开源桌面应用：读取 Lightroom Classic 目录中的旗标、星级与色标，从已编辑的目录学习用户风格（约一分钟训练），对新照片预测曝光、白平衡与色调，扫描本地已装预设/LUT 并附 15 个自带风格，叠加 Lightroom AI 蒙版做润饰。全部处理在本机完成，无账号、不上传、无按张收费。提供 macOS/Windows 安装包、配套 Lightroom 插件与 CLI，需 Lightroom Classic 13.3+；安装包未经开发者证书签名，首次打开需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从已编辑目录学习风格，预测曝光、白平衡与色调
- 读取本地已安装的预设与 LUT，附 15 个自带风格
- AI 蒙版（主体/背景/皮肤/牙齿/眼睛/天空）与测试批次先行
- 数百张 RAW 一次性批量处理，可 CLI 脚本化

## 适用场景

- 婚礼或活动拍摄后对整批照片快速做第一轮修图
- 让 AI 按自己过往的编辑风格处理新照片
- 不上传照片、在本地完成批量调色与蒙版润饰

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6:  Learns your editing style from your own catalogs and gives a whole shoot a first pass, on your own computer.
> L19: - **Learns your style.** Point it at a catalog you've already edited. It trains in about a minute and predicts expo

## 星数曲线

```mermaid
xychart-beta
    title "joemalott/retoucan 星数(近 5 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-23", "2026-12-26", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-16 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a3d16afd9fc8` · [字段定义](../../DATASET.md)*
