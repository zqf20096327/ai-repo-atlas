# pickeld/pick-a-recipe

⭐ 60 · Python · 推送 2026-12-06 · [GitHub](https://github.com/pickeld/pick-a-recipe) · 个人维护

**从短视频提取食谱并自动导入自托管菜谱管理器**

Python/Web 应用：用 yt-dlp 下载 TikTok/YouTube/Instagram 等平台视频，经 faster-whisper 转录音频、以视觉 LLM 抽取画面文字，再由用户配置的 AI 提供商生成结构化菜谱（含营养与份量估算，数据来自 Open Food Facts），最后上传到 Tandoor 或 Mealie。提供带实时进度与用户认证的 Web UI、PWA 移动端分享入口，支持本地账号与 OIDC 单点登录两种认证模式，要求 Python 3.11+、FFmpeg 与至少一个 LLM API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载→转录→画面文字抽取→结构化菜谱生成的完整流水线
- 支持 OpenAI、Gemini、Anthropic 及任意 OpenAI 兼容端点（含本地 Ollama）
- 自动导入 Tandoor/Mealie，附带 Open Food Facts 营养估算
- Web UI + PWA，本地账号与 OIDC SSO 双认证模式

## 适用场景

- 把刷到的美食视频一键转成结构化食谱存入自托管菜谱库
- 用本地 LLM 离线处理视频提取菜谱
- 家庭/团队共享的自托管菜谱管理，配合 OIDC 单点登录

## 场景标签

 · 领域:生活工具/自动化

## 证据(README 行号)

> L17: 1. **Downloads videos** from TikTok, YouTube, Instagram, and other platforms using `yt-dlp`
> L20: 4. **Generates structured recipes** using an AI provider you configure (OpenAI, Google Gemini, Anthropic, or any Op
> L21: 5. **Uploads to recipe managers** - supports Tandoor and Mealie

## 星数曲线

```mermaid
xychart-beta
    title "pickeld/pick-a-recipe 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-14", "2026-11-15", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-07"]
    y-axis "stars" 50 --> 61
    line [51, 55, 56, 57, 58, 59, 60, 60]
```

2026-11-07 51 → 2026-12-07 60（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `c86b1edf05b2` · [字段定义](../../DATASET.md)*
