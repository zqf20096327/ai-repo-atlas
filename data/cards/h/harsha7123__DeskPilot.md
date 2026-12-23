# harsha7123/DeskPilot

⭐ 6 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/harsha7123/DeskPilot) · 个人维护

**Windows 桌面 AI 代理：输入或语音驱动 Claude 操作电脑**

面向 Windows 10/11 用户的桌面代理：用户打字或语音下达指令，通过 Anthropic computer-use API 调用 Claude，读取 Windows 无障碍树按名称点击控件并直接填写文本框。本地路由在 Haiku/Sonnet/Opus 三档模型间按任务切换，含失败自动升级；简单命令（滚动、切标签页等）不经模型直接执行。提供 Drive/Dry-run/Guide 三模式、不可逆操作前确认、任务中断重试与断点恢复。需用户自备 Anthropic API key，Python 3.10+ 源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Windows 无障碍树按名称点击，执行前复核元素是否移动
- 本地毫秒级路由在 Haiku/Sonnet/Opus 间自动切换与升级
- Instant commands 简单命令无模型无 API 调用直接执行
- Drive/Dry-run/Guide 三模式由执行代码层强制实施

## 适用场景

- 用自然语言让代理在记事本、浏览器等应用中完成多步操作
- 语音口述指令让代理点击、输入并保存结果
- Dry-run 模式预览代理将执行的操作而不实际动作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: It runs on Claude through Anthropic's computer-use API, with your own Anthropic API key. **Auto** picks the model p
> L54: - **Accurate clicks.** Reads the Windows accessibility tree to click buttons, links and fields by name, and fills t

## 星数曲线

```mermaid
xychart-beta
    title "harsha7123/DeskPilot 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-23"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-18 5 → 2026-12-23 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `7cfd1073101f` · [字段定义](../../DATASET.md)*
