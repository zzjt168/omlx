# oMLX 与 ZZGate 边界文档
## 项目编号：ZZOMLX-002 V1.0
## 创建日期：2026-12-26

---

## 一、ZZGate 现状确认

### 1.1 服务状态

| 项目 | 状态 | 说明 |
|------|------|------|
| 服务地址 | `http://127.0.0.1:8001` | ✅ 运行中 |
| 服务名称 | ZZGate | 泽众智管统一模型网关 |
| 版本 | 0.2.0 | — |
| 架构 | Python 主体 + Olla Go 内核 | — |

### 1.2 健康检查

| 端点 | 状态 | 说明 |
|------|------|------|
| `/api/v1/health` | ⚠️ unhealthy | Olla API 未连接 |
| `/` | ✅ 正常 | 返回服务信息 |

**健康状态详情：**
```json
{
  "status": "unhealthy",
  "olla_process": true,
  "olla_api": false,
  "omlx_connected": true
}
```

**分析：** Olla 进程已启动，但 API 未连接。oMLX 连接正常。

### 1.3 模型列表

ZZGate 已识别 10 个模型（来自 oMLX）：

| 模型 ID | 类型 | 上下文长度 | 状态 |
|---------|------|------------|------|
| Qwen4-35B-A3B-oQ4e-mtp | llm | 1M | ✅ 可用 |
| Huihui-Qwen4-35B-A3B-abliterated-oQ6e-mtp | llm | 1M | 未加载 |
| Qwen3-Coder-Next-4bit | llm | 262K | 未加载 |
| GLM-OCR-8bit | llm | 131K | 未加载 |
| Qwen3-ASR-0.6B-8bit | llm | 131K | 未加载 |
| Qwen3-TTS-12Hz-1.7B-CustomVoice-8bit | llm | 131K | 未加载 |
| Qwen3-Embedding-0.6B-4bit-DWQ | embeddings | 32K | 未加载 |
| Qwen3.5-0.8B-OptiQ-4bit | llm | 262K | 未加载 |
| claude-opus | llm | 1M | 别名 |
| claude-sonnet | llm | 1M | 别名 |
| claude-haiku | llm | 1M | 别名 |

### 1.4 使用统计

| 指标 | 数值 |
|------|------|
| 总请求数 | 3 |
| 总 Token 数 | 106 |
| 平均延迟 | 660.96ms |
| 成功率 | 100% |

---

## 二、边界划分

### 2.1 oMLX 职责（底层推理）

| 职责 | 说明 |
|------|------|
| 模型加载 | 从本地目录加载模型 |
| 模型推理 | 执行 LLM/VLM 推理 |
| 内存管理 | 统一内存分配与保护 |
| 缓存管理 | KV Cache（RAM + SSD） |
| 连续批处理 | 并发请求调度 |
| 性能优化 | 预填充、生成速度优化 |

**oMLX 端口：** 8000（永久固定）

### 2.2 ZZGate 职责（统一网关）

| 职责 | 说明 |
|------|------|
| 模型接入 | 统一模型注册与发现 |
| 模型路由 | 请求路由与模型选择 |
| API 认证 | 统一认证与授权 |
| 请求管理 | 限流、重试、熔断 |
| 多模型调度 | 模型切换与负载均衡 |
| 调用监控 | 请求统计与性能监控 |

**ZZGate 端口：** 8001（永久固定）

### 2.3 边界原则

```
业务系统
    ↓
ZZGate（统一网关层）
    ↓
oMLX（底层推理层）
    ↓
Mac Studio M3 Ultra
```

**禁止：**
- ZZGate 侵入 oMLX 核心推理逻辑
- oMLX 承担网关路由职责
- 两者代码混合

---

## 三、接口契约

### 3.1 oMLX 提供的接口

| 接口 | 方法 | 用途 |
|------|------|------|
| `/health` | GET | 健康检查 |
| `/v1/models` | GET | 模型列表 |
| `/v1/models/status` | GET | 模型状态 |
| `/v1/chat/completions` | POST | 聊天补全 |
| `/v1/completions` | POST | 文本补全 |
| `/v1/embeddings` | POST | 文本嵌入 |

### 3.2 ZZGate 提供的接口

| 接口 | 方法 | 用途 |
|------|------|------|
| `/api/v1/health` | GET | 健康检查 |
| `/api/v1/models` | GET | 模型列表 |
| `/api/v1/chat/completions` | POST | 聊天补全 |
| `/api/v1/stats` | GET | 使用统计 |

### 3.3 调用链路

```
业务系统 → ZZGate → oMLX
              ↓
         模型路由选择
              ↓
         请求转发
              ↓
         响应返回
```

---

## 四、当前问题

### 4.1 ZZGate 健康问题

**问题：** Olla API 未连接

**可能原因：**
1. Olla 进程启动但 API 服务未就绪
2. Olla 与 oMLX 连接配置问题
3. Olla 内核版本兼容性问题

**建议：** 由 ZZGate 项目负责人检查 Olla 配置

### 4.2 模型状态未知

**问题：** 所有模型 availability state 为 "unknown"

**可能原因：**
1. ZZGate 未正确获取 oMLX 模型状态
2. 连接池未初始化
3. 健康检查未通过导致状态未更新

---

## 五、协同建议

### 5.1 短期行动

| 任务 | 负责人 | 优先级 |
|------|--------|--------|
| 修复 Olla API 连接 | ZZGate 项目 | 高 |
| 验证模型状态同步 | ZZGate 项目 | 高 |
| 测试完整调用链路 | 联合测试 | 中 |

### 5.2 长期建设

| 任务 | 说明 |
|------|------|
| 统一认证体系 | ZZGate 与 oMLX 共享认证 |
| 统一监控指标 | ZZGate 聚合 oMLX 指标 |
| 统一错误处理 | 标准化错误码与重试 |

---

## 六、结论

### 6.1 边界确认

| 系统 | 职责 | 状态 |
|------|------|------|
| oMLX | 底层推理 | ✅ 正常 |
| ZZGate | 统一网关 | ⚠️ Olla API 未连接 |

### 6.2 协同状态

- oMLX 服务正常，性能优秀
- ZZGate 服务运行，但 Olla API 连接异常
- 模型列表同步正常
- 调用链路待验证

### 6.3 下一步

1. ZZGate 项目修复 Olla API 连接
2. 验证完整调用链路
3. 建立统一监控体系

---

**本文档保存在 zezong-dev 分支，作为 oMLX 与 ZZGate 协同参考。**
