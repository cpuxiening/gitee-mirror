# gitee-mirror

把 Gitee（`xiening000`）下的 17 个仓库定时镜像到 GitHub（`cpuxiening`）。

- 工作流：`.github/workflows/mirror.yml`
- 频率：每 6 小时（cron `0 */6 * * *`），也可在 Actions 页手动 `Run workflow`
- 方式：`git clone --mirror` Gitee 后 `git push --mirror` 到 GitHub，Gitee 为准

## Secrets

在 Settings → Secrets and variables → Actions 中配置：

- `GITEE_TOKEN`：Gitee 私人令牌（读私有仓）
- `GH_PAT`：GitHub 个人令牌（`repo` 权限，推到各目标仓）

## 仓库清单

agent-skills, auto-work-flow, auto-work-flow-backup, ai-edc, wiki-influx,
dbd-common, clinical-calculator, sds-platform, toolbox,
clinical-calculator-service, feishu_utils, personal-skills, smart-sampler,
standard-library-versions, clinflash-cf, mobile-auto, RuoYi-Vue3-FastAPI

## 注意

- Gitee/GitHub 令牌到期后同步会失败，需及时更换对应 Secret。
- 本仓为公开仓（仅为免费使用 Actions 分钟数），不含任何密钥。
