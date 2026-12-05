# LISAooo1234/Bunny-Byte

⭐ 14 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/LISAooo1234/Bunny-Byte) · 个人维护 · 中文 README

**终端里的本地 coding agent：改完跑测试、回答对账、每轮可撤销**

以 Python 编写的终端（TUI/REPL/CLI）coding agent，运行时负责验证而非依赖模型自述：交卷前执行项目自身测试并给出 ✓/✗ 回执，回合结束时将回答与执行记录逐条对账，提供 /undo、/diff、/rollback、replay 等撤销与重放机制。支持 OpenAI 兼容与 Anthropic 兼容接口，DeepSeek 开箱即用，也可接任意网关或本地模型。附带密钥遮蔽、控制面/依赖/测试篡改守卫、sandbox 与每轮花费上限，可用 pipx/uv 安装或从源码运行。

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

- 运行时验证：改完真实执行项目测试并输出回执，--require-verified 要求测试覆盖当前文件内容
- 回答与本回合记录逐条对账，对不上会标出
- /undo /diff /rollback /fork 与 bunny replay 的撤销/重放机制
- 密钥遮蔽、依赖守卫、测试篡改守卫与 bubblewrap sandbox 等安全边界

## 适用场景

- 在终端里让 AI 修复失败的测试并要求真实验证通过
- 脚本和 CI 中以 JSON 输出与退出码集成自动化修码流程
- 需要可撤销、可重放、可审计的 AI 代码修改工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L8: **跑在终端里的本地 coding agent，重点在“可信”：改了什么看得见，说做完得有证据**
> L23: 支持 OpenAI 兼容和 Anthropic 兼容两种接口，DeepSeek 开箱即用，也可以接任何网关或本地模型。
> L30: pipx install git+https://github.com/LISAooo1234/Bunny-Byte.git

## 星数曲线

```mermaid
xychart-beta
    title "LISAooo1234/Bunny-Byte 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2026-12-05 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `01f0d6b9b5ba` · [字段定义](../../DATASET.md)*
