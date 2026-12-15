# trefeon/pi-zcode-provider

⭐ 3 · TypeScript · MIT · 推送 2026-11-14 · [GitHub](https://github.com/trefeon/pi-zcode-provider) · 个人维护

**让 OMP/Pi 编码代理直接使用 ZCode/Z.ai 套餐的插件**

面向 Oh My Pi（OMP）与 pi 编码代理的 provider 扩展：将用户的 ZCode / Z.ai Start Plan 接入这两个代理工具，无需运行 ZCode 桌面应用。机制包括：从环境变量或本机钥匙串解密读取 JWT 凭证、同步 ZCode 版本与在线模型规格、按套餐余额过滤可用模型、定时自动领取促销 token（含验证码处理）、插件自更新；提供 /zcode 系列命令与 CLI。README 注明协议逆向自桌面版流量，Z.ai 可能随时变更或限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免运行 ZCode 桌面应用，直接接入 Start Plan API
- 本地钥匙串/Windows 凭据管理器解密读取 JWT 凭证
- 自动同步版本与模型规格，按套餐余额过滤可用模型
- 自动领取促销 token，支持 CLI 与 /zcode 命令

## 适用场景

- 在 OMP/pi 编码代理中使用已购的 Z.ai Start Plan
- 管理 ZCode 套餐余额与促销 token 领取
- 多机环境下免桌面应用配置凭证

## 场景标签

 · 领域:AI 编码工具/模型接入

## 证据(README 行号)

> L3: OMP/Pi extension: use your **ZCode / Z.ai Start Plan** directly in Oh My Pi and pi — no running ZCode desktop app or
> L9: |Direct Start Plan API|✅|❌ (Coding Plan key only)|❌ (bridges `zcodex` daemon)|❌ (Coding Plan key only)|

## 星数曲线

```mermaid
xychart-beta
    title "trefeon/pi-zcode-provider 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-13 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1238a682b6ac` · [字段定义](../../DATASET.md)*
