# everhush/nixship

⭐ 7 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/everhush/nixship) · 个人维护

**给自托管开发者的 Nix flake 应用部署控制台**

基于 Nix flakes 的自托管部署平台：连接 GitHub 或 Harbur 仓库，选择 flake 应用后从仪表盘部署，支持日志跟踪、零 downtime 发布切换、发布保留与回滚、LAN 端口访问及可选 Cloudflare 隧道。可选 AI 助手通过 OpenAI 兼容模型读取实时状态并提出带哈希绑定的变更计划，人工批准后才执行确定性代码。要求目标机器已有 Nix 安装，仅面向受信任仓库，非不受信代码沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GitHub push 自动部署与 Harbur merge 事件部署
- 零 downtime 发布：健康检查通过后才切换路由
- 审批门控 AI 助手：计划绑定 SHA-256 哈希，变更实现不经模型调用
- 环境变量静态加密，支持 Cloudflare 快速/命名隧道

## 适用场景

- 在自己的电脑或服务器上托管个人网站与内部工具
- 从 GitHub 仓库自动部署并管理预览与生产发布
- 本地网络内分享应用或经 Cloudflare 隧道公开访问
- 用 AI 助手辅助规划部署变更并由人工批准执行

## 场景标签

 · 领域:开发运维/部署平台

## 证据(README 行号)

> L3: Deploy, host and manage web applications on your own computer or server with Nix Ship, a self-hosted deployment plat
> L33: |**Approval-gated AI assistant**|An optional OpenAI-compatible model can answer from live state and propose typed o
> L9: - Developers who want to host personal projects without a separate managed deployment platform.

## 星数曲线

```mermaid
xychart-beta
    title "everhush/nixship 星数(近 6 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 8
    line [3, 4, 3, 5, 7, 7]
```

2026-12-21 3 → 2027-01-01 7（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `06ee522a1472` · [字段定义](../../DATASET.md)*
