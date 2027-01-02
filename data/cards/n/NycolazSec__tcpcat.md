# NycolazSec/tcpcat

⭐ 13 · Go · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/NycolazSec/tcpcat) · [官网](https://tcpcat.io) · 个人维护

**外部视角服务器端口扫描器，离线 AI 解释开放端口并给出修复**

用 Go 编写的单二进制网络扫描器：从外部视角执行 SYN/connect/UDP 扫描与服务、版本、OS 检测，并将 CVE（OSV/Vulners、CISA KEV/EPSS）关联到端口。用户以 YAML 声明应暴露范围，工具在 CI 中校验实际暴露并以退出码与 SARIF 报告偏差；每次发现生成 Ed25519 签名证据，可用 replay 确认修复。内置离线 AI（无云调用）对每个开放端口生成解释与修复顺序，并提供 MCP 服务器供 AI 助手调用扫描。IDS/IPS 变体选项已标记弃用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线 AI 解释每个开放端口：是什么、为何重要、如何关闭（--ai/--ai-deep）
- YAML 暴露策略校验，CI 中以退出码与 SARIF 输出失败项
- Ed25519 签名证据包与 tcpcat replay 修复验证
- eBPF/AF_XDP 内核旁路扫描引擎与沙箱化 WASM 检测脚本

## 适用场景

- 盘点自己服务器上意外开放的端口与真实生效的 CVE
- 在 CI 中强制执行团队声明的暴露策略
- 修复后用签名证据与 replay 证明端口已关闭
- 让 Claude Code/Cursor 等 MCP 客户端在授权范围内执行扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L27: **tcpcat looks at your servers from the outside, the way an attacker would. It
> L74:  An AI that explains
> L165: **tcpcat** checks what the servers and networks you are responsible for expose. Under the hood it is a complete ne

## 星数曲线

```mermaid
xychart-beta
    title "NycolazSec/tcpcat 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-04 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `389529beaae7` · [字段定义](../../DATASET.md)*
