# Alisher23/storelingo

⭐ 3 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/Alisher23/storelingo) · 个人维护

**移动应用商店元数据的 AI 本地化 CLI 工具**

面向 Google Play 与 App Store 应用商店列表的 AI 本地化 CLI，读写标准 fastlane metadata 目录树（不依赖 fastlane 本身）。按字段字符限制翻译并在超限时请求模型缩短，关键词按目标市场搜索习惯选取并规范化；增量翻译由 lock 文件记录，手工编辑的文件默认跳过；支持 pull/push 与商店同步，API key 仅从环境变量读取并有主机白名单安全规则。需要 Node.js >= 22.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 字段字符限制校验，超限自动请求缩短且不机械截断
- lock 文件记录增量，仅翻译变更字段
- 支持 anthropic、openai-compatible 端点（含本地 Ollama）与关键词搜索优化
- pull/push 与商店同步，API key 仅经环境变量且受主机白名单约束

## 适用场景

- 把应用商店列表翻译成多个目标语言并保持字数限制
- 本地化 App Store 关键词以匹配当地搜索习惯
- 用 Ollama 本地模型在离线环境翻译商店元数据

## 场景标签

 · 领域:移动应用/开发工具链

## 证据(README 行号)

> L3: AI localization for your Google Play and App Store listings. Works with fastlane metadata — no fastlane required.
> L17: - **Bring your own model.** Claude (default) or any OpenAI-compatible endpoint, including a local Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "Alisher23/storelingo 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `8e34418c75a2` · [字段定义](../../DATASET.md)*
