# `LTC-Guard`（`d:\dev`）多仓库工程架构总导航

本工作区对应 GitHub 私有治理父仓 [`keithwq/LTC-Guard`](https://github.com/keithwq/LTC-Guard)，按 **代码仓库群（`code/`） + 研究与实验仓库（`research/`） + 工具与基建仓库（`ops/`）** 三大域通过 `.gitmodules` 挂载 5 个独立私有子仓，确保线上交付代码轻量纯粹、训练实验数据与留出集物理隔离、环境运维与过程归档有统一落脚点。

> **详细 GitHub 地址与新机器检出指南**：见 [docs/REPO-REGISTRY.md](docs/REPO-REGISTRY.md) · **全局 AI 约束**：见 [AGENTS.md](AGENTS.md)

---

## 一、全局目录结构与仓库清单

```text
d:\dev\                                    # [父仓] keithwq/LTC-Guard
├── README.md                              # 本文件：工作区全景导航与端口/环境速查
├── AGENTS.md                              # 全局 AI 助手工程红线与跨仓流转规范
├── .gitmodules                            # 子仓挂载配置（与 GitHub ltc-* 私有仓一一对应）
├── docs\REPO-REGISTRY.md                  # 仓库台账与新机器 --recurse-submodules 检出指引
├── code\                                  # 【一、代码仓库群】独立可运行软件项目
│   ├── ts\                                # 1. MI1602 测试采集台 + 推理内核（:8765 → keithwq/ltc-ts）
│   ├── train-workbench\                   # 2. 模型训练与门禁发布工作台（:8769 → keithwq/ltc-train-workbench）
│   ├── sanjia\                            # 3. 长护险“三假”三方核验平台（:8768 → keithwq/ltc-sanjia）
│   └── swj\                               # 4. 上位机项目代码仓预留槽位
├── research\                              # 【二、研究仓库】规范、实拍数据集、真值与实验账本
│   └── mi1602-ltc-ml\                     # 采集规范 / 训练集与留出集 / 实验报告（→ keithwq/ltc-research-ml）
└── ops\                                   # 【三、工具与基建仓库】环境安装、跨云运维与静态归档
    └── dev-infra\                         # 依赖锁与脚本 / 华为云阿里云手册 / 归档（→ keithwq/ltc-dev-infra）
```

---

## 二、端口与服务入口对照表

| 仓库 | 服务定位 | 本地端口 | 公网入口（华为云 ECS `<ECS_PUBLIC_IP>`） |
| :--- | :--- | :---: | :--- |
| **`code/ts`** | 内部硬件联调、现场 `.bin` 采集录制与算法调试台 | `127.0.0.1:8765` | `https://anqiaokj.com/ts/` |
| **`code/sanjia`** | 医保 / 商保 / 服务商三方核验演示与私有化交付底座 | `127.0.0.1:8768` | `https://anqiaokj.com/sanjia/` |
| **`code/train-workbench`** | 离线数据预标、PyTorch 训练、A/B 评测与 ONNX 发布（第二步接入 Web UI） | `127.0.0.1:8769`（预留） | 仅本地工作台使用 |

---

## 三、双 Python 环境分工与重建命令

| 适用仓库 | Python 运行时 | 核心依赖 | 重建 / 自检命令 |
| :--- | :--- | :--- | :--- |
| **`code/ts`** / **`code/sanjia`** | 全局 `Python 3.14.3` | `aiohttp`, `numpy`, `pillow`, `onnxruntime` | `python -c "import aiohttp, numpy, PIL, onnxruntime; print('OK')"` |
| **`code/train-workbench`** | `code/train-workbench/.venv` (`uv` Python `3.12.12`) | `torch==2.15.0+cpu`, `onnx`, `onnxscript`, `onnxruntime` | `powershell -ExecutionPolicy Bypass -File d:\dev\ops\dev-infra\env\setup_envs.ps1` |

---

## 四、跨仓库数据与模型流转闭环

```text
[code/ts 采集 .bin] ──▶ [research/mi1602-ltc-ml/datasets/{train_batches, holdout_eval, annotations}]
                                  │
                                  ▼  (读取训练集/标注，严禁触碰 holdout_eval)
                      [code/train-workbench] ──(输出候选权重 & A/B 报告)──▶ [research/.../experiments/]
                                  │
                                  ▼  (6 项硬门禁全部通过 → scripts/publish_models.py)
                      [code/ts/src/thermal_kit/analytics/models/*.onnx]
                                  │
                                  ▼  (自动触发 code/sanjia/scripts/sync_core_from_ts.py)
                      [code/sanjia/src/sanjia/core/]
```

## 五、常用校验与同步命令速查

```powershell
# 1. 全量单元测试
python -m unittest discover -s d:\dev\code\ts\tests_unit -v
d:\dev\code\train-workbench\.venv\Scripts\python.exe -m unittest discover -s d:\dev\code\train-workbench\tests_unit -v
python -m unittest discover -s d:\dev\code\sanjia\tests_unit -v

# 2. 校验候选 ONNX 权重并一键发布到 code/ts 与 code/sanjia
d:\dev\code\train-workbench\.venv\Scripts\python.exe d:\dev\code\train-workbench\scripts\publish_models.py

# 3. 单独从 code/ts 同步纯内核与模型到 code/sanjia
python d:\dev\code\sanjia\scripts\sync_core_from_ts.py
```
