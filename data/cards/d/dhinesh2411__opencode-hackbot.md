# dhinesh2411/opencode-hackbot

⭐ 3 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/dhinesh2411/opencode-hackbot) · [官网](https://github.com/dhinesh2411/opencode-hackbot#readme) · 个人维护

**授权漏洞赏金/渗透测试的可移植 OpenCode 工作区配置包**

面向授权漏洞赏金与渗透测试场景的 OpenCode 工作区一键部署包：克隆后运行 install.sh 即可恢复 6 个 agent（bugbounty、autonomous 及 bounty-* 四角色）、/hunt 系列命令、199 个精选技能与 MCP 服务器配置。安装器幂等，替换前备份既有配置，缺失依赖的 MCP 自动禁用；多角色 swarm 流程经 bounty-harness 的 hunt.sh/route.py 驱动，模型 ID 可用环境变量覆盖。明确不包含目标数据、密钥与会话记录，仅限授权测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个 agent 与 /hunt、/hunt-map、/hunt-verify、/hunt-swarm 命令
- 199 个精选技能（72 个 hunt-* 漏洞类别技能），可还原 1,300+ 完整目录
- 11 类 MCP 服务器配置，缺依赖时自动禁用并打印原因
- doctor.sh 与 route.py selftest 提供安装验证与冒烟测试

## 适用场景

- 在新机器上快速重建一致的漏洞赏金工作区
- 按漏洞类别（IDOR/SSRF/XSS/SQLi 等）执行授权侦察与验证
- 用多模型 discover→testcase→exploit→advisor 循环跑赏金任务

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L7: Portable **OpenCode** setup for autonomous, authorized bug-bounty hunting:
> L27: |`agents/`|`bugbounty` playbook + `autonomous` + `bounty-{discover,testcase,exploit,advisor}`|
> L49: - Linux/macOS (tested on Kali), `git`, `python3`, `node` + `npx`

## 星数曲线

```mermaid
xychart-beta
    title "dhinesh2411/opencode-hackbot 星数(近 2 点)"
    x-axis ["2026-12-28", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `93a08304b775` · [字段定义](../../DATASET.md)*
