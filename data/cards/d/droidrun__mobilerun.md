# droidrun/mobilerun

⭐ 10,260 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/droidrun/mobilerun) · [官网](https://mobilerun.ai/framework) · 组织维护

**用自然语言或 Python/MCP 控制 Android/iOS 设备的自动化框架**

面向 AI agent 构建的开源移动设备控制框架：通过统一设备 API 操作真实 Android/iPhone 或模拟器、云端手机，支持点击、输入、滚动、截图、读取屏幕等动作。可用自然语言目标驱动 agent 自动完成 app 内工作流，也可不经 LLM 直接脚本化每一步或将成功运行保存为宏重放。提供 pip 安装的 CLI 与 Python SDK、托管 MCP server（接入 Claude Code/Codex/Cursor 等）、凭证保管与脱敏、webhook 回调；云手机与托管任务按额度与预付计费，本地 agent 插件无需云账号。要求 Python 3.11–3.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一设备 API 可在有/无 LLM 两种模式下使用（脚本、宏重放或自然语言 agent）
- MCP server 让 Claude Code、Codex、Cursor、OpenCode、ChatGPT 控制手机
- 录制运行并重放为宏、凭证保管（vault）与屏幕脱敏
- 云手机带手机号、邮箱、代理 IP，支持批量设备队列

## 适用场景

- 无 API 的 app 内自动化测试与数据采集
- 让 Claude 等编码代理通过自然语言操作手机完成设置任务
- 批量云手机上规模化执行注册、验证码接收等工作流
- 录制一次成功操作后离线宏重放回归测试

## 场景标签

`Agent 框架` `GUI 自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open source mobile agent framework for local and cloud phones.
> L22: Mobilerun is an open source framework for controlling real Android phones and iPhones, locally or in the cloud, bui
> L42: Give Claude access to a phone through the hosted MCP server. This command configures Claude Code and prints the sig


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f7af56239716` · [字段定义](../../DATASET.md)*
