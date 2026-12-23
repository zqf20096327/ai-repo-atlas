# openvaffel/openvaffel

⭐ 21 · Rust · MIT · 推送 2026-12-11 · [GitHub](https://github.com/openvaffel/openvaffel) · [官网](https://OpenVaffel.com) · 个人维护

**用自然语言描述即生成并安装桌面应用的工具**

OpenVaffel 让用户用一句话描述应用，由 LLM 分步构建（规划、写文件、在模拟桌面中检查），保存为带独立窗口、名称和图标的真实 macOS/Windows 应用；支持应用内对话修改并保留最近 20 个版本。模型来源三种：官方托管 AI（免费/付费积分）、自带 API key（Anthropic/OpenRouter/Hugging Face 等）、本地模型（Ollama/LM Studio/vLLM）。应用按三级权限模型运行，默认离线无网络。需自行克隆仓库构建或从官网下载安装包；Windows 端为 preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种模型来源：托管 AI、自带 API key、本地模型（Ollama/LM Studio/vLLM）
- 生成应用保留最近 20 个版本，可回滚且不覆盖应用数据
- 三级应用权限模型，默认离线，联网等权限按需申请
- 命令行工具支持 new/change/undo/list/reinstall

## 适用场景

- 描述需求快速生成小工具类桌面应用（录屏、背单词卡片等）
- 用本地模型在无账号、离线环境下生成私有应用
- 在应用生成后通过对话迭代修改并保留历史版本

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L6: **Describe an app. Your model builds it, and it installs as a real app on your Mac or Windows PC.**
> L22: - **AI on this computer** (Ollama, LM Studio, vLLM). Free and private; no account.
> L132:  describe ──► the builder (a model, in steps) ──► a draft folder ──► Save as App

## 星数曲线

```mermaid
xychart-beta
    title "openvaffel/openvaffel 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-21", "2026-12-23"]
    y-axis "stars" 15 --> 22
    line [16, 17, 19, 20, 21, 21]
```

2026-12-04 16 → 2026-12-23 21（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f8125e6cf93d` · [字段定义](../../DATASET.md)*
