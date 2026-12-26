# starixs/StarDive

⭐ 810 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/starixs/StarDive) · [官网](https://starixs.github.io/StarDive/) · 组织维护 · 中文 README

**用中文语音控制 macOS 与 Windows 桌面的开源 Agent 框架**

面向 macOS 14+（Apple 芯片）与 Windows 10/11 x64 的原生中文语音桌面控制框架，支持语音指令驱动应用操作：后台模式经原生 AX/进程事件静默执行，前台模式投递真实键鼠，随 Esc 双击随时接管。提供官方安装包（锐识账号登录、内置豆包 Seed 模型）与开源自编译版（免登录、自配云端密钥或本地模型）两条获取路径，全量操作留痕，支持单应用共享边界与敏感字段加密。源码公开，新增部分采用 PolyForm Noncommercial 非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台静默与前台真实键鼠双模式，每步指令全量留痕
- 开源自编译版免登录，支持自有密钥、自定义 Base URL 与本地模型
- 本机离线转写可选 Qwen3-ASR / SenseVoice / 本机 Whisper
- 提供 MCP 服务（11 个工具）供其他 Coding Agent 接入

## 适用场景

- 用一句中文语音让电脑完成应用内点击、输入与搜索
- 需要录音留在本地时用离线转写做语音控制
- 通过 MCP 让其他 Coding Agent 调用桌面观察与操作工具

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  面向 macOS · Windows 的原生中文语音桌面控制框架 开源版免登录可用自有密钥与本地模型 · 版本对比 · 工作方式 · 下载指南 · 交流群
> L40: |**云端模型**|默认「自有密钥 / 本地模型 / 自定义」：火山方舟、千问、DeepSeek、OpenAI、Anthropic、Gemini、OpenRouter（均支持自定义模型 ID 与 Base URL）|内置通过锐识调
> L51: |**后台**|「在搜索框输入苹果并搜索。」|客户端按控件能力通过原生 AX / 进程事件执行|**后台静默**|鼠标留给你；焦点不符、共享变更或效果不明时停止|

## 星数曲线

```mermaid
xychart-beta
    title "starixs/StarDive 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 886
    line [49, 87, 283, 539, 708, 810]
```

2026-12-21 49 → 2026-12-26 810（+761）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `90da7e7416ae` · [字段定义](../../DATASET.md)*
