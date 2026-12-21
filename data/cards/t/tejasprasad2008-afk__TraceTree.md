# tejasprasad2008-afk/TraceTree

⭐ 45 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/tejasprasad2008-afk/TraceTree) · [官网](https://tracetree-sigma.vercel.app/) · 个人维护

**可疑包运行时行为沙箱分析工具，生成行为树与恶意判定**

TraceTree 在隔离的 Docker 沙箱中安装并运行目标包，通过 strace 捕获系统调用，解析后构建 NetworkX 有向行为图，结合 8 种行为签名、5 种时序模式、严重度加权评分与 RandomForest/IsolationForest 模型输出三态判定（CLEAN/NEEDS_REVIEW/MALICIOUS）。支持 PyPI、npm、DMG、EXE 四类目标，附带 FastAPI Workbench 仪表盘与 JSON/SARIF 行为回执导出。eBPF 采集仅在 Linux aarch64 验证，判定与评分声明为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 沙箱内执行目标并用 strace 捕获全量系统调用，构建进程/文件/网络有向行为图
- 8 种行为签名与 5 种时序模式检测（反弹 shell、容器逃逸、凭据窃取、DNS 隧道等）
- RandomForest 10 特征向量判定，无训练模型时回退到 IsolationForest
- 离线验证器通过 macOS 辅助功能/CDP 自动探索应用 UI 并关联内核套接字检测外传

## 适用场景

- 在信任并安装陌生 PyPI/npm 包之前做运行时行为审查
- 分析 DMG/EXE 安装包中的脚本与二进制行为
- 为 AI agent 自动安装包的流程增加审核门禁

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L47: 4. **Leg 4: ML Anomaly Detection (The Intuition)** — A custom-trained Random Forest model (trained on a small, repr
> L79: 7. **ML** (`ml/detector.py`) — Extracts a 10-feature vector from the graph and parsed data. Uses a RandomForestClas

## 星数曲线

```mermaid
xychart-beta
    title "tejasprasad2008-afk/TraceTree 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-12-04", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-21"]
    y-axis "stars" 42 --> 46
    line [43, 44, 45, 44, 45, 45]
```

2026-11-22 43 → 2026-12-21 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `c33a8a1359b1` · [字段定义](../../DATASET.md)*
