# therealacaii/codeberth

⭐ 3 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/therealacaii/codeberth) · [官网](instagram.com/codeberth_) · 个人维护

**面向 Mac (Apple Silicon) 用户的多聊天窗口 AI 编码桌面客户端**

OpenCode Desktop 的 Mac (arm64) 独立 fork，在同一窗口运行多个 AI 编码聊天会话并对照查看修改。功能包括并排聊天与共享文件夹、`/btw` 侧问、GitHub 仓库 CI 状态查看、从 Actions 日志向聊天草稿传递错误片段、从聊天创建 PR、内置浏览器与 iOS 模拟器检查本地站点、模型配额耗尽时的五种应对策略、token 用量分析，以及从 Claude Code/Codex/Cursor 等工具导入聊天历史。提供未签名的 DMG 安装包，仅支持 Apple Silicon Mac。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单窗口多聊天并排运行，支持 `⇧⌘T` 恢复关闭的标签页与键盘快捷键
- 五种配额耗尽策略（经济/平衡/连续/手动/自定义），支持重置卡与 OpenAI 兼容密钥付费储备
- GitHub 集成：查看 CI 状态、从 Actions 日志传递错误到聊天、从聊天创建/评审 PR
- 聊天历史迁移工具支持 Claude Code、Codex、Kimi Code CLI、Gemini CLI、Cursor、OpenCode 等格式

## 适用场景

- 在同一窗口并行运行多个编码代理聊天并审查修改
- 手机扫码连接 Mac 上运行中的聊天继续会话
- 在模型订阅配额耗尽时自动切换到备用模型或等待
- 把其他编码 CLI 工具的历史聊天迁移过来继续工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Codeberth. Много чатов. Одно окно. Форк OpenCode Desktop для Mac с Apple Silicon.
> L6: Ведите несколько чатов с ИИ в одном окне и проверяйте правки рядом с ответами.
> L30: 2. Выберите модель в чате. Если список пуст, откройте **Настройки → Провайдеры** и подключите модель. Подойдёт лока

## 星数曲线

```mermaid
xychart-beta
    title "therealacaii/codeberth 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `86be23b00ee2` · [字段定义](../../DATASET.md)*
