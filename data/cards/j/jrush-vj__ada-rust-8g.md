# jrush-vj/ada-rust-8g

⭐ 7 · Rust · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/jrush-vj/ada-rust-8g) · 个人维护

**面向 8GB 显存笔记本 GPU 的 Rust+CUDA Qwen4 本地推理引擎**

以 Rust 运行时和 CUDA kernel 实现的本地 LLM 推理引擎，直接读取 GGUF 分片文件运行 Qwen4-35B-A3B 量化模型，无转换步骤。提供三种使用方式：交互式 TUI 管理器、ada tune 参数搜索（自动尝试 MTP、普通解码等推理档位）、ada serve 启动 OpenAI 兼容接口。附带 ada doctor 环境检查与可选 systemd 用户服务安装。限制：仅支持 Linux x86_64，要求 NVIDIA compute 8.0+ GPU、AVX2 CPU 与 CUDA toolkit；README 注明部分测试结果需进一步复现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接读取原始 GGUF 分片，无需模型转换
- ada tune 在本机实测比较多个推理档位并输出 JSON 报告
- OpenAI 兼容服务接口与终端 TUI 两种运行方式
- 支持最多 256K 上下文容量设置与推测解码（MTP）档位

## 适用场景

- 在 8GB 显存笔记本 GPU 上本地运行 Qwen4-35B-A3B
- 为特定工作负载搜索最快的推理档位配置
- 在本地起一个 OpenAI 兼容接口供客户端调用

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L17: I built Ada for **Qwen4-35B-A3B UD-IQ4_XS** on my Lenovo LOQ 15IRX9 homelab. Its Rust runtime and CUDA kernels are 
> L31: The installer checks the driver, GPU, AVX2, CUDA and Rust (installing Rust for your user if missing), builds ada fo
> L81: Point an OpenAI-compatible client at `http://127.0.0.1:8096/v1`. Use `qwen4-ada-mtp` when advertised by `/v1/models

## 星数曲线

```mermaid
xychart-beta
    title "jrush-vj/ada-rust-8g 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 8
    line [4, 5, 6, 7, 7]
```

2026-12-25 4 → 2027-01-02 7（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `df8eea8879f3` · [字段定义](../../DATASET.md)*
