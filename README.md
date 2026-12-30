# AgentSQLX · DSH Discover

Install **SQLX MCP** from this [DeepSeek Harness index](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/plugin-market.md).
This index is maintained by AgentSQLX. It points to the DSH bundle in the
[SQL MCP Server repository](https://github.com/AgentSQLX/sqlx-mcp-server/tree/main/plugins/dsh).
No database credentials belong in the index.

## Add the index

1. Open **Plugins → Experimental plugins** and enable **Custom plugin indexes**.
2. In **Discover → Add index source**, paste the URL below.
3. Search for **SQLX MCP**. Check the installation source, then select **Install**.
4. Follow the [connection guide](https://github.com/AgentSQLX/sqlx-mcp-server/tree/main/plugins/dsh#connect)
   for a running SQL MCP Server. In Desktop or Web, select **Connect SQLX MCP**
   on the plugin page and approve read access in the browser. Token-based
   connections can still use `SQLX_MCP_URL` and `SQLX_MCP_TOKEN` together.

```text
https://raw.githubusercontent.com/AgentSQLX/dsh-index/main/index.json
```

## 添加索引

1. 在 DeepSeek Harness 的「插件 → 实验性插件」里开启「自定义插件索引」。
2. 进入「发现 → 添加索引源」，粘贴上面的地址。
3. 搜索 **SQLX MCP**，核对来源和版本后安装。
4. 启动 SQL MCP Server。在桌面版或 Web 版的插件页点击「连接 SQLX MCP」，在浏览器中批准需要的数据库。默认连接 `http://127.0.0.1:8088/mcp`，无需设置环境变量。
5. 如需通过令牌连接，在运行 DSH 的主机上同时设置 `SQLX_MCP_URL` 和 `SQLX_MCP_TOKEN`，然后重启对应的 profile。
