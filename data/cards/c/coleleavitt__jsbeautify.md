# coleleavitt/jsbeautify

⭐ 14 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/coleleavitt/jsbeautify) · 个人维护

**面向 AI agent 的 JavaScript 反混淆 CLI，输出可读且行为等价的代码**

基于 Oxc 的 Rust 命令行工具，将压缩、打包或混淆的 JavaScript 转换为可读且运行行为一致的代码。设计上以模型为读者：输出、日志与检查命令（scope/cfg/split-sources）供 agent 查询，`-d` 在 stderr 输出逐阶段日志，双检查点重新解析以避免报告无效输出。`--project` 对整个 code-split 构建统一命名跨文件绑定。支持 webpack、Turbopack、esbuild、Bun、Angular、javascript-obfuscator、Akamai 等。仓库自带让 agent 修复自身 bug 的 refinement 循环文档。需 Rust 1.97+，经 cargo 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `--project` 对整个构建统一命名跨文件绑定（Claude Code Bun 构建示例：3,594 chunks，107,390 imports 链接 0 失败）
- 输出与日志以 JSON/DOT/日志形式供模型查询，scope/cfg 命令无需加载整个文件
- 每次重写检查符号同一性、遮蔽、求值顺序、eval 与 this，双检查点重新解析
- 支持 webpack 4/5、Turbopack、esbuild、Bun、Angular、javascript-obfuscator、Akamai Bot Manager

## 适用场景

- 让 Claude Code/Codex 等 agent 读取和分析混淆的生产环境 bundle
- 恶意软件分析中还原 javascript-obfuscator/Akamai 混淆样本
- 对 code-split 构建做全量反混淆并保持跨文件命名一致

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L19: These days agents, not people, read most deobfuscated code. jsbeautify is
> L112: 3. **Autonomous refinement.** Agents improve the tool they rely on. The repo

## 星数曲线

```mermaid
xychart-beta
    title "coleleavitt/jsbeautify 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-21", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-04 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c0d1f76fcf49` · [字段定义](../../DATASET.md)*
