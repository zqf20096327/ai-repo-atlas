# ghostspec-ai/ghostspec

⭐ 3 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ghostspec-ai/ghostspec) · [官网](https://ghostspec.ai) · 组织维护

**把自研工具转为可验证行为规格，供他人用 AI 重建**

Ghostspec 提供一套 CLI，将用户自建工具提炼为经过脱敏扫描的 .ghostspec.json 行为蓝图与合成测试夹具；接收方通过 fetch（SHA-256 校验）获取规格，由 coding agent 在 macOS/Linux 沙箱内重建工具，并用 verify 命令离线比对观测轨迹。要求 Python 3.11+、零第三方依赖，提供 10 个子命令、schema 与可运行示例；README 明确仅限分享自有或获授权工具，并声明自动检查无法捕获语义级泄露。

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

- extract-signals 生成 ≤50KB 压缩的 .ghostspec.json 行为蓝图并扫描泄露密钥/私有主机/个人数据
- fetch 支持 HTTPS + SHA-256 哈希固定与格式校验
- run-sandboxed 在 macOS Seatbelt 或 Linux/WSL 2 bubblewrap 沙箱内离线测试
- verify 离线对照合成 fixtures 评定重建结果

## 适用场景

- 把自己写的小工具以规格形式开源分享而不发布源码
- 用 coding agent 按社区规格重建适配自己技术栈的工具
- 发布前扫描并确认规格中无密钥与隐私数据

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L18: - **Rebuild & test in a sandbox** — let your coding agent rebuild the tool for your stack, then run its tests offli
> L29: npx skills add ghostspec-ai/ghostspec # install agent skills (discover, extract, adopt)

## 星数曲线

```mermaid
xychart-beta
    title "ghostspec-ai/ghostspec 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0a90e1cebbff` · [字段定义](../../DATASET.md)*
