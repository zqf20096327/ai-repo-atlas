# pliablepixels/gap-trap

⭐ 182 · JavaScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/pliablepixels/gap-trap) · [官网](https://pliablepixels.github.io/gap-trap/) · 个人维护

**给 AI 编码代理仓库设规则与门禁，拦截质量漂移**

以 agent skill 形式分发的编码治理框架：在仓库内运行一次 setup 后，读取代码库生成契约规则并为每条规则建立 CI 门禁（gate），规则被违反时使提交或 CI 失败；另含防篡改门禁、停止钩子、已知问题计数棘轮与项目经验文档。提供 build（端到端开发含独立代理评审）、review、refine、update 等子命令，支持 Claude Code 与 Codex 等运行环境，任意语言可用，Node/Python 以外语言仅依赖 git/grep/awk。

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

- 为代码库自动生成契约规则并转为可强制执行的 CI 门禁
- 防篡改门禁：改动门禁/基线/指令文件需代码所有者批准
- proven red CI 验证新测试确实能在旧代码上失败
- build 模式由未编写代码的代理执行评审

## 适用场景

- 让代理大规模写代码而不逐行审阅 diff 的团队守住质量
- 阻止代理重复造轮子、跨越分层边界或写无效测试
- 给仓库积累的教训与规则配上不可绕过的检查

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L23: Run it once in a repository. It reads the code, writes the rules that
> L45: say no, rule P10 still covers prose. A harness loads its skills when the
> L74: The skill runs on the top coding model of the harness (Opus or better in

## 星数曲线

```mermaid
xychart-beta
    title "pliablepixels/gap-trap 星数(近 4 点)"
    x-axis ["2026-11-19", "2026-11-23", "2026-11-27", "2026-12-18"]
    y-axis "stars" 179 --> 183
    line [180, 181, 182, 182]
```

2026-11-19 180 → 2026-12-18 182（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1eb2396f1286` · [字段定义](../../DATASET.md)*
