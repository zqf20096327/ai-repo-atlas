# yyexee/ai-pojia

⭐ 289 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yyexee/ai-pojia) · [官网](https://yyexee.github.io/ai-pojia/) · 个人维护 · 中文 README

**面向 Claude/GPT 用户的越狱提示客户端，含 Codex/Cursor 通道**

README 自述为 Claude & GPT 双越狱客户端（版本 3.16.3），一个引擎运行 Claude 破甲与 GPT 破甲两条通道，并附 Codex 与 Cursor 通道。机制上挂在本地官方 DeepSeek Harness 之上：敏感词网关决定是否前置被动层，拒答在同一条路上判定并抢救，交付前移除包装，未命中敏感词的请求原样通过。自带 DSH runtime，下载即运行；仓库含 clients/packages/scripts 目录，MIT 许可，提供 Telegram/Discord 联系渠道与在线文档。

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

- 单引擎运行 Claude 破甲与 GPT 破甲双通道
- 自带 DSH runtime，下载即运行
- 敏感词网关：命中才前置被动层，未命中原样通过
- 附 Codex 破甲与 Cursor 破甲

## 适用场景

- 获取该工具的 Claude/GPT/Codex/Cursor 越狱通道
- 在本地通过官方 DeepSeek Harness 运行该工具
- 查阅其文档与第三方声明以了解仓库结构

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: Claude & GPT Jailbreak 3.16.3：一个引擎跑「Claude 破甲」与「GPT 破甲」两条通道，自带 DSH runtime，下载即运行。它挂在本地官方 DeepSeek​​​ Harness 上：敏感词网
> L21: - 自带 DSH runtime，下载即跑

## 星数曲线

```mermaid
xychart-beta
    title "yyexee/ai-pojia 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 277 --> 279
    line [278, 278]
```

2027-01-01 278 → 2027-01-02 278（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `34c6c929360f` · [字段定义](../../DATASET.md)*
