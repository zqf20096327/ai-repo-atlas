# zmh928/freefall-cn

⭐ 3 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/zmh928/freefall-cn) · 组织维护 · 中文 README

**开源桌面 AI 助手的中文社区版：看屏幕并代操作电脑**

由社区维护的非官方中文版 Freefall：用语音或文字描述目标，应用读取屏幕画面，由所选模型规划步骤并通过鼠标键盘执行，附安全检查与结果核验。提供 Dry-run/Background/Drive/Guide 四种模式与隐私模式、敏感操作确认。中文版增加界面汉化、面向 API 中转用户的三协议自定义模型配置，以及从源码独立构建 DMG/MSI/AppImage 发行包的流程；应用内自动更新未启用，需手动从 Releases 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取屏幕并由模型规划，经鼠标键盘执行，带预演与停止机制
- 支持 OpenAI、Anthropic、Gemini、OpenRouter 及本地/中转模型（三协议格式）
- 提供命令行与 MCP 接口，可被 Codex、Claude Code、Cursor 等客户端调用
- 独立构建发行包并附 SHA256 校验和与 SBOM

## 适用场景

- 用自然语言让 AI 代为操作桌面软件、填写表单
- 接入 Claude Code/Cursor 等客户端，让助手读取屏幕并执行任务
- 通过中转服务地址和密钥使用自定义模型
- 以 Guide 模式标注界面控件并讲解操作流程

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3:  把目标说出来，让 AI 看懂屏幕，并帮你操作电脑。
> L17: Freefall 是一个开源桌面助手：你用语音或文字描述目标，它读取屏幕画面，由 AI 规划操作，再通过鼠标和键盘执行。它既可以独立使用，也能通过命令行和 MCP 接入 Codex、Claude Code、Cursor 等 AI 
> L31: |**模型不绑定一家**|支持 OpenAI、Anthropic、Google Gemini、OpenRouter，以及本地或自托管模型；还可添加兼容常见协议的中转服务。|

## 星数曲线

```mermaid
xychart-beta
    title "zmh928/freefall-cn 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `05d64706994c` · [字段定义](../../DATASET.md)*
