# greyoak111/cccodroid

⭐ 152 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/greyoak111/cccodroid) · [官网](https://cccodroid.net) · 个人维护 · 中文 README

**在 Android 手机上原生运行官方 Claude Code 的开发启动器**

cccodroid 是一个 Android 应用（8.0+），免 root、免 proot/chroot，在手机 Linux 内核上原生运行从 Anthropic 官方渠道下载、经 sha256 校验的未修改版 Claude Code，提供聊天 GUI、终端、文件浏览/编辑、Git 面板、会话管理与定时任务。模型推理在云端，代码、文件与工具链（C/C++ 编译、Python/Node、git、APK 构建）留在本地且跨会话持久。项目声明为第三方，与 Anthropic 无隶属关系；架构不绑定单一 agent，任何 arm64 Linux 命令行 AI agent 均可按同样方式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免 root 原生运行官方未修改的 Claude Code（sha256 校验）
- 聊天 GUI 覆盖流式输出、工具调用、队列消息、会话血缘图与定时任务
- 内置终端与工具链：在手机上编译 C/C++、运行 Python/Node、构建 APK 并 git 推送
- UI 支持 10 种语言，含平板多栏与折叠屏适配

## 适用场景

- 在手机上让 AI 直接读写本地文件并执行命令做开发
- 出门在外时用手机继续推进代码项目并提交 git
- 设置定时任务让 agent 按计划自动处理项目工作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A development launcher that runs Claude Code on Android phones.** No root, no custom ROM, no chroot / proot / VM.
> L22: > cccodroid is a third-party project and is not affiliated with Anthropic. It runs the **official, unmodified Claud
> L28: cccodroid brings execution back to your own device: the cloud does model inference, while your code, files and tool

## 星数曲线

```mermaid
xychart-beta
    title "greyoak111/cccodroid 星数(近 24 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 100 --> 156
    line [104, 109, 112, 113, 115, 117, 118, 119, 123, 125, 131, 134, 136, 139, 141, 142, 143, 142, 143, 146, 147, 150, 152, 152]
```

2026-12-02 104 → 2026-12-31 152（+48）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d624cbfc7a8a` · [字段定义](../../DATASET.md)*
