# pbakaus/impeccable

⭐ 123,627 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**为 AI 编码代理提供设计词汇与审查技能，拦截 AI slop**

以编码代理技能（skill）形式安装的设计规范工具：从项目根目录运行 npx 安装后，向 Claude Code、Cursor、Codex CLI 等 20+ 编码工具注入 24 条命令，用于调整界面设计（bolder、quieter、typeset 等）与审查（critique 打分、audit 按优先级检查可访问性/性能/响应式）。另含 62 条确定性规则的 slop 检测器，无需 LLM 与 API key，可在代理内 hook、CLI/CI（SARIF 上传 GitHub code scanning）、Chrome 扩展三种方式运行。安装方式含 npx、各工具插件市场、git submodule 与手动复制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 条设计命令覆盖 steer/review/finish/iterate/planning 五类
- 62 条确定性 slop 检测规则，无 LLM、无 API key
- 设计 hook 自动扫描代理编辑的 UI 文件；CLI 支持 SARIF/GitHub code scanning 集成
- live 模式在浏览器中选取元素热替换变体并写回源码

## 适用场景

- 让 AI 代理生成的前端页面摆脱千篇一律的默认样式
- 在 CI 中拦截设计问题并在 PR 上标注发现
- 对已有页面或组件做设计审查与迭代打磨

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L11: It installs the skills for your coding tools. No account needed.
> L31: - **A slop detector.** 62 deterministic rules flag the tells above, plus quality problems like cramped padding and 
> L116: Node is only needed for `npx`. The skill itself runs a self-contained engine binary that ships next to it or downl

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 104358 --> 124665
    line [106050, 107498, 108216, 108912, 109501, 110097, 110650, 111352, 112119, 112846, 113404, 113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376, 122024, 122481, 122973, 122973]
```

2026-11-08 106,050 → 2026-12-08 122,973（+16,923）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f75dcd3415ae` · [字段定义](../../DATASET.md)*
