# hulibuld/dsh-get-it-for-free

⭐ 43 · JavaScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/hulibuld/dsh-get-it-for-free) · [官网](https://www.npmjs.com/package/dsh-get-it-for-free) · 个人维护 · 中文 README

**把免费/签到型大模型账号渠道接入 DeepSeek Harness 的插件**

DeepSeek Harness（DSH）插件，将华为云 CodeArts、腾讯 WorkBuddy/CodeBuddy、Qoder、TRAE、Raccoon、LobsterAI、MiniMax、ZCode、讯飞 Loomy 等约 18 个账号渠道接入宿主，模型以普通 provider 出现在模型选择器。提供账号看板（登录/签到/启停）、按渠道的模型池探测与每日目录同步、可从桌面端只读导入登录态，并内置 OpenAI 兼容的本机 API 网关与转发端口。纯本地运行、无遥测，凭据只存本机；需 Node 22.19+/24+ 与 DSH 0.3.0-rc.1 以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持约 18 个免费/签到型账号渠道，含每日自动签到与补跑
- 模型池定时探测可用模型并每日与上游目录比对增删
- 内置 OpenAI 兼容本机网关（127.0.0.1:8326/v1）与 OpenAI/Anthropic 兼容转发端口
- 可选调用本机已登录的 codebuddy / agy CLI 作为第二条通道

## 适用场景

- 用自己的免费账号给 DSH 接入多家模型渠道并每日签到领额度
- 在模型选择器里统一管理多渠道可用模型与开关
- 通过本机网关把渠道模型暴露给本机或局域网其他客户端

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: 把免费、签到型的大模型账号渠道接进 DeepSeek。设置里登录账号、每日签到、同步可用模型池，模型以普通 provider 出现在模型选择器里。
> L14: 然后在 profile 的 `dsh.profile.bundles` 里加上名字，重启 DSH，界面部分刷新页面。`cordis.patch.yml` 由 bundle 层自动合并，不用手改。

## 星数曲线

```mermaid
xychart-beta
    title "hulibuld/dsh-get-it-for-free 星数(近 18 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 17 --> 45
    line [19, 21, 23, 24, 25, 26, 27, 30, 31, 33, 35, 36, 37, 38, 39, 41, 42, 43]
```

2026-11-28 19 → 2026-12-27 43（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `fb9cb4e41aff` · [字段定义](../../DATASET.md)*
