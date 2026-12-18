# AGENTS.md — `d:\dev` 多仓库工作区全局工程约束

## 1. 仓库职责与边界硬规定
- **`d:\dev\code\ts`**：现场采集调试台（`:8765`）与实时协议/算法运行时内核。**禁止存放训练脚本、批量评测报告、原始采集包或跨项目重复运维文档**；本地 `data/samples/ASH01202_20261214/` 仅作单元测试硬件冒烟样本保留。
- **`d:\dev\code\train-workbench`**：独立模型标注、PyTorch 训练、A/B 评测与发布工具仓（预留 `:8769`）。统一使用仓内 `.venv`（`uv` Python 3.12）执行训练脚本，通过 `src/ml_train/paths.py` 自动定位同级 `code/ts` 与 `research/mi1602-ltc-ml`；只有通过硬门禁检验的 `.onnx` 权重才能通过 `scripts/publish_models.py` 发布至 `code/ts`。
- **`d:\dev\code\sanjia`**：对外演示与单客户私有化三方核验平台（`:8768`）。前端严禁暴露硬件调试信息；内核与模型统一通过 `scripts/sync_core_from_ts.py` 从同级 `../ts` 只读同步，禁止反向依赖或修改 `ts` 运行时进程。
- **`d:\dev\code\swj`**：上位机项目预留仓位（未接入源码前勿提前执行 `git init`）。
- **`d:\dev\research\mi1602-ltc-ml`**：规范（`specs/`）、分级数据集（`datasets/`）与实验账本（`experiments/`）。
- **`d:\dev\ops\dev-infra`**：环境锁与初始化脚本（`env/`）、华为云 ECS × 阿里云 OSS 唯一权威部署手册（`cloud/`）、AI 规则模板（`ai-workflow/`）与静态历史归档（`archives/`）。

## 2. 留出集物理隔离铁律
- `d:\dev\research\mi1602-ltc-ml\datasets\holdout_eval\`（含 `ASH01202_20261216_135208` 及后续所有 `02_独立留出测试集`）**严禁进入 `train_batches/`、`annotations/` 或任何 `code/*/data/samples/`**，严禁参与预标注导出或训练采样。

## 3. 跨云部署、安全与 Windows 编码红线
- **跨云架构与上线流程**：唯一权威规范位于 [`ops/dev-infra/cloud/跨项目通用部署实战手册_华为云ECS与阿里云OSS.md`](ops/dev-infra/cloud/跨项目通用部署实战手册_华为云ECS与阿里云OSS.md)。华为云 ECS (`<ECS_PUBLIC_IP>`) 为唯一计算与反代主节点，阿里云仅作只读 OSS 存储；线上均通过 `build_linux.py` 白名单打包发布，非直接 `git pull`。
- **Windows PowerShell 5.1**：命令链用 `;` 配合 `$LASTEXITCODE` 检查（禁用 `&&`/`||`）；写入文件保持 UTF-8 无 BOM；远程执行多行脚本走 `cmd /c "ssh ... < script.py"`。
- **前端与 Python 兼容**：前端静/API/WS 使用无前导斜杠相对路径，更新必改 `?v=...`，禁用 `?.` 与 `??`（执行 `node --check`）；服务端源码兼容 Python 3.11（禁用 PEP 701 同引号/反斜杠 f-string）。
- **密钥与隐私**：严禁提交 `.env*`（`.env.example` 除外）、`*.db`、`*.bin`、`.venv*/` 或大体积 `.zip` 归档进 Git；严禁在代码、日志或前端透出真实手机号（`account`）等 PII。
