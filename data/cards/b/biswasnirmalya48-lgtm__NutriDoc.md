# biswasnirmalya48-lgtm/NutriDoc

⭐ 10 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/biswasnirmalya48-lgtm/NutriDoc) · [官网](https://nutridoc-nu.vercel.app) · 个人维护

**面向普通用户的食品评分与医疗报告解读网页应用**

运行在浏览器中的健康辅助应用（PWA），提供两项功能：扫描/搜索包装食品并给出带标签的评分与更优替代建议；上传医疗报告或处方并用通俗语言解释。支持 Google 登录或游客模式、扫描历史、语言切换（英/印地/孟加拉）。技术栈为 React+Vite+Express serverless，AI 分析依赖 Groq 与 Gemini API 的密钥配置，食品数据来自 Open Food Facts。README 声明其不替代医生。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描食品并输出含 sugar/salt/fat 等标签的评分与替代建议
- 上传医疗报告或处方并生成通俗语言解释
- Gemini 驱动的 OCR 读取包装与报告图片
- 支持 PWA 安装与英文/印地语/孟加拉语界面

## 适用场景

- 购物时扫码查看包装食品的评分和更健康的选择
- 拿到体检报告或处方后想看一份通俗解释
- 作为游客快速试用，无需注册登录

## 场景标签

`文档问答` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L7: 1. **Food check** — Scan or search a packaged food item. NutriDoc reads the nutrition and gives it a simple score wi
> L63: - **AI:** Groq API and Google Gemini API

## 星数曲线

```mermaid
xychart-beta
    title "biswasnirmalya48-lgtm/NutriDoc 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30"]
    y-axis "stars" 9 --> 12
    line [10, 11, 10]
```

2026-12-26 10 → 2026-12-30 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9d1b5b115791` · [字段定义](../../DATASET.md)*
