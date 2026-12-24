# gitee-mirror

在 Gitee（`xiening000`）、GitHub（`cpuxiening`）、AtomGit（`xiening000` / `agent-skills` 在 `qq_42709225`）之间**三端双向**同步 17 个仓库，**只快进、不强制、不删分支**。

- 工作流：`.github/workflows/mirror.yml`
- 频率：每 6 小时（cron `0 */6 * * *`），也可在 Actions 页手动 `Run workflow`

## 同步规则

三端里每个分支取“最领先”的那一端为准：

- 只有一端有该分支 → 推到另外两端
- 三端一致 → 跳过
- 某端是领先端的祖先（可快进）→ 从领先端推到落后端
- 任意两端分叉（都改过、无法快进）→ 跳过并报警（Actions 变红），需人工合并

标签同理：三端指向同一提交则补齐缺失端；指向不同提交则报警跳过。

不使用 `--force`、不使用 `--mirror` 推送，不会删除任何分支/标签，也不覆盖已有提交。分支/标签的删除不会同步到对端。

## Secrets

Settings → Secrets and variables → Actions：

- `GITEE_TOKEN`：Gitee 私人令牌（读写私有仓）
- `GH_PAT`：GitHub 个人令牌（`repo` + `workflow` 权限）
- `ATOMGIT_TOKEN`：AtomGit 访问令牌（读写私有仓）

令牌到期后同步失败，更新对应 Secret 即可，无需改代码。

## 仓库清单

agent-skills, auto-work-flow, auto-work-flow-backup, ai-edc, wiki-influx,
dbd-common, clinical-calculator, sds-platform, toolbox,
clinical-calculator-service, feishu_utils, personal-skills, smart-sampler,
standard-library-versions, clinflash-cf, mobile-auto, RuoYi-Vue3-FastAPI

新增仓库时，在 `mirror.yml` 的 matrix 里加一行；若 AtomGit 命名空间不是 `xiening000`，在脚本里补一条 `agowner` 映射（参考 `agent-skills`）。
