# nicremo/gguf-check

⭐ 17 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nicremo/gguf-check) · 个人维护

**扫描本地 LLM 模型文件中隐藏恶意内容的只读离线工具**

跨平台（macOS/Linux/Windows）安全扫描脚本，检查 GGUF、Safetensors、PyTorch/Pickle、ONNX、Keras、HDF5、Ollama 清单/模板等本地模型文件的结构异常、危险模板与已知 IOC，不加载不执行任何模型。以交互式全屏 TUI 提供三种扫描模式与 Hugging Face 远程仓库检查，也可经 CLI 在脚本/CI 中使用并导出 JSON/HTML 报告。零 pip 依赖，仅要求 Node.js 16+ 与 Python 3.8+。README 自述为实验性质，无法保证检测所有后门。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% 只读且离线：不加载/运行任何模型或 pickle 载荷，本地扫描零网络调用
- 覆盖 GGUF v2/v3 全部 36 种张量类型及多种格式的结构检查与 SHA-256 IOC 匹配
- 交互式 5 步 TUI 与 CLI 双模式，含退出码规范便于 CI/脚本集成
- 云盘安全：不触发 iCloud/OneDrive 占位文件下载

## 适用场景

- 下载/运行本地 GGUF 模型前检查是否含恶意模板或异常结构
- 定期扫描本机 AI 应用文件夹与宿主机持久化痕迹
- 在 CI/脚本中用 CLI 模式批量检查模型文件并按退出码处理

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Cross-platform security scanner for local AI models (macOS, Linux, Windows). Inspects **GGUF**, **Safetensors**, **P
> L9: - **100% read-only & offline:** Never loads, runs, or executes any AI model, chat template, or pickle payload. Zero 
> L63: - **GGUF (v2/v3, all 36 active GGML tensor types):** Header padding, inter-tensor gaps, trailing overlays behind th

## 星数曲线

```mermaid
xychart-beta
    title "nicremo/gguf-check 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-24"]
    y-axis "stars" 3 --> 18
    line [4, 6, 8, 9, 11, 13, 16, 17, 17]
```

2026-12-03 4 → 2026-12-24 17（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `90c4cc268373` · [字段定义](../../DATASET.md)*
