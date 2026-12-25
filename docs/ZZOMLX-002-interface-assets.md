# oMLX 官方接口资产清单
## 项目编号：ZZOMLX-002 V1.0
## 研究日期：2026-12-25
## 研究分支：zezong-dev

---

## 一、官方 API 端点清单

### 1.1 健康检查与状态

| 端点 | 方法 | 用途 | 状态 |
|------|------|------|------|
| `/health` | GET | 服务健康检查 | ✅ 官方已支持 |
| `/api/status` | GET | 服务器状态 | ✅ 官方已支持 |
| `/v1/models/status` | GET | 模型状态扩展端点 | ✅ 官方已支持 |

### 1.2 模型管理

| 端点 | 方法 | 用途 | 状态 |
|------|------|------|------|
| `/v1/models` | GET | 列出可用模型 | ✅ 官方已支持 |
| `/v1/models/{model_id}` | GET | 获取单个模型信息 | ✅ 官方已支持 |
| `/v1/models/{model_id}/load` | POST | 加载模型 | ✅ 官方已支持 |
| `/v1/models/{model_id}/unload` | POST | 卸载模型 | ✅ 官方已支持 |

### 1.3 推理接口

| 端点 | 方法 | 用途 | 状态 |
|------|------|------|------|
| `/v1/chat/completions` | POST | 聊天补全（流式） | ✅ 官方已支持 |
| `/v1/completions` | POST | 文本补全（流式） | ✅ 官方已支持 |
| `/v1/messages` | POST | Anthropic Messages API | ✅ 官方已支持 |
| `/v1/responses` | POST | OpenAI Responses API | ✅ 官方已支持 |
| `/v1/embeddings` | POST | 文本嵌入 | ✅ 官方已支持 |
| `/v1/rerank` | POST | 文档重排序 | ✅ 官方已支持 |
| `/v1/systemone` | POST | 决策模型 | ✅ 官方已支持 |
| `/v1/decisions` | POST | 决策接口 | ✅ 官方已支持 |

### 1.4 工具接口

| 端点 | 方法 | 用途 | 状态 |
|------|------|------|------|
| `/v1/tokenize` | POST | 分词 | ✅ 官方已支持 |
| `/v1/detokenize` | POST | 反分词 | ✅ 官方已支持 |
| `/tokenize` | POST | 分词（兼容） | ✅ 官方已支持 |
| `/detokenize` | POST | 反分词（兼容） | ✅ 官方已支持 |

---

## 二、核心模块架构

### 2.1 服务器核心

| 模块 | 文件 | 职责 |
|------|------|------|
| 服务器 | `omlx/server.py` | FastAPI 主服务器，API 路由 |
| 调度器 | `omlx/scheduler.py` | 连续批处理调度 |
| 引擎池 | `omlx/engine_pool.py` | 多模型引擎管理 |
| 内存监控 | `omlx/memory_monitor.py` | GPU 内存跟踪 |
| 服务器指标 | `omlx/server_metrics.py` | 运行指标聚合 |

### 2.2 缓存系统

| 模块 | 文件 | 职责 |
|------|------|------|
| 分页缓存 | `omlx/cache/paged_cache.py` | KV Cache 管理 |
| SSD 缓存 | `omlx/cache/paged_ssd_cache.py` | 冷缓存 SSD 存储 |
| 前缀缓存 | `omlx/cache/prefix_cache.py` | 前缀共享缓存 |
| 视觉缓存 | `omlx/cache/vision_feature_cache.py` | VLM 特征缓存 |

### 2.3 模型管理

| 模块 | 文件 | 职责 |
|------|------|------|
| 模型注册 | `omlx/model_registry.py` | 模型发现与注册 |
| 模型设置 | `omlx/model_settings.py` | 模型级配置 |
| 模型配置文件 | `omlx/model_profiles.py` | 命名配置组合 |
| 适配器 | `omlx/adapter/` | 模型适配器 |

---

## 三、关键能力确认

### 3.1 官方已具备的能力

| 能力 | 实现位置 | 说明 |
|------|----------|------|
| 连续批处理 | `scheduler.py` | 基于 mlx-lm BatchGenerator |
| 分层 KV 缓存 | `cache/paged_cache.py` | 热缓存(RAM) + 冷缓存(SSD) |
| 前缀缓存 | `cache/prefix_cache.py` | 跨请求复用 |
| 多模型服务 | `engine_pool.py` | LRU 驱逐机制 |
| 模型固定 | `model_settings.py` | 常驻内存 |
| 模型 TTL | `model_settings.py` | 空闲自动卸载 |
| 内存保护 | `memory_monitor.py` | 防止系统 OOM |
| 进程内存限制 | `process_memory_enforcer.py` | 总内存限制 |
| 基准测试 | `eval/` | PP/TG 性能测试 |
| 使用历史 | `usage_history.py` | 按模型统计 |

### 3.2 监控指标获取方式

| 指标 | 获取方式 | 官方支持 |
|------|----------|----------|
| 服务健康状态 | `GET /health` | ✅ |
| 当前运行版本 | `GET /api/status` | ✅ |
| 已安装模型 | `GET /v1/models` | ✅ |
| 已加载模型 | `GET /v1/models/status` | ✅ |
| 模型内存占用 | `GET /v1/models/status` | ✅ |
| Mac 统一内存 | 系统 API | ⚠️ 需封装 |
| 推理速度 | `server_metrics.py` | ✅ |
| 实时请求数量 | `server_metrics.py` | ✅ |
| 请求等待队列 | `scheduler.py` | ✅ |
| Token 消耗统计 | `server_metrics.py` | ✅ |
| RAM 缓存状态 | `cache/paged_cache.py` | ✅ |
| SSD 缓存状态 | `cache/paged_ssd_cache.py` | ✅ |
| 缓存命中率 | `server_metrics.py` | ✅ |
| 推理错误记录 | `server.py` 日志 | ✅ |
| 模型加载/卸载状态 | `GET /v1/models/status` | ✅ |
| GPU 资源使用 | `memory_monitor.py` | ✅ |

---

## 四、ZZGate 边界确认

### oMLX 负责（底层）

- 模型加载与推理执行
- 内存与算力管理
- KV Cache 管理（RAM + SSD）
- 连续批处理调度
- 推理性能优化

### ZZGate 负责（网关层）

- 模型统一接入
- 模型路由与切换
- API 认证与授权
- 请求管理与限流
- 多模型调度策略

### 边界原则

```
业务系统 → ZZGate → oMLX
              ↑
         统一网关层
         不侵入推理核心
```

---

## 五、已有资产复用清单

### 5.1 oMLX 官方能力（直接复用）

| 资产 | 用途 | 复用方式 |
|------|------|----------|
| OpenAI 兼容 API | 推理接口 | 直接调用 |
| Anthropic API | Claude 兼容 | 直接调用 |
| 管理后台 | 监控管理 | Web 访问 |
| CLI 工具 | 服务管理 | 命令行调用 |
| 基准测试 | 性能评估 | 直接运行 |

### 5.2 ZZERP 已有能力（只读研究）

| 资产 | 用途 | 研究状态 |
|------|------|----------|
| Mac 计算资源监控 | 系统状态 | 待研究 |
| 接口整合经验 | API 设计 | 待研究 |

---

## 六、性能基准研究方向

### 6.1 当前硬件环境

| 项目 | 配置 |
|------|------|
| 设备 | Mac Studio M3 Ultra |
| 内存 | 96GB 统一内存 |
| 主力模型 | Qwen4-35B-A3B-oQ4e-mtp |
| 端口 | oMLX: 8000, ZZGate: 8001 |

### 6.2 待测试指标

| 指标 | 测试方法 | 优先级 |
|------|----------|--------|
| 首字响应时间 (TTFT) | 官方基准测试 | 高 |
| 提示词处理速度 (PP) | 官方基准测试 | 高 |
| 正文生成速度 (TG) | 官方基准测试 | 高 |
| 不同上下文内存占用 | 压力测试 | 中 |
| 并发效率 | 多请求测试 | 中 |
| 缓存命中效率 | 重复请求测试 | 中 |
| 长时间稳定性 | 持续运行测试 | 中 |
| 内存保护触发 | 极端负载测试 | 低 |

---

## 七、下一步行动

| 任务 | 状态 | 备注 |
|------|------|------|
| 官方源码架构研究 | ✅ 已完成 | 本文档 |
| 接口资产清单整理 | ✅ 已完成 | 本文档 |
| 三分支治理验证 | ✅ 已完成 | main 纯净 |
| 自动同步机制建立 | ✅ 已完成 | GitHub Actions |
| 隔离测试环境方案 | 待开始 | 需规划端口 |
| Mac 硬件性能基准 | 待开始 | 使用官方基准测试 |
| ZZERP 已有能力研究 | 待开始 | 只读研究 |

---

**本文档保存在 zezong-dev 分支，作为 oMLX 项目治理资产。**
