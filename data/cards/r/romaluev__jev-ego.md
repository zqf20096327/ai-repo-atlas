# romaluev/jev-ego

⭐ 21 · TypeScript · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/romaluev/jev-ego) · 个人维护

**面向 ego lite 的 TypeScript 浏览器 agent CLI**

基于 ego lite 浏览器与 CDP 的浏览器 agent 工具：给定自然语言目标后，由编码 agent 或 Jev 在带编号的元素表上选择 CLICK/TYPE_TEXT/SELECT 等操作，每步合并为一次 TypeSafe 请求。提供 serve/observe/act/suggest/step/run 等 CLI 命令，置信度低于阈值时挂起并交还用户处理。仅支持 macOS 且需安装 ego lite、Node 20+、pnpm 与 API key；上传、iframe、shadow DOM 等场景不在覆盖范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每步合并操作与目标为一次 TypeSafe 网络请求
- 无截图循环：基于结构化元素表的观测与执行
- 低置信度 handoff 机制：不执行并返回原因与候选方向
- serve 守护进程复用会话，22 个本地离线测试用例

## 适用场景

- 让本地编码 agent 通过 CLI 驱动浏览器完成页面操作
- 在 Google Flights 等页面按目标搜索并核对结果
- 需要逐步确认的浏览器自动化，低置信度时人工接管

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: TypeScript **browser agent** for ego lite — Jev Ultrafast's indexed action space, without Chrome, Playwright, or Bro
> L7: **Who it's for.** Every local agent and harness on this machine. Default browser is ego lite through `jev-ego`. Not 

## 星数曲线

```mermaid
xychart-beta
    title "romaluev/jev-ego 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-09", "2026-12-12", "2026-12-24"]
    y-axis "stars" 16 --> 22
    line [17, 19, 20, 21, 21]
```

2026-11-25 17 → 2026-12-24 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a441e35dd7e8` · [字段定义](../../DATASET.md)*
