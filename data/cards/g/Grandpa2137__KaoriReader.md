# Grandpa2137/KaoriReader

⭐ 3 · Kotlin · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/Grandpa2137/KaoriReader) · [官网](https://github.com/Grandpa2137/KaoriReader/releases/latest) · 个人维护 · 中文 README

**Android EPUB 阅读器，AI 伴读不剧透、自备 API key 翻译**

基于 Kotlin/Jetpack Compose 的 Android EPUB 2/3 阅读器，覆盖书库管理、页面/滚动双模式、全书库全文检索、书签、TTS 朗读、阅读统计与自动系列归组。AI 部分：伴读角色只接收用户已读文本以防剧透，本地存储记忆与对话摘要（无向量库/嵌入），支持自定义 persona；可按页或整章翻译（分块、token 预估、设备端缓存、19 种目标语言），支持图片评论与 URL 抓取。BYOK 模式：应用本身无账号无服务器，需用户自备任意 OpenAI 兼容端点的 key；安装方式为 APK 侧载或 Obtainium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- spoiler guard：模型上下文只含已读页面，跳过内容不入上下文
- 任意 OpenAI 兼容端点（含局域网 http：LM Studio/Ollama/LocalAI）
- 页/章翻译带 token 预估与设备端翻译缓存
- 本地记忆、可编辑 persona、无账号无遥测

## 适用场景

- 边读轻小说边和 AI 角色讨论剧情而不被剧透
- 用自己的 API key 把外文小说按页或按章翻译后阅读
- 阅读 EPUB 时用 TTS 逐页朗读并自动翻页

## 场景标签

`语音合成` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: An Android EPUB reader with a companion who reads **with** you — and who is not allowed
> L43: **Companion (bring your own key)**
> L158: The reading part works the moment you install it. **Talking to her does not** — she is not

## 星数曲线

```mermaid
xychart-beta
    title "Grandpa2137/KaoriReader 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-03 3 → 2026-12-05 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f00689dfe7a0` · [字段定义](../../DATASET.md)*
