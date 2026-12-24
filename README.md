# MCP Power BI Server

一个面向 AI 客户端的 Power BI MCP Server。

它通过 Power BI REST API 暴露一组稳定、可组合的原子能力，让支持 MCP 的客户端可以自行完成：

- 发现可访问的 workspace 和 dataset
- 发现和管理 Fabric semantic model
- 读取 semantic model 的 schema
- 生成并执行 DAX 查询
- 导出查询结果
- 触发 dataset 刷新

服务端本身不负责自然语言理解，也不内置查询规划逻辑。推荐的使用方式是让上层 AI 先调用 `describe_dataset` 获取 schema，再自行生成 DAX 并调用 `execute_dax_query`。

## 功能

- `list_datasets`: 列出工作区的数据集（可选 workspace_id）
- `list_workspaces`: 列出当前服务主体可访问的工作区
- `list_semantic_models`: 列出 Fabric semantic model
- `get_semantic_model`: 获取 Fabric semantic model 属性
- `delete_semantic_model`: 删除 Fabric semantic model
- `get_dataset_metadata`: 获取数据集元数据（表/列/度量值）
- `describe_dataset`: 返回适合自然语言转 DAX 的紧凑 schema 摘要
- `get_semantic_model_definition`: 获取 Fabric semantic model definition
- `create_semantic_model`: 基于 definition 创建 Fabric semantic model
- `update_semantic_model`: 更新 Fabric semantic model 属性（名称/描述）
- `update_semantic_model_definition`: 更新 Fabric semantic model definition
- `clone_semantic_model_to_new`: 基于现有 semantic model definition 克隆出一个新模型
- `list_reports`: 列出工作区中的 Fabric Power BI 报表
- `get_report`: 获取报表属性
- `get_report_definition`: 获取报表 PBIR / `report.json` 定义
- `create_report`: 创建报表（支持 `definition` 或 `creation_payload` 绑定语义模型）
- `update_report`: 更新报表属性（名称/描述）
- `update_report_definition`: 更新报表定义
- `delete_report`: 删除报表
- `list_item_connections`: 列出 Fabric item（如 semantic model）当前绑定的数据连接
- `bind_semantic_model_connection`: 将 semantic model 数据源引用绑定或解绑到 Fabric 数据连接
- `execute_dax_query`: 执行 DAX 查询
- `refresh_dataset`: 触发数据集刷新
- `get_refresh_history`: 查询数据集刷新历史记录与错误信息
- `export_data`: 执行 DAX 并返回 CSV
- `scan_workspace_metadata`: 通过 Admin Scanner API 深度扫描工作区元数据

## 环境变量

参考 `.env.example`：

- `POWERBI_TENANT_ID`
- `POWERBI_CLIENT_ID`
- `POWERBI_CLIENT_SECRET`
- `POWERBI_SCOPE`（可选，默认 `https://analysis.windows.net/powerbi/api/.default`）
- `FABRIC_SCOPE`（可选，默认 `https://api.fabric.microsoft.com/.default`）
- `POWERBI_USE_SCANNER`（可选，`true` 时启用 Admin Scanner API 获取详细模型元数据）

## 启动

```bash
npm install
npm start
```

## Docker

构建镜像：

```bash
docker build -t powerbi-mcp-server .
```

运行容器：

```bash
docker run --rm -i \
  -e POWERBI_TENANT_ID=your-tenant-id \
  -e POWERBI_CLIENT_ID=your-client-id \
  -e POWERBI_CLIENT_SECRET=your-client-secret \
  powerbi-mcp-server
```

说明：

- MCP 通过 `stdio` 工作，因此容器运行时需要保留标准输入输出
- 若要使用 Fabric SemanticModel API，可额外传入 `FABRIC_SCOPE`

使用 Compose：

```bash
docker compose up --build
```

Compose 会从当前 shell 环境或同目录 `.env` 读取变量。发布或共享配置时，不要提交真实凭据。

## 文档

- `API.md`: MCP 工具接口详细说明
- `CHANGELOG.md`: 变更记录

## MCP 运行示例

如果你的 MCP host 需要配置：

```json
{
  "command": "node",
  "args": ["/root/github/power-bi/src/index.js"],
  "env": {
    "POWERBI_TENANT_ID": "...",
    "POWERBI_CLIENT_ID": "...",
    "POWERBI_CLIENT_SECRET": "..."
  }
}
```

仓库内也提供了可直接复用的示例配置：

- `mcp.codex.json`
- `mcp.gemini.json`

使用前请把其中的 `/absolute/path/to/power-bi/src/index.js` 改成你的本地绝对路径。

## 注意

- Fabric SemanticModel API 需要目标 workspace 上至少 `Contributor` 权限，并且服务主体需要适当的 Fabric API 权限。
- `create_semantic_model` 和 `update_semantic_model_definition` 需要传入已编码好的 definition parts；服务不会自动生成 `model.bim` 或 `TMDL`。
- 如果目标是让 AI Agent “创建模型”，最实用的路径通常是先用 `clone_semantic_model_to_new` 复制现有模型，再按需调用 `update_semantic_model_definition` 做定制修改。
- `get_dataset_metadata` 会优先调用 Push Dataset 的 `GET /groups/{groupId}/datasets/{datasetId}/tables`。
- 对普通 semantic model，服务会自动回退到 `INFO.VIEW.TABLES/COLUMNS/MEASURES()` 的 DAX 查询方案。
- 若需通过 Admin Scanner API 获取完整元数据，可显式调用 `scan_workspace_metadata`（需要租户管理员开启相关权限）。
- `bind_semantic_model_connection` 调用 Fabric `bindConnection` 接口，要求调用方是目标 semantic model 的 owner；可先用 `list_item_connections` 查看当前 `connectionDetails`。
- 这个 MCP 服务只暴露 Power BI 的原子能力；自然语言理解、DAX 生成和结果解释应由接入的 AI 客户端负责。
- 不要提交真实 `.env`。如果你曾在本地使用过真实 `client_secret`，发布前建议轮换该密钥。
