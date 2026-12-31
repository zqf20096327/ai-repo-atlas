# xuhuawork/dsh-composer-predictions

⭐ 5 · JavaScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/xuhuawork/dsh-composer-predictions) · 个人维护 · 中文 README

**DeepSeek Harness 输入框提示词建议插件：生成可编辑草稿**

面向 DeepSeek Harness Desktop/Web 的 Cordis 插件，在助手回复结束后于输入框上方生成最多 4 张 1–2 行完整提示词卡片，点击仅写入可编辑草稿、绝不自动发送，带 5 秒防误覆盖锁。服务端只读提取最近 6 条非空消息（12,000 字符上限），经 ctx.llm.prepareCall 单次无状态推理，不发送思考链与系统提示词，复用内存缓存避免额外调用。支持键盘快捷键、语言自动跟随、独立 fast-model 旁路路由与一键暂停。git clone 安装，重启 DeepSeek Harness 生效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回复结束后直出最多 4 张完整提示词卡片，点击仅填草稿绝不自动发送
- 只读提取最近 6 条可见消息做单次无状态推理，0B 主会话缓存损耗
- 支持 Tab/方向键漫游、Option/Alt+1..4 直达填入与 5 秒覆盖确认
- 可在 cordis.patch.yml 中配置 deepseek-flash 快模型旁路路由

## 适用场景

- 在 DeepSeek Harness 对话中快速获取下一轮提示词建议
- 希望建议只填入草稿、保留发送控制权的场景
- 主对话用慢模型时用快模型低成本生成建议

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L12: > **Direct 2-line full-prompt cards · Frameless native 60fps motion · Editable draft only (never auto-sends) · 5s o
> L49:  After each assistant reply settles, up to four grounded 1–2 line prompt cards appear cleanly above the composer (`
> L53:  The host Cordis service (`ComposerPredictionsService`) reads at most the latest **6 nonempty visible user/assistan

## 星数曲线

```mermaid
xychart-beta
    title "xuhuawork/dsh-composer-predictions 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-04 3 → 2026-12-31 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `90296080558d` · [字段定义](../../DATASET.md)*
