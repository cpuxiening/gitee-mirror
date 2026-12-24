# gitee-mirror

在 Gitee（`xiening000`）和 GitHub（`cpuxiening`）之间**双向**同步 17 个仓库，**只快进、不强制、不删分支**。

- 工作流：`.github/workflows/mirror.yml`
- 频率：每 6 小时（cron `0 */6 * * *`），也可在 Actions 页手动 `Run workflow`

## 同步规则

以“新提交谁在前”为准：

- 某分支只有一侧有 → 推到另一侧
- 两侧一致 → 跳过
- 一侧是另一侧的祖先（快进）→ 从领先侧推到落后侧
- 两侧分叉（都改过、无法快进）→ 跳过并报警（Actions 变红），需人工合并

不使用 `--force`、不使用 `--mirror` 推送，不会删除任何分支/标签，也不覆盖已有提交。分支/标签的删除不会同步到对端。

## Secrets

Settings → Secrets and variables → Actions：

- `GITEE_TOKEN`：Gitee 私人令牌（读写私有仓）
- `GH_PAT`：GitHub 个人令牌（`repo` 权限）

令牌到期后同步失败，更新对应 Secret 即可，无需改代码。

## 仓库清单

agent-skills, auto-work-flow, auto-work-flow-backup, ai-edc, wiki-influx,
dbd-common, clinical-calculator, sds-platform, toolbox,
clinical-calculator-service, feishu_utils, personal-skills, smart-sampler,
standard-library-versions, clinflash-cf, mobile-auto, RuoYi-Vue3-FastAPI

新增 Gitee 仓库时，在 `mirror.yml` 的 matrix 里加一行。
