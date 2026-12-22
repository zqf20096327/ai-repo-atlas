# PerryLink/dsh-research-report

⭐ 223 · TypeScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-research-report) · [官网](https://www.npmjs.com/package/dsh-research-report) · 个人维护 · 中文 README

**DeepSeek Harness 可核查研究报告插件：逐条结论绑定证据可离线复核**

面向 DeepSeek Harness 的社区插件，把每条结论（claim）绑定内容寻址的不可变证据快照，按字节核对数字与引文，输出 verified/unverified/insufficient/disproven/contradicted 五态判定，最终封存为自包含版本化报告目录，封印为 manifest.json 的 SHA-256。挂载 4 个工具与独立离线复核 CLI dsh-research-verify；核查为纯本地确定性计算，默认零额外模型调用。限制为字节级而非语义级核查，转述结论判 unverified。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内容寻址证据账本：SHA-256 快照 + JSONL 日志，读取时重算哈希检测篡改
- 逐 claim 五态核查并在正文显式标注 [未核实]/[证据不足]/[已证伪] 等标记
- 封存报告目录含 report.md、manifest.json、审计日志与证据原文，可用独立 CLI 离线复核
- 支持 Ed25519 签名、DOI 语法校验与可选 advisory 复核（默认关闭）

## 适用场景

- 让 agent 产出每条结论都能离线复核的研究报告
- 对报告中的数字与引文做字节级溯源核查
- 需要防篡改证据账本的知识工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 DeepSeek Harness 的可核查研究报告引擎：每条 claim 绑定内容寻址的不可变证据快照，数字与引文按字节核对，最终封存为自包含的版本化报告目录，封印即 `manifest.json` 的 SHA-256。
> L29: 给模型一个主题和一组来源，`dsh-research-report` 把每条结论（claim）绑定到不可变的证据快照、逐字节核对数字与引文，再把结果封存成一份可独立复核的版本化报告。默认情况下，报告目录包含 `report.md`
> L204: |模型|确定性核查无需模型；可选 advisory 复核使用捕获的会话模型路由|

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-research-report 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-22"]
    y-axis "stars" 219 --> 224
    line [220, 221, 222, 223, 223]
```

2026-11-23 220 → 2026-12-22 223（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `fd59f9570fc3` · [字段定义](../../DATASET.md)*
