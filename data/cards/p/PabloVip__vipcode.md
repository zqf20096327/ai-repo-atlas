# PabloVip/vipcode

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/PabloVip/vipcode) · [官网](https://www.npmjs.com/package/vipcode) · 个人维护

**西班牙语终端免费 AI 编程代理，20 多家免费模型自动切换**

vipcode 是运行于终端的编程代理（AGPL-3.0，macOS/Linux/Windows，Node.js 22+）：用户用自然语言描述任务，它读取代码、提出修改、经确认后应用，并可执行命令、运行测试和联网查询。默认无需密钥即接入允许匿名访问的提供商（Kilo Gateway、OVHcloud、LLM7、Pollinations），配免费密钥后额度更高；模型达到限额、失败或响应缓慢时自动切换到下一个。安全机制包括编辑/执行/联网前确认、限制在项目目录内、/undo 回滚，以及每日检查免费模型可用性的目录监控。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需密钥或注册即可运行，内置免费提供商接入
- 模型限额/失败/超时时自动切换到另一模型或提供商
- 支持本地运行时（Ollama、LM Studio、llama.cpp）自动检测
- MCP 服务器、Agent Skills 格式、子代理并行与 headless 模式（vipcode run）

## 适用场景

- 在终端里用自然语言修 bug、改功能、解释代码
- 零成本使用多家免费 LLM 额度编写代码
- 让 AI 教学代理逐步指导你自己完成修改

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **El agente de programación para la terminal que no te cuesta nada.**
> L17: Escribe lo que quieres hacer («arregla el test que falla», «añade un botón de exportar», «explícame este fichero») 
> L21: - **💸 Gratis de verdad.** Solo usa modelos gratuitos: nunca pagas nada (salvo que tú pongas una clave de pago, como

## 星数曲线

```mermaid
xychart-beta
    title "PabloVip/vipcode 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-27", "2026-12-29"]
    y-axis "stars" 15 --> 19
    line [16, 17, 18, 18]
```

2026-11-30 16 → 2026-12-29 18（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `11ccf2472533` · [字段定义](../../DATASET.md)*
