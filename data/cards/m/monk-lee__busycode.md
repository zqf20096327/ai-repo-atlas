# monk-lee/busycode

⭐ 16 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/monk-lee/busycode) · [官网](https://busycode.monklabs.dev/) · 个人维护

**在浏览器中模拟编程 agent CLI 画面的演示工具**

BusyCode 是一个在浏览器中模拟 Claude Code、Codex、Gemini CLI、OpenCode 四种编程 agent 界面的工具：用户输入任务后播放预设的提示、diff、命令与 token 计数画面，模拟器不执行所显示的命令，全部内容保持在本地。提供键盘快捷操作（选择会话、暂停/恢复、回到启动器）、80 条滚动历史与示例切换，支持通过 pnpm 本地开发，并可部署为 Cloudflare Workers 静态资源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模拟 4 种编程 agent CLI 界面，不执行所显示的命令
- 所有提示、diff、命令与 token 计数保存在本地，不从浏览器调用外部服务
- 支持键盘快捷键控制会话与启动器，保留最近 80 条输出
- 部署为 Cloudflare Workers Static Assets，无需应用服务器

## 适用场景

- 录屏或演示时展示编程 agent 的工作画面
- 在浏览器中浏览模拟的 agent 输出与 diff 内容
- 本地开发自定义模拟场景（添加标题、编辑、检查与结尾）

## 场景标签

 · 领域:开发工具/界面模拟

## 证据(README 行号)

> L3: BusyCode simulates Claude Code, Codex, Gemini CLI, and OpenCode in the browser. All prompts, diffs, commands, and to
> L13: - Press ? with an empty prompt or open **•••** for shortcuts. Modes and usage indicators are decorative.

## 星数曲线

```mermaid
xychart-beta
    title "monk-lee/busycode 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 low · 依据 README sha `0fd21af6bf4c` · [字段定义](../../DATASET.md)*
