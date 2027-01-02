# synvia-corp/Open-Higgsfield

⭐ 872 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/synvia-corp/Open-Higgsfield) · [官网](https://videorouter.sh/open-higgsfield/docs) · 组织维护 · 中文 README

**开源自托管 AI 图像/视频/音频生成工作室，240+ 模型**

以 Web 应用形式提供图像、视频、音频生成与四个制作室（Ads/Marketing/Shorts/Faceless），接入 VideoRouter、OpenRouter、Vercel AI Gateway 云 API（用户自带 key），并在本机 GPU 上通过 stable-diffusion.cpp 或 Wan2GP 运行 19 个本地模型。提供 AI Agent（描述需求后规划并生成）、Workflows 步骤链、AI Clipping（长视频切短）与 CLI/MCP 服务器。安装途径包括浏览器托管版、桌面安装包（macOS Apple silicon/Windows/Linux）、一键脚本、源码运行与 Docker；界面支持含简体中文在内的 9 种语言。MIT 许可，自述与 Higgsfield 无关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 240+ 图像与视频模型，覆盖文本/图片生成视频、编辑、扩写、超分、唇同步、换脸
- 本机 GPU 无 key 运行 19 个模型（stable-diffusion.cpp 或 Wan2GP）
- AI Agent 规划确认后生成；Workflows 可保存并重跑多步链
- CLI、MCP 服务器（Claude Code/Cursor/Codex）与 HTTP API

## 适用场景

- 用自有 API key 在一个界面里生成图像、视频与语音
- 本机 GPU 上离线跑开源图像/视频模型
- 把产品图批量转成广告、短视频等营销内容
- 通过 MCP 把生成能力接入编码助手

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: > **The free, open-source alternative to Higgsfield.** Make images, videos, audio and finished clips with more than 
> L40: |**Cloud APIs (your own key)**|VideoRouter (everything), OpenRouter (pictures, video, AI Clipping), Vercel AI Gatew
> L41: |**On your own GPU (no key)**|19 models: Z-Image, SDXL, Stable Diffusion 1.5, FLUX, Qwen-Image (pictures); MiniMax 

## 星数曲线

```mermaid
xychart-beta
    title "synvia-corp/Open-Higgsfield 星数(近 24 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 950
    line [84, 175, 243, 259, 278, 289, 291, 298, 300, 312, 318, 320, 344, 383, 388, 401, 657, 749, 767, 793, 834, 855, 872, 872]
```

2026-12-07 84 → 2027-01-02 872（+788）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e009923c74ce` · [字段定义](../../DATASET.md)*
