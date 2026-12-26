# SlowlyRIP/Dyn2IDA

⭐ 3 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/SlowlyRIP/Dyn2IDA) · 个人维护 · 中文 README

**逆向工程者的运行时标注工具：把动态调试结果同步到 IDA 并 AI 重命名**

Dyn2IDA 是面向 IDA Pro 的插件集合，连接 x64dbg 或 Cheat Engine 采集运行时 API 调用与解密字符串，以 ASLR 安全方式映射回 IDA，并可调用 OpenAI 兼容端点的 LLM 完成函数重命名、局部变量重命名、逐步 F5 伪代码注释，导出 .c 文件与 SUMMARY.md。无需编译，从 Releases 下载预构建压缩包，复制文件到插件目录即可；可选启动同步服务器接入任意 OpenAI 兼容端点，跳过则回退为直接同步。面向逆向工程教育、恶意软件分析等用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键从 x64dbg/Cheat Engine 捕获运行时 API 与解密字符串并同步回 IDA
- LLM 自动重命名函数与局部变量、写 F5 伪代码逐步注释
- 支持任意 OpenAI 兼容端点（DeepSeek/Ollama/LM Studio 等），可离线
- 可导出带注释的 .c 文件与 SUMMARY.md，一键无损撤销标注

## 适用场景

- 逆向混淆程序时免去手动搬运解密字符串与解析后的 API
- 对去符号的二进制做 AI 辅助自动标注
- 离线环境下用本地 Ollama 生成注释

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L14: > Click **one button** in x64dbg or Cheat Engine → Dyn2IDA automatically runs your target, captures runtime API cal
> L23: |AI function rename + usage summary + step comments|No|No|**Yes (OpenAI / DeepSeek / Ollama)**|
> L51: ### 3. Start the AI Sync Server (Optional, Zero `pip` Deps)

## 星数曲线

```mermaid
xychart-beta
    title "SlowlyRIP/Dyn2IDA 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `ac3f6f304e6d` · [字段定义](../../DATASET.md)*
