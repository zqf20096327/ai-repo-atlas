# scanaislop/aislop

⭐ 829 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/scanaislop/aislop) · [官网](https://scanaislop.com) · 组织维护

**检测 AI 编码代理遗留代码坏味道的本地扫描 CLI**

针对 AI 辅助开发产生的代码问题（叙事性注释、被吞异常、隐藏回退、as any 断言、幻觉导入、重复助手函数、死代码、todo 存根、超大函数）提供 50+ 条确定性规则，覆盖 12 种语言目标，对每次变更输出 0-100 分。运行路径不含 LLM，同输入同输出，亚秒级完成。可通过 npx 免安装扫描，也可装成 CLI 配合编码代理 hook 在每次编辑时检查，支持自动修复、CI 门禁与 README 徽章。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50+ 确定性规则覆盖 TypeScript/Python/Go/Rust 等 12 种语言目标
- 运行时无 LLM，同代码同分数，亚秒级扫描
- aislop agent 在本地 git worktree 中调用已装编码代理修复并复检
- 支持 .aislop/config.yml 规则级别覆盖与行内抑制指令

## 适用场景

- 在 CI 中对 AI 辅助产生的变更设分数门禁
- 给编码代理装 hook，让坏味道在落地前被修掉
- 接手 AI 生成的代码库时先扫描定位可疑模式

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L9: aislop catches them. 50+ rules across 12 language targets (TypeScript, JavaScript, Expo / React Native, Python, Go, 
> L218: `aislop agent` keeps the deterministic scanner in charge while using the coding agent you already have installed. 

## 星数曲线

```mermaid
xychart-beta
    title "scanaislop/aislop 星数(近 22 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 748 --> 834
    line [755, 766, 769, 772, 775, 779, 784, 789, 798, 802, 803, 806, 809, 813, 815, 816, 819, 820, 823, 822, 827, 827]
```

2026-11-20 755 → 2026-12-19 827（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `812c99b10dbf` · [字段定义](../../DATASET.md)*
