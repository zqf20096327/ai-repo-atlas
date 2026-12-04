# PrimeFoldTools/Andon

⭐ 172 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/PrimeFoldTools/Andon) · [官网](https://primefold.tools) · 个人维护

**为 AI 编程 agent 提供缺陷记录与防误报 done 的 hook 工具集**

借鉴丰田安灯机制的 AI 辅助开发质量工具：四层结构从记忆文件（MEMORY.md）、指令与错误日志、Stop/UserPromptSubmit/PreToolUse 三类 hook，到多 agent 团队与并行会话管理。核心 claim-check hook 检测完成声明并核对同会话验证记录，未通过可阻止 agent 声称完成；以 Claude Code/Codex 插件形式安装，或手动复制模板。纯 Markdown + 标准库 Python 脚本，无第三方依赖。README 明确声明其验证机制基于词元重叠，不构成实际工作的证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- claim-check Stop hook：完成声明需有同会话验证记录，支持 warn/block 模式
- pipe-guard hook 拦截隐藏退出状态的测试命令（默认关闭，重放数据显示约 1/24 Bash 调用会触发）
- 四层渐进结构：记忆文件 → 指令日志 → hooks → agent 团队与并行会话
- 纯 Markdown 与标准库 Python，无依赖、无账号

## 适用场景

- 让 Claude Code/Codex 在声称完成前留下验证记录
- 为长期项目维护 agent 每次会话可读取的记忆文件
- 把反复出现的 AI 编码错误转化为可复检的 hook 或测试

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L90: - **Hooks, on at once:** the claim-check Stop hook in **warn** mode, the auto-orient UserPromptSubmit hook (it read
> L128: |Open models|run Claude Code or Codex against a local model|the same as that app|
> L164: |Layer|You add|Time|Fixes|

## 星数曲线

```mermaid
xychart-beta
    title "PrimeFoldTools/Andon 星数(近 7 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-18", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 166 --> 173
    line [168, 167, 168, 170, 171, 172, 172]
```

2026-11-01 168 → 2026-12-04 172（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-26 · 置信度 high · 依据 README sha `1a3ac9e47cc2` · [字段定义](../../DATASET.md)*
