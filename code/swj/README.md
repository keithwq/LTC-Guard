# `swj` — 上位机代码仓库预留槽位

本目录位于 `d:\dev\code\swj`，作为公司 **上位机软件（`swj`）** 的独立代码仓库槽位预留，与以下项目仓库平级：

- `d:\dev\code\ts`：MI1602 热像测试与采集工作台（`:8765`）
- `d:\dev\code\train-workbench`：模型训练、标注与验收发布工作台（`:8769` 预留）
- `d:\dev\code\sanjia`：长护险“三假”确定性评估与三方核验平台（`:8768`）

## 接入方式

> **注意**：本目录暂未执行 `git init`，以免阻塞后续直接 `git clone`。

- **若从远程仓库克隆**：先移走或删除本临时 `README.md` 后直接执行 `git clone <上位机仓库URL> d:\dev\code\swj`。
- **若从本地其他盘迁入现有目录**：直接将源码与 `.git` 迁入 `d:\dev\code\swj\`，可删除或替换为上位机项目自身的 `README.md`。
