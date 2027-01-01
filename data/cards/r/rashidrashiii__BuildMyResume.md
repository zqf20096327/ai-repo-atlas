# rashidrashiii/BuildMyResume

⭐ 14 · TypeScript · MIT · 推送 2026-09-12 · [GitHub](https://github.com/rashidrashiii/BuildMyResume) · [官网](https://build-my-resume-nu.vercel.app/) · 个人维护

**无需注册、端到端加密的开源 AI 简历构建器**

面向求职者的网页端简历构建工具：表单填写实时预览、可编辑排版，PDF 在浏览器本地渲染导出，也可导出 JSON。AI 为其中功能：通过 Google Gemini API 做内容润色与 ATS 优化建议，通过 Puter.js 提供对话式从零生成简历初稿的 AI Builder。数据以 AES 加密后存入 Supabase，密钥置于 URL 片段，支持发布加密链接跨设备编辑。无需账号，MIT 许可，自部署需配置环境变量并本地运行前后端（pnpm + NestJS）或部署到 Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Google Gemini 内容增强与 ATS 优化建议
- Puter.js 驱动的对话式简历初稿生成
- AES 端到端加密，密钥存于 URL 片段不上传服务器
- PDF 在浏览器本地渲染，无需服务器往返

## 适用场景

- 不注册账号直接在线制作并下载 ATS 友好简历
- 让 AI 根据提示生成简历初稿再手动调整
- 通过加密链接在多设备间继续编辑简历

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: - **AI Resume Builder**: Chat with our AI to effortlessly generate a full customized resume from scratch, powered b
> L24: - 🤖 **AI-powered content enhancement** — Enhance your resume content with AI using Google's Gemini for better ATS o
> L60: - **Build**: Fill out the form, see instant preview, and edit formatting directly.

## 星数曲线

```mermaid
xychart-beta
    title "rashidrashiii/BuildMyResume 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-03 13 → 2027-01-01 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-31 · 置信度 high · 依据 README sha `50751d541c08` · [字段定义](../../DATASET.md)*
