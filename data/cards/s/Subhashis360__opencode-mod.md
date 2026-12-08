# Subhashis360/opencode-mod

⭐ 3 · TypeScript · MIT · 推送 2026-11-02 · [GitHub](https://github.com/Subhashis360/opencode-mod) · [官网](https://github.com/Subhashis360/opencode-mod#quick-start) · 个人维护

**OpenCode Desktop 插件：桌面/安卓 computer use 与 provider 管理**

OpenCode Desktop 2.2+ 的非官方社区插件，在 Settings → Mod 页提供十二个表单化标签页，覆盖自定义 agent、系统提示、命令、记忆、MCP 服务器、权限与定时任务等配置，写入 OpenCode 全局配置。通过 computer 工具让 agent 基于 Windows UI Automation、OCR 与 adb 操作 Windows 应用和 Android 手机，每个应用需用户批准。支持编辑任意 OpenAI-compatible provider 的 base URL/API key 并拉取模型列表；扩展启动时自动检查本仓库更新。Windows 仅供 computer use，其余功能跨平台；仓库自带构建产物，无需编译。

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

- computer 工具：Windows UI Automation/OCR 与 adb 操作 Windows 应用与 Android 手机，按应用审批
- 编辑自定义 provider（base URL/API key/headers）并拉取模型列表，含 OpenRouter/Ollama/LM Studio 等模板
- 定时任务（cron/周期）与并行 web search、warm session 等速度设置
- 内置 Security Auditor、Bug Bounty Assistant 等 agent 模板

## 适用场景

- 让 OpenCode agent 代为操作桌面应用和安卓手机
- 用表单管理自定义 provider 并勾选要用的模型
- 按计划在离开时自动运行定时 prompt
- 为授权渗透测试与漏洞赏金项目准备 agent 模板

## 场景标签

`GUI 自动化` `编码 Agent` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L30: OpenCode Mod is a plugin for the official **OpenCode Desktop** app. It adds a **Settings → Mod** page with twelve t
> L77: You talk to your agent as usual. When it needs your desktop it calls the `computer` tool, asks you before touching 
> L102: OpenCode's own Providers page can only rename or remove a provider. **Mod → Providers** (or **Edit custom provider

## 星数曲线

```mermaid
xychart-beta
    title "Subhashis360/opencode-mod 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `d44da08fbcaf` · [字段定义](../../DATASET.md)*
