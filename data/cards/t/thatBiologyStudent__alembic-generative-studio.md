# thatBiologyStudent/alembic-generative-studio

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/thatBiologyStudent/alembic-generative-studio) · [官网](https://thatbio.vercel.app/tools/alembic/) · 个人维护

**本地优先的 AI 图像生成工作室：对话式生成、检查与编辑图片**

基于 React/Vite 的 Web 应用，用户通过对话让 LLM 生成提示词、产出图片，并用视觉模型自动核对结果、按预算重试；支持 inpaint、img2img、抠底、角色提示词提取、放大与动图生成。数据（项目、聊天、图片、密钥）全部存于浏览器 IndexedDB，无账号与数据库服务器。需用户自备 API 密钥或指向本地服务器；提供 Windows/Android 客户端、PWA 安装与 Vercel 静态部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话驱动生成：自动写提示词、从措辞解析尺寸比例并按请求重试
- 视觉模型自动质检，仅对不符图片重新生成，支持手动批准
- 五个模型槽位（chat/generate/img2img/edit/upscale）可混用不同提供商
- 浏览器本地存储 + WebRTC 短码设备间同步

## 适用场景

- 批量生成角色或场景图并自动质检
- 离线/本地环境下配合 ComfyUI、A1111、Ollama 使用
- 跨设备同步项目与密钥

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L10: Alembic is a web app where you chat with an LLM that writes prompts, generates images, **looks at the results** and
> L12: You bring your own API keys (OpenAI, Claude, Gemini, OpenRouter, NanoGPT, Sogni, ArliAI, …) or point it at local se

## 星数曲线

```mermaid
xychart-beta
    title "thatBiologyStudent/alembic-generative-studio 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `fc29b1b163a1` · [字段定义](../../DATASET.md)*
