# Coff0xc/sahara

⭐ 9 · Go · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Coff0xc/sahara) · [官网](https://github.com/Coff0xc/sahara#poc) · 个人维护 · 中文 README

**安全团队的 AI-aware 蜜罐：观测自主 AI 代理与攻击者**

面向安全团队的防御性蜜罐，部署合成 HTTP、SSH、MCP 与 OpenAI 兼容诱饵，捕获工具调用、prompt 覆盖尝试与种植凭据的复用。证据以 Fernet 加密封存并带完整性校验，hub-node 架构支持 1 个控制中心与最多 20 个 Linux 节点跨节点关联种植凭据的使用链路。产出 ATT&CK 风格标签与 HMAC 签名的调查包；README 明确说明 suspected_agent 等标签仅是调查线索，不构成对 AI 身份的判定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP/SSH/MCP/Fake OpenAI API 四类诱饵及 Redis/FTP/MySQL/SMTP 低交互监听
- 加密 SQLite outbox 与种植凭据跨节点链路关联
- hub 存摘要、节点不持管理令牌，Workbench 输出 HMAC 签名调查包
- 单一 Go 二进制与 distroless 镜像分发

## 适用场景

- 在自有 Linux VM 上部署诱饵观测 AI 代理的工具调用行为
- 追踪一枚种植凭据是否在其他节点被复用
- 为 web/SSH/模型 API 的攻击会话导出可验证的调查包

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: Sahara is a **defensive, AI-aware honeypot** for observing autonomous AI agents and other attackers. It exposes syn
> L36: |“Drop-in Cowrie / T-Pot / OpenCanary”|Different product. No Elastic stack, no community hpfeeds, no real command e
> L45: If you need a multi-protocol appliance with Elastic, use T-Pot. If you need a high-interaction SSH proxy to a real 

## 星数曲线

```mermaid
xychart-beta
    title "Coff0xc/sahara 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-24", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 10
    line [4, 5, 7, 8, 9, 9]
```

2026-12-19 4 → 2027-01-02 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `014b072a4f0a` · [字段定义](../../DATASET.md)*
