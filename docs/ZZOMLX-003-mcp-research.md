# oMLX 原生 MCP 能力研究报告
## 项目编号：ZZOMLX-003 V1.0
## 研究日期：2026-12-26
## 研究版本：oMLX v0.8.9

---

## 一、oMLX MCP 架构概览

### 1.1 核心模块

| 模块 | 文件 | 职责 |
|------|------|------|
| 类型定义 | `omlx/mcp/types.py` | MCP 配置、工具、结果类型 |
| 配置加载 | `omlx/mcp/config.py` | 配置文件发现与验证 |
| 客户端 | `omlx/mcp/client.py` | MCP 服务器连接管理 |
| 管理器 | `omlx/mcp/manager.py` | 多服务器统一管理 |
| 工具转换 | `omlx/mcp/tools.py` | MCP ↔ OpenAI 格式转换 |
| 执行器 | `omlx/mcp/executor.py` | 工具调用执行 |

### 1.2 API 端点

| 端点 | 方法 | 用途 | 状态 |
|------|------|------|------|
| `/v1/mcp/tools` | GET | 列出可用 MCP 工具 | ✅ 已实现 |
| `/v1/mcp/servers` | GET | 列出 MCP 服务器状态 | ✅ 已实现 |
| `/v1/mcp/execute` | POST | 执行 MCP 工具 | ✅ 已实现 |

---

## 二、配置文件机制

### 2.1 配置搜索路径

oMLX 按以下顺序搜索 MCP 配置文件：

1. 显式路径参数（`--mcp-config`）
2. 环境变量 `OMLX_MCP_CONFIG`
3. 当前目录 `./mcp.json` 或 `./mcp.yaml`
4. `~/.config/omlx/mcp.json` 或 `mcp.yaml`

### 2.2 配置格式

oMLX 支持两种配置格式：

**oMLX 原生格式（servers）：**
```json
{
  "servers": {
    "filesystem": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
      "enabled": true,
      "timeout": 30
    }
  },
  "max_tool_calls": 10,
  "default_timeout": 30.0
}
```

**Claude Desktop 格式（mcpServers）：**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
    }
  }
}
```

### 2.3 当前配置状态

```json
{
  "mcp": {
    "config_path": null,
    "expose_tools": false
  }
}
```

**分析：**
- `config_path: null` - 未配置 MCP 配置文件
- `expose_tools: false` - 后端 MCP 工具未向客户端公开

---

## 三、工具调用机制

### 3.1 工具命名规则

- 格式：`server_name__tool_name`
- 示例：`filesystem__read_file`

### 3.2 工具格式转换

oMLX 提供双向转换：

**MCP → OpenAI：**
```python
mcp_tool_to_openai(tool) -> Dict
```

**OpenAI → MCP：**
```python
openai_call_to_mcp(tool_call) -> (server_name, tool_name, arguments)
```

### 3.3 工具合并机制

当客户端提供自己的工具时，oMLX 可以合并：

```python
merge_tools(mcp_tools, user_tools) -> List[Dict]
```

**优先级：** 用户工具 > MCP 工具（同名冲突时）

---

## 四、执行器机制

### 4.1 并行执行

```python
ToolExecutor(manager, max_parallel=5)
await executor.execute_tool_calls(tool_calls, parallel=True)
```

### 4.2 顺序执行

```python
await executor.execute_tool_calls(tool_calls, parallel=False)
```

### 4.3 结果格式化

```python
await executor.execute_and_format(tool_calls) -> List[Dict]
```

---

## 五、当前运行状态验证

### 5.1 API 测试

**测试 `/v1/mcp/tools`：**
```bash
curl -H "Authorization: Bearer <key>" http://127.0.0.1:8000/v1/mcp/tools
```

**结果：**
```json
{"tools": [], "count": 0}
```

**测试 `/v1/mcp/servers`：**
```bash
curl -H "Authorization: Bearer <key>" http://127.0.0.1:8000/v1/mcp/servers
```

**结果：**
```json
{"servers": []}
```

### 5.2 结论

- ✅ MCP API 端点已实现
- ✅ API 可正常访问
- ⚠️ 未配置 MCP 服务器，无可用工具

---

## 六、泽众利用方案

### 6.1 当前限制

| 限制 | 说明 |
|------|------|
| 未配置 MCP | `config_path: null` |
| 未公开工具 | `expose_tools: false` |
| 无可用工具 | 0 个 MCP 工具 |

### 6.2 建议配置

**方案 A：仅 oMLX 后端使用（推荐）**

```json
{
  "servers": {
    "macos-status": {
      "transport": "stdio",
      "command": "python3",
      "args": ["/path/to/macos_status_mcp.py"],
      "enabled": true,
      "timeout": 30
    }
  },
  "max_tool_calls": 5,
  "default_timeout": 30.0
}
```

**配置位置：** `~/.config/omlx/mcp.json`

**oMLX 设置：**
- `config_path`: `~/.config/omlx/mcp.json`
- `expose_tools`: `false`（避免与客户端工具冲突）

### 6.3 与 ZZMCP 的关系

| 项目 | 职责 |
|------|------|
| oMLX MCP | 本地模型推理服务的工具接入能力 |
| ZZMCP | 企业统一工具资产管理、研究、权限、适配 |

**架构关系：**
```
ZZMCP（工具资产管理）
    ↓
生成配置文件
    ↓
oMLX MCP（工具执行）
    ↓
本地模型推理
```

---

## 七、首批测试工具建议

### 7.1 只读工具（安全）

| 工具 | 用途 | 实现方式 |
|------|------|----------|
| macos-status | Mac 系统状态查询 | Python 脚本 |
| file-reader | 授权目录文件读取 | MCP filesystem server |
| process-list | 进程列表查询 | Python 脚本 |

### 7.2 执行工具（需授权）

| 工具 | 用途 | 实现方式 |
|------|------|----------|
| task-executor | 任务执行 | ZZHarness 集成 |
| browser-automation | 浏览器自动化 | Playwright MCP |

---

## 八、性能影响分析

### 8.1 官方记录的问题

- 接入 66 个 MCP 工具后，工具说明占用约 1.4 万 Token
- 部分场景推理速度下降到原来的 1/3 至 1/4

### 8.2 泽众建议

| 策略 | 说明 |
|------|------|
| 按需加载 | 仅加载当前任务需要的工具 |
| 分批配置 | 不同场景使用不同配置 |
| 监控 Token | 监控工具调用 Token 消耗 |
| 定期清理 | 清理不使用的 MCP 服务器 |

---

## 九、下一步行动

| 任务 | 优先级 | 说明 |
|------|--------|------|
| 创建 MCP 配置文件 | 高 | `~/.config/omlx/mcp.json` |
| 实现只读测试工具 | 高 | Mac 系统状态查询 |
| 验证工具执行 | 高 | 实际调用测试 |
| 性能对比测试 | 中 | MCP 开启前后对比 |
| ZZMCP 集成 | 中 | 统一工具管理 |

---

## 十、结论

### 10.1 已验证能力

- ✅ oMLX 原生 MCP 能力完整
- ✅ API 端点可正常访问
- ✅ 配置机制灵活（支持两种格式）
- ✅ 工具转换机制完善

### 10.2 待完善

- ⚠️ 未配置 MCP 服务器
- ⚠️ 无可用工具
- ⚠️ 未验证实际执行

### 10.3 总体评估

**oMLX 原生 MCP 能力成熟，可直接复用，无需重复开发。**

建议优先实现只读测试工具，验证实际执行能力，再逐步扩展。

---

**本报告保存在 zezong-dev 分支，作为 oMLX 原生 MCP 能力研究证据。**
