# muneeb12011/zuvo

⭐ 5 · Python · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/muneeb12011/zuvo) · 个人维护

**语音驱动的 Windows PC 操作 Agent：替用户执行任务并逐步验证**

面向 Windows 10/11 的桌面 Agent：用户语音或文字下达指令后，它读取屏幕（Windows UI Automation、OCR 兜底）、操控鼠标键盘、操作 Chrome、Gmail/Calendar 等，完成邮件筛选、批量联系、代码修改、事件监控等任务。机制上以策略引擎、capability token、沙箱预演、独立校验进程、哈希链日志与撤销机制约束行为；每次操作经计划、风险检查与证明后才报告完成。提供安装包与源码运行方式，数据全部本地存储，无遥测。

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

- 读取屏幕并驱动鼠标键盘，在真实应用中执行多步任务
- capability token 与 provenance ledger 拦截页面内隐藏指令（66/66 红队攻击被拦截）
- 风险操作在沙箱预演并由独立校验进程判定结果
- 支持多 LLM 提供方按序故障切换，Ollama 可全本地运行

## 适用场景

- 让 AI 代为筛选并起草邮件，发送前经批准卡片确认
- 跨 Excel、Gmail、Chrome 的多步办公任务自动化
- 用手机远程给 PC 下任务并审批操作

## 场景标签

`GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: Most assistants answer questions. **Zuvo finishes the job.** It is a voice-first agent that sees your screen,
> L147: 3. Pick a brain: paste a key for Gemini (free tier), Claude, OpenAI, Groq and others, or use Ollama locally.

## 星数曲线

```mermaid
xychart-beta
    title "muneeb12011/zuvo 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-02 5 → 2026-12-08 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `6e79ca823b4c` · [字段定义](../../DATASET.md)*
