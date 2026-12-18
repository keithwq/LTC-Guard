# `LTC-Guard` 仓库台账与检出指引（`REPO-REGISTRY`）

本父仓（[`keithwq/LTC-Guard`](https://github.com/keithwq/LTC-Guard)）参照 `CareSys` 父子仓治理结构，通过 `.gitmodules` 将本地三层目录树与 GitHub 统一 `ltc-*` 私有子仓一一绑定。

## 1. GitHub 私有仓库总表

| 本地路径 | 类别 | GitHub 仓库 | 可见性 | 端口 / 环境 | 职责说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/`（父仓） | 治理父仓 | `https://github.com/keithwq/LTC-Guard` | Private | — | 全局导航、`AGENTS.md`、`.gitmodules` 子仓版本固定 |
| `code/ts` | 代码仓 | `https://github.com/keithwq/ltc-ts` | Private | `:8765` / 全局 Py3.14 | MI1602 热像现场采集调试台 + 协议与推理内核（原 `keithwq/ts` 改名） |
| `code/train-workbench` | 代码仓 | `https://github.com/keithwq/ltc-train-workbench` | Private | `:8769` 预留 / `.venv` (`uv` Py3.12) | 模型预标注、PyTorch 训练、A/B 评测与 ONNX 门禁发布 |
| `code/sanjia` | 代码仓 | `https://github.com/keithwq/ltc-sanjia` | Private | `:8768` / 全局 Py3.14 | 长护险“三假”确定性评估与三方核验平台 |
| `code/swj` | 预留槽位 | — | — | — | 上位机软件代码仓预留位（未初始化空 `.git`） |
| `research/mi1602-ltc-ml` | 研究仓 | `https://github.com/keithwq/ltc-research-ml` | Private | — | 现场采集/训练验收规范、训练集与留出集台账（`.bin` 不入库）、评测报告 |
| `ops/dev-infra` | 基建仓 | `https://github.com/keithwq/ltc-dev-infra` | Private | — | 环境依赖锁、`setup_envs.ps1`、华为云×阿里云唯一部署手册、原厂归档 |

## 2. 新开发机一键检出与环境初始化

```powershell
# 1. 连带 5 个子仓一次检出
git clone --recurse-submodules https://github.com/keithwq/LTC-Guard.git d:\dev

# 2. 校验全局 Python 3.14 运行时并重建 code/train-workbench/.venv (Python 3.12)
powershell -ExecutionPolicy Bypass -File d:\dev\ops\dev-infra\env\setup_envs.ps1
```

## 3. 子仓更新同步父仓指针约定

当任意子仓有新提交并推送到 `origin/main` 后，若需刷新父仓固定版本指针：

```powershell
git -C d:\dev add code/ts code/train-workbench code/sanjia research/mi1602-ltc-ml ops/dev-infra
git -C d:\dev commit -m "chore: bump submodule pointers"
git -C d:\dev push
```
