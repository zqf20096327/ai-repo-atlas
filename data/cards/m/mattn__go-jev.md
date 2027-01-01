# mattn/go-jev

⭐ 48 · Go · MIT · 推送 2026-11-20 · [GitHub](https://github.com/mattn/go-jev) · 个人维护

**给 Go 开发者的 TypeSafe Jev SDK 与 CLI：获取类型化决策结果**

Go SDK 封装 TypeSafe Jev API：发送 yes/no、choice、score 三类问题，返回概率、选项、加权分等类型化答案而非文本；SDK 不读取环境变量，通过 NewClient 的选项配置 API key、模型、端点、超时与重试。附带基于该 SDK 的 jev-cli 命令行工具，支持 UNIX 管道逐行判定、grep 过滤与 JSON 输出，可配置并发请求与退出码。也可指向本地 tensai 服务器使用同一 API。Linux/macOS/Windows 提供预编译二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类类型化问题（noul/choice/score）返回概率与评分而非文本
- jev-cli 支持 stdin 管道逐行判定、grep 过滤与 JSON/JSONL 输出
- 429/529 指数退避重试，预编译二进制覆盖三平台
- 兼容本地 tensai 服务器的相同 API 端点

## 适用场景

- 在 Go 服务中调用决策模型做文本意图判定
- 在 shell 管道中批量过滤符合条件的行
- 指向本地服务器运行同样的判定接口

## 场景标签

 · 领域:AI 应用/开发工具库

## 证据(README 行号)

> L5: Go SDK for TypeSafe Jev, a decision-only model
> L6: that returns typed answers (yes/no probability, choice, score) instead of
> L32: |`Client.Ask(ctx, state, q)`|one `Question` → `*Answer`|

## 星数曲线

```mermaid
xychart-beta
    title "mattn/go-jev 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-30", "2027-01-01"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-03 46 → 2027-01-01 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `18f449a774ef` · [字段定义](../../DATASET.md)*
