# wangssc/ai-security-audit-skills

⭐ 4 · Python · MIT · 推送 2026-11-08 · [GitHub](https://github.com/wangssc/ai-security-audit-skills) · 个人维护 · 中文 README

**审计 Electron/LLM 应用攻击面的三个只读 agent 安全技能**

面向 Claude Code、Claude Desktop 及任何加载 SKILL.md 的助手，提供三个静态安全审计技能：electron-surface-audit 检查 Electron 应用 fuse、ASAR 完整性、IPC 校验等；llm-app-audit 检查不可信文本是否进入指令串、工具调用或 eval，并映射 OWASP LLM01/LLM02；invisible-char-audit 检测双向控制符、Unicode tag 块、同形字等不可见字符。全程只读不运行目标，每条发现引用文件与行号。Python 3.8+（中文节写 3.10+），仅标准库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能均只读文件字节，不运行、导入或执行被审计目标
- 每条发现引用文件与行号，或在防护缺失时明确声明
- llm-app-audit 发现映射到 OWASP LLM01/LLM02
- invisible-char-audit 提供 --clean-out 输出去除字符后的副本且不覆盖原文件

## 适用场景

- 审计 Electron 桌面应用的渲染进程逃逸攻击面
- 检查 RAG/LLM 应用中不可信输入是否拼入提示词或工具调用
- 检测代码或文本中被模型/编译器服从而人眼不可见的 Unicode 字符

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Three agent skills that read bytes off disk and report what an attacker would use first.
> L6: Built for Agent Skills — works in Claude Code, Claude
> L37: Each skill is self-contained: `SKILL.md`, `scripts/`, `references/`. Python 3.8+, standard

## 星数曲线

```mermaid
xychart-beta
    title "wangssc/ai-security-audit-skills 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-11 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `499657ca1064` · [字段定义](../../DATASET.md)*
