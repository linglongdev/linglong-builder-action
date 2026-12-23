# linglong-builder-action

使用 GitHub Actions 构建玲珑。支持 amd64 和 arm64（loong64/sw64/mips64 暂不支持）。

## 在单个仓库中构建其他仓库

本仓库内置两个可被 n8n 触发的 workflow，**其他仓库不需要添加任何 workflow 文件**：

| workflow | 用途 | 结果 |
|---|---|---|
| `build-pr.yml` | 构建其他仓库的 PR（或任意 ref） | 上传 `*.uab` artifact |
| `build-release.yml` | 构建合并后的 Release | 构建并 `ll-builder push` 到 dev 仓库 |

- `amd64` 使用 `ubuntu-24.04` runner，默认 `linglong.yaml`。
- `arm64` 使用 `ubuntu-24.04-arm` runner，默认 `arm64/linglong.yaml`。
- 可通过 `file` 输入覆盖 `linglong.yaml` 的路径。
- PR 构建的 UAB artifact 保留 30 天。
- Release 构建需要在本仓库配置 secrets：`LINGLONG_USERNAME`、`LINGLONG_PASSWORD`（默认推到 `https://repo-dev.linyaps.org.cn` 的 `dev` 仓库，可用 `repo_url` / `repo_name` 覆盖）。
- PR / Release 构建回写 source / target 仓库的状态需要在本仓库配置 secrets：`LINGLONG_CICD_APP_CLIENT_ID`、`LINGLONG_CICD_APP_PRIVATE_KEY`（`linglong-cicd` GitHub App）；App 需要安装在源仓库 / PR 目标仓库上，并具备 `Actions: read/write`、`Checks: write`、`Contents: write`、`Issues: write`。

### n8n 触发方式一：`repository_dispatch`（触发不需要 Actions 权限）

`repository_dispatch` 只需要 `contents: write` 权限（现有 `linglong-cicd` App 已有），所以 n8n 用现有 App 凭据就能触发。POST：

```http
POST https://api.github.com/repos/linglongdev/linglong-builder-action/dispatches
Authorization: Bearer <github-token>
Content-Type: application/json

{
  "event_type": "pr-build",
  "client_payload": {
    "repository": "owner/repo",
    "ref": "3b48f44e75bcd3c386525209abfa9d375693073c",
    "arch": "amd64",
    "name": "app-id/pr123",
    "webhook": "https://n8n.example/webhook/pr-build"
  }
}
```

Release 用 `event_type: "release-build"`，其余字段相同，可选加 `repo_url`、`repo_name`。

### n8n 触发方式二：`workflow_dispatch`

需要 token 有 `actions: write` 权限：

```http
POST https://api.github.com/repos/linglongdev/linglong-builder-action/actions/workflows/build-pr.yml/dispatches
Authorization: Bearer <github-token>
Content-Type: application/json

{
  "ref": "main",
  "inputs": {
    "repository": "owner/repo",
    "ref": "3b48f44e75bcd3c386525209abfa9d375693073c",
    "arch": "amd64",
    "name": "app-id/pr123",
    "webhook": "https://n8n.example/webhook/pr-build"
  }
}
```

Release 使用 `build-release.yml`。

两种触发方式都会把 `name` + `arch` 写到 run 的显示名（`run-name`）里。由于 dispatch API 不直接返回 run id，有两种方式获取：

- 传 `webhook` 参数：workflow 启动后会 POST 一个包含 `run_id`/`run_url` 的 JSON 到该 URL（见下文）。
- 或 dispatch 后列最近的 workflow runs，并按显示名找到运行：

```http
GET https://api.github.com/repos/linglongdev/linglong-builder-action/actions/runs?per_page=20
```

随后可用 run id 拼出运行页面和 artifact 页面。

> 注意：如果用现有 `linglong-cicd` App 的 token 去查询 runs / artifacts（上一条 `GET`），App 需要额外的 `actions: read` 权限；仅触发构建不需要。也可以用单独的 PAT 做状态查询。

### 从现有 Jenkins 参数迁移

| Jenkins 参数 | 新接口字段 | 说明 |
|---|---|---|
| `REPO` | `repository` | `owner/repo` |
| `REF` | `ref` | commit、tag 或 branch |
| `LINGLONG_ARCH` | `arch` | 仅 `amd64` / `arm64`；其他架构跳过 |
| `LINGLONG_FILE` | `file`（可选） | 默认 amd64 用 `linglong.yaml`，arm64 用 `arm64/linglong.yaml` |
| `_NAME` | `name`（可选，建议传） | 用于生成 run 标题，建议唯一 |
| `WEBHOOK` | `webhook` / `resumeUrl`（可选） | workflow 启动时回调，payload 含 run_id；`resumeUrl` 供 n8n GitHub 节点使用 |
| `WEBHOOK_SUCCESS` | — | 暂未实现完成回调 |

建议 PR 的 `name` 用 `<appid>_pr<N>`，Release 用 `<appid>_<version>`。run 标题会是 `PR <name> [<arch>]` 或 `Release <name> [<arch>]`。`repository_dispatch` 返回 204，不返回 run id，n8n 需要列 runs 并按 `display_title` + `created_at` 匹配。

### 启动 webhook 回调

如果传入 `webhook`，workflow 会在输入校验通过后、构建开始前，向该 URL POST 一个 JSON：

```json
{
  "event": "started",
  "run_id": "51047013996",
  "run_url": "https://github.com/linglongdev/linglong-builder-action/actions/runs/51047013996",
  "workflow": "pr-build",
  "repository": "linglongdev/cn.org.linyaps.preloader",
  "ref": "25.2.1.0",
  "arch": "amd64",
  "name": "app-id_pr123"
}
```

- `workflow` 是 `pr-build` 或 `release-build`。
- 回调失败不会阻止构建；n8n 仍可用 Actions API 查询 run。
- 目前只实现启动回调，`WEBHOOK_SUCCESS` / 完成回调暂未实现。
- `webhook` URL 会出现在 workflow run 的输入/事件里；公开仓库中可见。如果 URL 带 token，建议使用固定端点，或后续改为 secret。
- n8n 的 GitHub 节点使用 `Dispatch and Wait for Completion` 时，会自动把 `resumeUrl` 作为输入传给 workflow；workflow 把 `resumeUrl` 当作 `webhook` 的别名。该节点走 `workflow_dispatch`，需要 `actions: write` 权限。

PR artifact 名称按 `NAME` 生成（例如 `org.deepin.calculator_pr123_amd64`），不再固定加 `uab-` 前缀或后缀；下载时是 `<name>.zip`，内部 `.uab` 文件名仍由 `ll-builder` 生成。GitHub Actions artifact 下载需要登录 GitHub；PR 评论和 check 中给的是 artifact 页面链接；状态由 `build-pr.yml` 更新的 Check Run 表示，成功后由 Actions 评论 artifact 链接。

## n8n PR 工作流

示例工作流见 [docs/n8n-pr-build-workflow.json](docs/n8n-pr-build-workflow.json)，可直接导入 n8n。

- 只构建 `amd64` / `arm64`；amd64 优先 `amd64/linglong.yaml`，否则根 `linglong.yaml`；arm64 使用 `arm64/linglong.yaml`。
- 用 n8n GitHub 节点的 `Dispatch and Wait for Completion` 触发 `build-pr.yml`，节点会自动把 `resumeUrl` 作为输入传给 workflow。
- GitHub 节点等待回调上限为 10 分钟；回调步骤对 522 等错误会重试，避免回调失败时 execution 无限挂起。
- n8n 为每个架构创建 `queued` Check Run，并把 `check_run_id`、`pr_number`、`target_repository` 传给 `build-pr.yml`；各架构并发触发后 n8n 结束，不再轮询或写状态。
- `build-pr.yml` 用 `linglong-cicd` App token 更新 Check Run：开始时 `in_progress`，结束时 `completed`，`details_url` 指向具体 Actions run；成功后详细信息里附构建产物链接。
- 构建成功后 Actions 在原 PR 评论区创建评论（含 artifact 链接）；评论带 `<!-- linglong-pr-build:<check_run_id> -->` marker，手动 Re-run 成功时更新原评论而不是重复发送。失败只更新 Check Run，不评论 PR。
- 不添加 PR label；状态由 check run 表示。
- `target_repository` 默认等于 `repository`；fork PR 时传 base 仓库，Check Run 和评论都更新在 base 仓库。
- 需要 `linglong-cicd` App 具备 `Actions: read/write`、`Checks: write`、`Issues: write`，并安装在 PR 目标仓库上。
- 工作流默认 `active: false`；启用前确认 GitHub webhook 的入口 workflow 已转发到新 workflow 的 webhook URL。Webhook path 复用了旧 Webhook 节点的 path；如果入口仍指向旧路径，需要更新；如果旧入口仍会触发 Jenkins，先切换入口再启用。

## n8n Release 工作流

示例工作流见 [docs/n8n-release-build-workflow.json](docs/n8n-release-build-workflow.json)，可直接导入 n8n。

- 由 GitHub Release webhook 触发，入口 workflow 把 `org` / `repo` / `tag` / `release` 转发到新 Release workflow。
- 先把 tag 解析成 commit SHA，再在源仓库的该 commit 上创建 `queued` Check Run，并把 `check_run_id`、`release_id` 传给 `build-release.yml`。
- `build-release.yml` 用 `linglong-cicd` App token 自行更新状态：开始时把 Check Run 标为 `in_progress`，结束时标为 `completed`（`success` / `failure` / `cancelled` / `skipped`）；同时更新 Release body 的“构建状态”表（marker `<!-- linglong-release-status -->`），保留原有 release notes。失败也会写入失败行，手动重跑成功后会覆盖为成功。
- 因为 `check_run_id` / `release_id` 是 workflow inputs，GitHub Actions 的 **Re-run failed jobs** 会保留它们，所以手动重试同样会同步 Check Run 和 Release body，不依赖 n8n execution 仍存活。
- `amd64` / `arm64` 会并发触发构建；n8n 触发完所有架构后即结束，不再轮询构建状态。
- 多个架构的 `report-status` job 通过 job-level `concurrency` group 串行化（`release-status-<仓库>-<release_id>`），避免并发读改写 Release body 时互相覆盖。
- 只构建 `amd64` / `arm64`。旧 Jenkins Tag release workflow 仍保留，但 Release 事件已改为转发到新 workflow；`loong64` / `sw64` / `mips64` 不再由这条链路构建。
- 需要 `linglong-cicd` App 具备 `Actions: Read and write`、`Checks: write`、`Contents: write`，并安装在源仓库上。

## 缓存

GitHub-hosted runner 本身是临时的，没有跨构建的持久目录；持久化依赖 `actions/cache`。当前 action 使用两层缓存：

- **构建器缓存**：`~/.cache/linglong-builder`，key 为 `linglong-builder-${runner.os}-${runner.arch}-${hashFiles(linglong.yaml)}`，`restore-keys` 按 OS/架构回退；不同源仓库共享同一套缓存，manifest 哈希用于精确命中。
- **sources 缓存**：通过 `LINGLONG_FETCH_CACHE` 指向 `${{ runner.temp }}/linglong-sources`，key 为 `linglong-sources-v1-${runner.os}-${runner.arch}-${hashFiles(linglong.yaml)}`，`restore-keys` 只按 OS/架构回退。玲珑的 sources 按内容哈希存储，因此可以跨源仓库复用，基本不会冲突。

`sources` 缓存也会覆盖 `install_dep` 使用的 `LINGLONG_FETCH_CACHE` 目录。GitHub Actions cache 每个仓库有 10GB 上限；如果源仓库很多，注意观察缓存占用。

## 运行环境说明

- workflow 默认使用 GitHub-hosted runners（`ubuntu-24.04` / `ubuntu-24.04-arm`），不是内网构建机。
- 依赖从公开 stable 仓库 `https://mirror-repo-linglong.deepin.com` 拉取（与当前 Jenkins 的 `app-build-template` 一致）。
- `linglong.yaml` 中 `sources` 的 URL 必须能从公网访问。仅内网 DNS 可达的主机（例如当前解析到 `10.0.32.52` 的 `pools.uniontech.com`）在 GitHub-hosted runner 上会解析失败；这类仓库需要使用有内网访问权限的 self-hosted runner，或先把依赖发布到公网可访问的位置。
- PPA 偶尔会返回 522，action 的 apt 安装步骤会自动重试。
- 源仓库需要是公开仓库（workflow 默认使用 GITHUB_TOKEN checkout 源仓库）；如果要构建私有仓库，需要再配置有源仓库读权限的 token。
- `webhook` 参数会出现在 workflow run 的输入/事件里；如果回调 URL 带 token，建议使用固定端点或另配 secret。
- n8n 若需要拿 PR 的状态/日志/artifact，需要使用有 `actions: read` 权限的 token。

## 单独使用 composite action

composite action 的输入：

| 输入 | 默认值 | 说明 |
|---|---|---|
| `file` | `linglong.yaml` | 要构建的 linglong.yaml 路径 |
| `format` | `layer` | `layer`、`uab` 或 `none`（只构建，不导出） |
| `skip-strip-symbols` | `false` | 传给 `ll-builder build` 的 `--skip-strip-symbols` |
| `isolate-network` | `false` | 传给 `ll-builder build` 的 `--isolate-network` |

```yaml
name: CI
on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-24.04

    steps:
      - uses: actions/checkout@v4
        with:
          repository: linuxdeepin/linglong-builder-demo

      - name: ll-builder-build
        uses: myml/linglong-builder-action@main
        with:
          file: linglong.yaml
          format: uab

      - uses: actions/upload-artifact@v4
        with:
          name: output
          path: "*.uab"
```
