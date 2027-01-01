# AgentSQLX · DSH Discover

[English](#install-sqlx-mcp) · [中文](#安装-sqlx-mcp)

AgentSQLX maintains this [DeepSeek Harness plugin index](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.md).
Use this URL in Discover.

```text
https://raw.githubusercontent.com/AgentSQLX/dsh-index/main/index.json
```

## Install SQLX MCP

1. In DeepSeek Harness (DSH), open **Plugins → Experimental plugins** and enable **Custom plugin indexes**.
2. Under **Discover → Add index source**, paste the URL above.
3. Search for **SQLX MCP** by **AgentSQLX**. Check that the source is npm package `dsh-sqlx-mcp@0.4.0`, then install and enable it.
4. In Desktop or Web, open **Plugins → SQLX MCP → Settings → Add instance**. Enter your connection details, choose the access level, test the connection and save. Agents in this profile can use the saved instances.

**New instances allow MCP writes by default.** Select **Read only** before saving to block the `execute` tool for that instance. Use a read-only database account to enforce that restriction at the database. Existing 0.2 and 0.3 instances stay read-only until you change their access in **Edit**.

The npm package includes the database helper for Linux, macOS and Windows on amd64 and arm64. Direct connections need no separate SQL MCP Server. A source checkout lacks the compiled helper. Tested DSH versions are `0.3.0-rc.4` and `0.4.0-rc.2`.

The older 0.1.x entries connect to an HTTP server only. To keep using a server after upgrading, set `SQLX_MCP_URL` explicitly for OAuth or set both `SQLX_MCP_URL` and `SQLX_MCP_TOKEN` for token access. These variables override direct connections. To return to the database form, unset both and restart DSH. See the [connection guide](https://github.com/AgentSQLX/sqlx-mcp-server/tree/main/plugins/dsh#existing-server-connections).

## 安装 SQLX MCP

1. 在 DeepSeek Harness（DSH）的「插件 → 实验性插件」里开启「自定义插件索引」。
2. 进入「发现 → 添加索引源」，粘贴上方地址。
3. 搜索 **SQLX MCP**，核对作者为 **AgentSQLX**、来源为 npm 包 `dsh-sqlx-mcp@0.4.0`，然后安装并启用。
4. 在桌面版或 Web 版打开「插件 → SQLX MCP → 设置 → 添加实例」，填写连接信息，选择读写权限，测试连接后保存。同一 DSH 配置中的智能体可以使用这些实例。

**新实例默认允许 MCP 写入。** 如需只读，请在保存前勾选「只读」以禁用该实例的 `execute` 工具，并使用只读数据库账号从数据库端限制权限。0.2 和 0.3 的已有实例保持只读，只有在「编辑」中主动修改权限后才允许写入。

npm 包内置适用于 Linux、macOS 和 Windows 的 amd64 与 arm64 可执行文件。直连数据库无需另行启动 SQL MCP Server。Git 源码不含编译好的可执行文件。已测试的 DSH 版本为 `0.3.0-rc.4` 和 `0.4.0-rc.2`。

索引中的旧版 0.1.x 仅支持连接 HTTP 服务。升级后若要沿用服务，使用 OAuth 时需显式设置 `SQLX_MCP_URL`，使用令牌时需同时设置 `SQLX_MCP_URL` 和 `SQLX_MCP_TOKEN`。这些环境变量优先于直连设置。如需恢复直连表单，请取消这两个变量并重启 DSH。详见[连接指南](https://github.com/AgentSQLX/sqlx-mcp-server/tree/main/plugins/dsh#existing-server-connections)。
