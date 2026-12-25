# PerryLink/dsh-composer-history

⭐ 22 · TypeScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/PerryLink/dsh-composer-history) · [官网](https://www.npmjs.com/package/dsh-composer-history) · 个人维护

**给 DSH Web 作曲器提供终端式输入历史召回的插件**

面向 DeepSeek Harness Web GUI 的纯前端社区插件：在浏览器内监听作曲器按键，提供边缘优先的方向键历史召回、未发送草稿与光标位置暂存还原、Ctrl+R 增量反向搜索、localStorage 持久化、片段/模板库与复用统计，并感知会话压缩摘要。所有结果仅写入草稿框，不代发消息；仅声明 browser:local-storage 权限。通过 dsh 命令安装，要求 DSH 0.3.x 与 Node >=24.9。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 边缘优先 ArrowUp/Down 召回，暂存并还原草稿与光标位置
- Ctrl+R 增量反向搜索，localStorage 持久化跨刷新保留
- 片段/模板库支持 {{workspace}} 等变量展开与复用统计
- 识别压缩摘要并以 /compact 提示，支持版本化 JSON 备份导入导出

## 适用场景

- 在 DSH Web 输入框像终端一样按 ↑ 找回历史提示词
- 多行编辑时不误触历史，写一半的内容不丢失
- 跨浏览器或跨设备迁移历史、片段与模板库

## 场景标签

 · 领域:开发者工具/AI agent 客户端插件

## 证据(README 行号)

> L13: > 社区插件，与 DeepSeek 官方无关。唯一上游仓库：PerryLink/dsh-composer-history（Gitee 镜像）。
> L23: `dsh-composer-history` 是面向 DeepSeek Harness Web GUI 作曲器的纯前端输入历史插件。它在不改动会话发送机制的前提下，提供边缘优先的 `ArrowUp` / `ArrowDown` 历
> L81: DSH `>=0.3.0-rc.4 <0.4.0-0` · Node `>=24.9.0 <25` · 客户端 `web` · 协议 `harness-profile` · 许可证 `Apache-2.0`

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-composer-history 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-26 22 → 2026-12-25 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `02be6e875692` · [字段定义](../../DATASET.md)*
