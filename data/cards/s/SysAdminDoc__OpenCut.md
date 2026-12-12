# SysAdminDoc/OpenCut

⭐ 79 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/SysAdminDoc/OpenCut) · 个人维护

**给 Premiere Pro 用户的本地 AI 视频剪辑自动化扩展**

面向 Adobe Premiere Pro 的本地视频剪辑自动化工具，提供静音/填充词删除、字幕生成、音频修复、语音克隆、分轨分离、多平台社媒导出等功能，以 CEP/UXP 面板、CLI、HTTP API 与 MCP 接口形式提供。核心功能在本机运行、不依赖 API key；云服务、TTS、下载与社媒上传为可选网络功能。提供 Windows 安装包，未签名；也支持源码安装与 Docker（CPU-only）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行的核心功能：静音/填充词剪辑、55 种动画字幕、语音克隆、分轨分离
- 通过 CEP/UXP 面板、CLI、HTTP API（5679 端口）与 MCP 接口访问
- Windows 安装包自动处理 FFmpeg、Python 运行时与 CEP 扩展注册
- 发布产物附带 SBOM、SHA-256 摘要与 FFmpeg 来源校验脚本

## 适用场景

- 在 Premiere Pro 内自动完成静音与填充词删除
- 批量生成动画字幕并导出社媒平台格式
- 不使用云订阅和 API key 的本地视频处理流程

## 场景标签

`语音合成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L22:  > **OpenCut replaces ~$1,400/year of video-editing subscriptions** with a free, MIT-licensed Premiere Pro extensio
> L68: - **Adobe Premiere Pro** 2019 or later (CEP panel) / 25.6+ (UXP panel)
> L69: - **Windows 10/11** for the installer, which is the supported way to run OpenCut. macOS and Linux run from source w

## 星数曲线

```mermaid
xychart-beta
    title "SysAdminDoc/OpenCut 星数(近 14 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 66 --> 80
    line [67, 68, 69, 70, 71, 72, 73, 75, 76, 77, 78, 79, 78, 78]
```

2026-11-13 67 → 2026-12-12 78（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4cd3f498e292` · [字段定义](../../DATASET.md)*
