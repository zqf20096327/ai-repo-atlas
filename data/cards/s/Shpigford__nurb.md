# Shpigford/nurb

⭐ 742 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/Shpigford/nurb) · [官网](https://nurb.app) · 组织维护

**用自然语言生成可制造设计并适配自有工具的桌面 CAD 应用**

nurb 是面向 3D 打印等自制场景的桌面应用：用户用文字描述想要制作的物件（可附照片、PDF 或 3D 扫描），由接入的外部 AI（ChatGPT、Claude、Antigravity、Cursor、Grok）生成设计，每个部件以小程序形式在本地运行构建，再按用户拥有的工具（锯、3D 打印机、激光切割机、Cricut、CNC 等）输出切割清单 PDF、3MF、SVG、DXF 等文件与组装步骤。桌面端免费，Mac/Windows/Linux（后两者 beta），另有 iOS 配套；设计需联网，本地不留账号。Windows/Linux 上部件程序的沙箱限制尚未实现，README 提醒只打开可信来源的部件。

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

- 按用户拥有的工具输出对应格式：锯切清单 PDF、3D 打印机 3MF（内置 125 种打印机排版）、激光/CNC/Cricut SVG、切割服务 DXF
- AI 由用户已有账号接入：ChatGPT、Claude、Antigravity、Cursor、Grok，免费 ChatGPT 账号即可
- 每个部件以小程序在本地构建，Mac 上限制为只能访问自身项目、nurb 与系统字体/系统文件
- 支持文字、照片、PDF、3D 扫描作为输入，尺寸缺失时由 AI 询问，保留每个版本

## 适用场景

- 只有圆锯和电钻时生成胶合板长凳的切割清单
- 为厨房香草架生成 14 件纯打印部件
- 把台灯设计拆分为激光切割臂、3D 打印灯罩与外协钢盘

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Say what you want to make. nurb and your AI design it for the tools you own, then give you the cut list, the files a
> L49: nurb works with ChatGPT, Claude, Antigravity, Cursor and Grok, on the account you already have. A free ChatGPT acco

## 星数曲线

```mermaid
xychart-beta
    title "Shpigford/nurb 星数(近 25 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 648 --> 750
    line [656, 657, 659, 665, 671, 675, 691, 695, 697, 705, 708, 710, 713, 720, 722, 723, 725, 724, 726, 727, 731, 733, 740, 741, 742]
```

2026-11-28 656 → 2026-12-27 742（+86）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `502d5fd85872` · [字段定义](../../DATASET.md)*
