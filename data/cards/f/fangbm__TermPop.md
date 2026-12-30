# fangbm/TermPop

⭐ 14 · TypeScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/fangbm/TermPop) · [官网](https://termpop.com) · 个人维护

**给浏览器读者提供页面内技术术语划词解释的扩展**

面向 Chrome 和 Microsoft Edge 的开源浏览器扩展，阅读时高亮技术词汇并就地给出上下文相关的简短解释。核心匹配由编译为 WebAssembly 的 Rust 引擎在本地完成，术语与解释缓存在浏览器扩展存储中；可自行配置 LLM 提供商（BYOK）用于术语检测、解释生成与截图识别。支持悬停、划选、混合三种模式、本地 OCR（Tesseract）及内置 PDF 阅读器。公共版本无账号服务、无托管代理、无后端；不支持注解浏览器内置 PDF 查看器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust+WASM 本地术语匹配，本地缓存术语与解释
- BYOK：支持 OpenAI、Kimi、OpenAI 兼容及 Anthropic 风格提供商
- 截图划词识别：多模态 LLM 与本地 Tesseract OCR 双路径
- 内置 TermPop PDF 阅读器可渲染和批注 PDF

## 适用场景

- 阅读英文技术文档时划词查看术语解释
- 在截图或图片上的生词上做 OCR 后获得解释
- 逐页构建个人本地术语表并在不同域名间复用

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: TermPop is an open-source browser extension for Chrome and Microsoft Edge. It highlights technical vocabulary while 
> L9: > The public release is local-first and BYOK (bring your own key). TermPop does not provide an account service, host
> L32: - **LLM enrichment** can add domain-specific terms and generate explanations through a provider you configure.

## 星数曲线

```mermaid
xychart-beta
    title "fangbm/TermPop 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-01 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `522e31552672` · [字段定义](../../DATASET.md)*
