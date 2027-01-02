# TkgJamuKeliling/opencode-hop

⭐ 278 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/TkgJamuKeliling/opencode-hop) · 个人维护

**自带免费账号轮换服务的非官方 opencode 终端构建**

基于 opencode 的非官方发行版，首次运行自动下载并启动本地密钥服务 Gretong，通过 loopback 的 OpenAI 兼容端点（/v1）提供 @grt/* 模型，用户无需注册或粘贴 API key。在上游 TUI 之上添加回复/代码风格切换、shell 输出 token 压缩（RTK）与 /vibe 导演模式（派发工作流给 worker 会话）。提供 macOS/Linux/Windows 安装脚本与手动安装包，附 doctor 自检命令。作者声明上游 opencode 项目拥有编辑器与 TUI 的全部功劳，本仓库是在其上的构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 首次运行自动安装并启动本地密钥服务 Gretong，无需自带 key
- /vibe 导演模式：派发工作流给持久 worker 会话并验证结果
- RTK token 节省器压缩 shell 输出后再交模型读取
- doctor 命令检查二进制、端口、服务与模型列表

## 适用场景

- 不想注册账号或配置 API key 直接使用 opencode TUI
- 在终端里运行一次性代码/仓库问答任务
- 用导演模式并行处理多个代码工作流

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L3: An unofficial opencode build that runs on a local key service
> L18: - You run `opencode-hop` and get the usual opencode TUI, with your own settings and folders.
> L24: - It talks to the service over loopback, so there is no key to paste. The service's `/v1/models`

## 星数曲线

```mermaid
xychart-beta
    title "TkgJamuKeliling/opencode-hop 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 105 --> 293
    line [120, 122, 123, 125, 187, 215, 219, 222, 223, 232, 253, 255, 256, 257, 258, 260, 262, 264, 265, 268, 269, 272, 275, 276, 278, 278]
```

2026-12-04 120 → 2027-01-02 278（+158）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e99294ffcdb0` · [字段定义](../../DATASET.md)*
