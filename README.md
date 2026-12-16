# dsh-index

自用的 [DSH（DeepSeek Harness）](https://github.com/deepseek-ai/deepseek-harness) 插件索引，供插件页「发现」标签页浏览和安装。

- 索引文件：[plugin-index.json](plugin-index.json)，标题「自用插件」
- 格式：`format: 1`，由 `@deepseek-ai/dsh-plugin-market-index` 校验，DSH 加载时按同一套规则拒绝整个文件
- 内容：16 个插件，10 个取自 npm，6 个取自 Git（钉在具体提交上）

## 使用

1. 打开「插件」，在「实验性插件」下打开**自定义插件索引**。
2. 切到「发现」，点**添加索引源**，填入：

   ```text
   https://raw.githubusercontent.com/jafshare/dsh-index/main/plugin-index.json
   ```

索引源按 profile 保存。加载失败时，**管理索引源…**会在该来源下显示原因和违规值的 JSON 路径。成功读取的索引文档会缓存 10 分钟（`cacheTtlMs`），改完推上去不必怀疑没生效——等过缓存窗口再看。

> raw 直链要求主机直接返回 2xx 且不经过重定向。若取不到，把同一文件（及未来的 `icons/` 目录）用 GitHub Pages 或任意静态主机发布，再加那个 URL。

## 内容

| 包名 | 版本 | 来源 | 用途 |
|---|---|---|---|
| [`@changfenhuang/dsh-genui`](https://github.com/omdsh-dev/dsh-genui) | 0.18.2 | npm | 回复内嵌交互式 UI 组件（`dsh-ui`） |
| [`@linxin666/dsh-usage`](https://github.com/zhu1090093659/dsh-web) | 0.4.27 | npm | 余额、编码套餐配额与 token 用量统计 |
| [`dsh-bash-native`](https://github.com/SpookyWaste/dsh-bash-native) | 0.4.3 | npm | Windows 上的原生 POSIX bash（rubash 引擎），带侧栏终端，遵守三层文件沙箱 |
| [`dsh-context`](https://github.com/bowenliang123/dsh-context) | 0.82.1 | npm | 上下文用量面板与 `/context` 命令 |
| [`dsh-mnemon`](https://github.com/omdsh-dev/dsh-mnemon) | 0.5.69 | npm | 可插拔上下文来源、分层记忆与自演化技能 |
| [`dsh-mobile`](https://github.com/saya-ch/dsh-mobile) | 0.8.3 | npm | 局域网／远程访问与移动端适配 |
| [`dsh-net-proxy`](https://github.com/jafshare/dsh-net-proxy) | 0.7.21 | Git（fork） | agent 自身请求走 HTTP／SOCKS5 代理 |
| [`dsh-notify-me`](https://github.com/chromoany/dsh-notify-me) | 1.28.13 | npm | 离开页面时的系统通知与审批快捷裁决 |
| [`dsh-rewind-plugin`](https://github.com/SiriLee/dsh-rewind) | 0.28.0 | npm | 会话回退与工作区文件还原 |
| [`@dsh-code-workspace/workbench`](https://github.com/jafshare/dsh-code-workspace/tree/main/packages/workbench) | 0.0.44 | Git | 代码、Git、终端一体化工作台 |
| [`@jafshare/dsh-claude-preset`](https://github.com/jafshare/dsh-code-workspace/tree/main/packages/claude-preset) | 0.0.2 | Git | Claude 风格预设，只换系统提示词；win32 上 bash 改由 `dsh-bash-native` 提供 |
| [`@dsh-code-workspace/find`](https://github.com/jafshare/dsh-code-workspace/tree/main/packages/find) | 0.0.1 | Git | Ctrl+F 页面内查找，兼搜当前会话的消息 |
| [`@jafshare/dsh-cache-diagnostic`](https://github.com/jafshare/dsh-code-workspace/tree/main/packages/cache-diagnostic) | 0.0.1 | Git | 缓存命中诊断：顶掉输入框底栏的缓存 pill，列出每次请求的掉点与失效归因 |
| [`@jafshare/dsh-session-handoff`](https://github.com/jafshare/dsh-code-workspace/tree/main/packages/session-handoff) | 0.0.1 | Git | 会话交接：旧会话压成摘要交给新会话继续，旧会话标题标为 `待归档_` |
| [`@michengai/dsh-btw`](https://github.com/MichengAI/dsh-btw) | 1.4.9 | npm | 一次性只读旁问，独立气泡回复，不执行工具 |
| [`@michengai/dsh-archive-manager`](https://github.com/MichengAI/dsh-archive-manager) | 1.9.1 | npm | 归档、恢复、收藏与永久删除会话，并诊断损坏的会话日志 |

包名链到插件的仓库：`dsh-net-proxy` 这个 fork 指向 `jafshare` 的安装源，其余指向各自的 `repository`——`dsh-usage` 的仓库名与包名不同，`workbench`、`claude-preset`、`find`、`cache-diagnostic`、`session-handoff` 指到 monorepo 里的子目录。`workbench`、`find` 两条的索引名沿用 desktop profile 依赖里的 `@dsh-code-workspace/*`，这两个包的清单已改名为 `@jafshare/dsh-workbench`、`@jafshare/dsh-find`，而发现页按 profile 依赖名判断是否已安装。

六个 Git 条目的 `source.url` 指向 `jafshare` 下的仓库并钉在 commit 上：`dsh-net-proxy` 是 fork（条目的 `repository` 仍指向上游仓库，只用于展示），`workbench`、`claude-preset`、`find`、`cache-diagnostic`、`session-handoff` 在自己的 monorepo 的 `packages/` 子目录。改这些条目要同时换 `url`、40 位 commit 和提交时间的 `publishTimestamp`，否则装的还是旧提交或时间对不上。

[`dsh-ops`](https://github.com/T-Auto/dsh-ops) 曾经收录，现在移掉了：它的 bash 走 IPC，每次调用都要在 `<DSH_HOME>/dsh-ops/bash-ipc` 下整树复制一份约 174 MB 的私有 MSYS 运行时（[`src/bash-ipc.ts:574`](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/bash-ipc.ts#L574) 的 staging 就是整树 `cpSync`，代校验不过就重拷一代，[`src/bash-ipc.ts:580`](https://github.com/T-Auto/dsh-ops/blob/d465b75fc9dbb02934077e4645fdbc3b9fa230f6/src/bash-ipc.ts#L580) 的注释写明每次 staging 就是一次 174 MB 读），几百兆的开销全花在这上面；它其余的 token 节省一类功能实测没什么用。0.5.7 里这条 staging 路径仍在，只有命中缓存才不重拷。所以 bash 改用 [`dsh-bash-native`](https://github.com/SpookyWaste/dsh-bash-native)（rubash 引擎）提供，[`claude-preset`](https://github.com/jafshare/dsh-code-workspace/tree/main/packages/claude-preset) 在 win32 上已经按这个组合切换。

[`dsh-plugin`](https://github.com/dshplugin/dsh-plugin-hub)（社区插件市场）也一并移掉了：用得很少，插件更愿意自己去找。

[`dsh-live-compact`](https://github.com/jafshare/dsh-live-compact) 也移掉了：就地压缩最新一轮，实测并没有省 token。

## 格式要点

- 顶层必填 `format: 1`、`title`、`plugins`；`description` 可选。根级 `metadata` 声明分类、标签和排序键，没有就用空记录。
- `plugins[].name` 是 npm 包名，索引内唯一。`versions` 不能为空，按 SemVer 优先级降序排列。
- 每个版本必须有 `version`（确切 SemVer）、`publishTimestamp`（Unix 秒）和 `source`。`engines.dsh` 可省，省略即不限制 DSH 版本。
- `source` 有两种：`{"type":"npm"}`（可加 `registry` 指定优先询问的注册表），或 `{"type":"git","url":…,"commit":…}` —— commit 必须是 40 位小写 SHA，monorepo 用 `path` 指到子目录。
- `repository` 只用于展示，不参与安装；`homepage` 不会从 `repository` 推出来。`icon` 可内联成 `data:` URL（解码后不超过 32 KiB），也可写相对路径，按索引 URL 解析。
- 文件是 UTF-8 JSON，默认上限 128 MiB。任何一条规则被违反，DSH 整份拒绝，不会部分加载。

## 重新生成

也可以改用官方参考生成器从一份来源列表产出索引，需要 DSH 仓库（`apps/plugin-market-generator`）：

```sh
pnpm --filter @deepseek-ai/dsh-plugin-market-generator start \
  --input plugins.txt --output plugin-index.json --title "自用插件"
```

`plugins.txt` 每行一个 npm 包名或 https Git 仓库 URL，空行和 `#` 开头的行忽略。生成器只读不发，Git 版本会钉到它读到的默认分支提交或发布标签上；`--title` 必填。设置 `GITHUB_TOKEN` 才会采集 star 数，周下载量不需要令牌。
