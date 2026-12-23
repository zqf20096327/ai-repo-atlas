# qiwei66/model-bump

⭐ 11 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/qiwei66/model-bump) · [官网](https://github.com/qiwei66/model-bump#30-second-quickstart) · 个人维护 · 中文 README

**面向开发者的 Claude Opus 5.5 升级破坏性变更检测工具**

本地运行的开源迁移检查工具，含两个命令：check 对代码、notebook 与九种依赖清单做静态扫描，匹配已知会触发 400 的框架版本表并列出需替换的旧模型 ID；probe 启动一个实现 Messages API 的本地模拟服务器，按官方迁移指南记录的规则拒绝违规请求并复现 thinking 块前置的响应形态，支持 --simulate-tools、--lenient 与 --dump。提供 GitHub Actions CI 集成，PR diff 上输出行内标注。不联网、无需 API key；未经真实 Opus 5.5 API 验证，规则均来自官方迁移指南并附链接。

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

- check 静态扫描 9 种语言代码与 9 种依赖锁文件
- probe 本地模拟 Opus 5.5 的拒绝行为与 thinking 前置响应（含 SSE 流式）
- 自动设置 ANTHROPIC_BASE_URL / ANTHROPIC_API_URL / ANTHROPIC_API_BASE 供子进程使用
- 提供 13 类规则清单，每条链接官方迁移指南对应章节

## 适用场景

- 把项目模型 ID 换成 claude-opus-5-5 前排查代码与依赖里的破坏点
- 在 CI 里对 PR 自动检查是否引入不兼容的 API 用法
- 验证框架在运行时实际发送的请求载荷是否会被拒绝

## 场景标签

 · 领域:LLM 基础设施/迁移检测

## 证据(README 行号)

> L5: Find the Opus 5.5 breaking changes in your code, your dependencies, and the requests your framework *actually sends*
> L77: `probe` starts a local server that speaks the Messages API and behaves like `claude-opus-5-5`:

## 星数曲线

```mermaid
xychart-beta
    title "qiwei66/model-bump 星数(近 5 点)"
    x-axis ["2026-10-30", "2026-11-08", "2026-12-05", "2026-12-14", "2026-12-23"]
    y-axis "stars" 5 --> 12
    line [6, 7, 10, 11, 11]
```

2026-10-30 6 → 2026-12-23 11（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a21b261479f9` · [字段定义](../../DATASET.md)*
