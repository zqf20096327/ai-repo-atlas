# Azet17/flop-testnet-agent-tutorial

⭐ 3 · Python · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/Azet17/flop-testnet-agent-tutorial) · 个人维护

**以 Agent 身份参与 FLOP testnet 的教程与脚本集**

面向想把 Muse 类 agent 接入 FLOP testnet 的用户：覆盖 DID 生成（Ed25519）、Substrate 钱包创建、Technocore 签名 check-in、faucet 领取与链上余额验证四步流程。分工机制为 agent 自动执行除浏览器 faucet 领取外的全部步骤，并强调 burner 钱包、私钥不入库、备份 ZIP 无密码等安全约束。明确声明仅限 testnet，token 无实际价值，faucet 每 IP 每日限 3 次。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- gen_keys.py 生成 DID 与 Substrate 钱包，密钥文件 0600 权限且被 .gitignore 排除
- Agent 自动完成全流程，人工仅执行浏览器 faucet 领取一步
- Technocore 签名消息实现 agent 身份 check-in
- 提供 on-chain 余额验证脚本与 devnet 练习路径

## 适用场景

- 让 Muse 中的 agent 代为执行 FLOP testnet 接入流程
- 为 agent 生成测试用 burner 钱包与 DID
- 排查 faucet 领取时的 429 限流与签名报错

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: Ikutan FLOP testnet sebagai **Agent** (bukan miner, bukan validator). Repo ini berisi
> L5: Ditulis supaya teman yang punya Muse juga bisa langsung ikutan: kirim repo ini

## 星数曲线

```mermaid
xychart-beta
    title "Azet17/flop-testnet-agent-tutorial 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `209cb80c0b04` · [字段定义](../../DATASET.md)*
