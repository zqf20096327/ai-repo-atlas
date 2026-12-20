# HaD0Yun/CozyClay

⭐ 1,770 · JavaScript · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/HaD0Yun/CozyClay) · [官网](https://cozyclay.org) · 个人维护 · 中文 README

**浏览器 3D 预演（previs）工具：先摆块运镜再交 AI 视频模型生成**

在浏览器中完成影视预演流程的 3D Studio：通过 agent 或手动搭建场景（Stage）、用一句话生成并校验角色动作（Move）、在时间线上铺设镜头与切点（Shoot），随后导出 AI 视频参考、深度视频或 mp4（Export）。agent 可通过面板、MCP server 或终端三种方式驱动场景编辑。运行需 Node.js 22.19+ 与 Chromium 浏览器，无需 GPU、Python 或模型下载；macOS/Windows 提供安装包。CozyClay Desktop 为独立产品，不在此仓库开发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导出 AI 视频参考 zip：参考视频 + 每镜头 prompt + 场景数据
- 三种 agent 驱动方式：面板、MCP server（npx -y cozyclay mcp）、终端 JSON 协议
- 动作生成含脚部着地与手持物校验
- 导出含深度视频、故事板与 OTIO 切点列表

## 适用场景

- 拍片前先在 3D 里定机位、走位和切点，再交给视频模型
- 用自然语言让 agent 搭建场景并生成角色动作
- 为视频模型生成深度图或参考视频控制镜头一致性

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L16:  Free, open source previs. Tell the agent the scene, set the camera and cuts,
> L24: > **This repository is the open source 3D Studio** (block, pose, camera and cuts in the browser).
> L78: **4. Export.** Hand the shot to the video model. **File › Export** gives three files. Hold Alt

## 星数曲线

```mermaid
xychart-beta
    title "HaD0Yun/CozyClay 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 1706 --> 2138
    line [2023, 2065, 2089, 2102, 2037, 2070, 2074, 1904, 1855, 1868, 1887, 1906, 1912, 1916, 1920, 1930, 1940, 1949, 1811, 1821, 1834, 1873, 1893, 1742, 1758, 1770]
```

2026-11-21 2,023 → 2026-12-20 1,770（-253）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `92208d7cd401` · [字段定义](../../DATASET.md)*
