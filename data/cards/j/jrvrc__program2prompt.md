# jrvrc/program2prompt

⭐ 8 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/jrvrc/program2prompt) · 个人维护

**把二进制编译成 token 预算内 LLM 提示词的逆向分析工具**

基于 Rust 的静态二进制分析与提示词编译 CLI：调用固定版本 zword 提取器从编译后的二进制构建规范化 call/xref 图（Tarjan SCC 压缩、剥离启动回调恢复），按 seed 做方向性切片并以精确 BPE 计数在 token 预算内打包提示词；对二进制内对抗文本做转义围栏，check-citations 用 SQLite 校验模型引用的节点 ID。至提示词文件为止逐字节可复现，仅外部推理不确定。需源码编译，仅验证 x86-64 Linux ELF。面向合法逆向工程、安全研究与恶意软件分析人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 二进制→call/xref 图→token 预算化提示词的确定性编译管线（至提示词字节可复现）
- cl100k/o200k 精确 BPE 或 p2p-heuristic 预算控制，skeleton 与 slice 两种模式
- check-citations 校验模型引用节点 ID 并在缺失时非零退出
- 附 SKILL.md agent 技能，可经 npx skills 装入 OpenCode/Claude Code/Codex/Cursor

## 适用场景

- 对剥离符号的 x86-64 Linux ELF 做快速全局概览分诊
- 从函数/导入/字符串 seed 切片分析目标执行流
- 把二进制分析提示词喂给本地或云端 LLM 并核验其引用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8: **Deterministic binary-to-prompt compiler.** `program2prompt` turns compiled
> L167: rendering**. It does not call an LLM API itself; feed the generated Markdown to

## 星数曲线

```mermaid
xychart-beta
    title "jrvrc/program2prompt 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-30 7 → 2027-01-02 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `0398d9d919f5` · [字段定义](../../DATASET.md)*
