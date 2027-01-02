# Hankaws/aperture

⭐ 13 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Hankaws/aperture) · [官网](https://aperturesais.grok.me) · 个人维护

**为 AI agent 的 PR 提供确定性检查的代码审查工具**

面向使用 AI 编码 agent 的开发者，对 agent 产生的变更运行确定性检查：解析、导入解析、TypeScript 类型检查、预览渲染、测试与安全（密钥写入、@ts-nocheck 等）。可通过粘贴 PR 链接、添加 GitHub Action 步骤或内置编辑器使用；检查结果给出 agent 哪里做错、哪些项无法检查，并以暂存 diff 方式在 Apply 前不触碰文件。内置 Composer agent、agent board、Best of 3 与沙箱测试运行，限制为浏览器检查对超大仓库不可用。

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

- 六项确定性检查：解析、导入、tsc、预览、测试、安全
- Best of 3：三次后台运行并按检查结果排序评判
- 项目自定义检查 .aperture/checks.json 与 hooks.json
- 浏览器沙箱测试运行（node:test/Vitest/Jest），阻止网络访问

## 适用场景

- 审查 AI agent 提交的 pull request
- 在 GitHub Action 中对 agent 变更自动检查
- 并行运行多个 agent 任务并比较其产出
- 检测 agent 写入的密钥或被削弱的测试/检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Open-source, deterministic checks for AI agents' pull requests. Paste a
> L71: - **Check results on every change.** Six checks, each computed from the
> L101:  A check that could not run says why. It never shows as a pass.

## 星数曲线

```mermaid
xychart-beta
    title "Hankaws/aperture 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 13, 13]
```

2026-12-09 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `2e26e357ba5e` · [字段定义](../../DATASET.md)*
