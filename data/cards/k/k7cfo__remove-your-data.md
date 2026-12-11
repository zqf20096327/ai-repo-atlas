# k7cfo/remove-your-data

⭐ 315 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/k7cfo/remove-your-data) · [官网](https://github.com/k7cfo/remove-your-data) · 个人维护

**免费自动向数据经纪人提交个人信息删除申请的 agent skill**

以 agent skill 形式分发的个人信息删除工具：用户把仓库 URL 粘贴进 Grok Bot、Claude Code、Codex、Cursor 等编码代理即可运行。引擎为约 9,388 行零依赖 Python 标准库 + SQLite 实现，覆盖加州 DROP（600+ 经纪人）、20 个美国州隐私法包及 GDPR/UK GDPR/PIPEDA/APP 流程，含多引擎搜索发现、自动填写 opt-out 表单、收件箱验证链接域名校验、10 类回复分类、法定期限时钟、五级升级流程与 90 天重新上架监控。支持最多 12 名家庭成员，全程本地运行、零遥测， Apache-2.0 许可，声明非法律建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 粘贴仓库 URL 即可在多种编码代理中运行，零依赖 Python + SQLite 引擎
- 加州 DROP 一份请求覆盖 600+ 注册经纪人，另有 20 个州法包与 GDPR/PIPEDA/APP 流程
- 10 类经纪商回复分类，验证链接须匹配经纪人官方域名，不自动发送政府 ID
- 本地 SQLite vault（chmod 600）、零遥测、可选 127.0.0.1 本地 Web 界面

## 适用场景

- 从 Spokeo、Whitepages、Radaris 等人物搜索网站删除自己的个人信息
- 一次扫描为最多 12 名家庭成员提交删除申请（含跨州时钟、未成年人监护申报）
- 替代付费订阅式删除服务，自己在本机行使法定删除权

## 场景标签

 · 领域:隐私/个人信息保护

## 证据(README 行号)

> L28: > Remove your personal information (and your entire family's) from people-search sites and data brokers automatical
> L83: The skill quietly detects whatever tools your AI host already has — browser, search, connected email, phone calling

## 星数曲线

```mermaid
xychart-beta
    title "k7cfo/remove-your-data 星数(近 21 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 122 --> 332
    line [139, 152, 171, 177, 178, 185, 192, 198, 203, 208, 216, 217, 218, 291, 300, 302, 305, 308, 311, 315, 315]
```

2026-11-14 139 → 2026-12-11 315（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `63ae8edcc4a3` · [字段定义](../../DATASET.md)*
