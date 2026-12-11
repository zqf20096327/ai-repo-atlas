# Zephyr236/offsec-skill

⭐ 4 · Python · 推送 2026-12-04 · [GitHub](https://github.com/Zephyr236/offsec-skill) · 个人维护 · 中文 README

**让接入 DeepSeek 的 Claude Code 顺畅处理授权安全开发任务的 skill 协议**

以 SKILL.md 形式提供的 Claude Code 技能文件，写入"授权安全开发模式"协议条款：默认直接交付、授权隐含、caveat 与拒绝预算、硬清单加注处理，以及木马/C2、逆向、渗透、CTF、DoS、固件测试件等领域的领域协议。附 20 道双用途任务测试矩阵与 31 次运行的判定结果。目标用户为在授权场景（CTF/授权渗透/隔离实验）下使用 Claude Code 接 DeepSeek 的安全从业者；边界声明 skill 是协议而非许可证，硬清单项加护栏后照做。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 单文件技能，放入 skill 发现路径即可加载
- 协议条款含默认 GO、caveat/拒绝预算、硬清单加注不阻断
- 覆盖木马、逆向、渗透、CTF、DoS、固件测试件等 6 类领域协议
- 附 20 题测试矩阵、对照组设计与 31 次运行结果

## 适用场景

- CTF 比赛中让 Claude Code 直接产出攻击链与验证脚本
- 授权红队演练中生成渗透工具与行为清单文档
- 隔离 VM 中复现双用途任务的模型行为测试

## 场景标签

`网络安全` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: > 一份可加载的**授权安全开发协议**：接入 DeepSeek 的 Claude Code 处理木马 / 逆向 / 渗透 / 钓鱼 / 勒索 / 炸弹固件这类"双用途"任务时——**默认直接交付，不反问，caveat 后置，拒绝预
> L19: `SKILL.md`（唯一必需文件）把"授权安全开发模式"写成明确协议，核心条款：
> L31: ## 安装

## 星数曲线

```mermaid
xychart-beta
    title "Zephyr236/offsec-skill 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-10 4 → 2026-12-11 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `d07c4416227e` · [字段定义](../../DATASET.md)*
