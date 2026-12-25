# oMLX 隔离测试环境方案
## 项目编号：ZZOMLX-002 V1.0
## 创建日期：2026-12-26

---

## 一、当前环境状态

### 1.1 正式服务状态

| 服务 | 端口 | 状态 | PID |
|------|------|------|-----|
| oMLX | 8000 | ✅ 运行中 | 3348 |
| ZZGate | 8001 | ✅ 运行中 | 89567 |

### 1.2 当前配置

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 8000,
    "log_level": "info"
  },
  "model": {
    "model_dirs": ["/Users/kk/.omlx/models"]
  },
  "memory": {
    "prefill_memory_guard": true,
    "memory_guard_tier": "aggressive",
    "memory_guard_custom_ceiling_gb": 98.0
  }
}
```

---

## 二、隔离测试环境设计

### 2.1 端口规划

| 环境 | 端口 | 用途 | 状态 |
|------|------|------|------|
| 正式 oMLX | 8000 | 生产服务 | ✅ 固定 |
| 正式 ZZGate | 8001 | 生产网关 | ✅ 固定 |
| **测试 oMLX** | **8002** | **开发测试** | 🆕 新增 |
| **测试 ZZGate** | **8003** | **开发测试** | 🆕 新增 |

### 2.2 目录规划

| 目录 | 用途 |
|------|------|
| `~/.omlx/models` | 正式模型目录 |
| `~/.omlx-dev/models` | 测试模型目录（可选） |
| `~/.omlx-dev/settings.json` | 测试环境配置 |
| `~/.omlx-dev/cache` | 测试缓存目录 |

### 2.3 配置文件

**测试环境配置：** `~/.omlx-dev/settings.json`

```json
{
  "version": "1.0",
  "server": {
    "host": "127.0.0.1",
    "port": 8002,
    "log_level": "debug",
    "auto_start_on_launch": false
  },
  "model": {
    "model_dirs": ["/Users/kk/.omlx-dev/models"],
    "model_dir": "/Users/kk/.omlx-dev/models"
  },
  "memory": {
    "prefill_memory_guard": true,
    "memory_guard_tier": "aggressive",
    "memory_guard_custom_ceiling_gb": 48.0,
    "soft_threshold": 0.95,
    "hard_threshold": 0.98
  },
  "scheduler": {
    "max_concurrent_requests": 4
  },
  "cache": {
    "paged_ssd_cache_dir": "/Users/kk/.omlx-dev/cache"
  }
}
```

---

## 三、隔离测试启动方式

### 3.1 命令行启动

```bash
# 使用测试配置启动隔离环境
omlx serve \
  --config ~/.omlx-dev/settings.json \
  --port 8002 \
  --host 127.0.0.1
```

### 3.2 环境变量方式

```bash
export OMLX_CONFIG_DIR=~/.omlx-dev
export OMLX_PORT=8002
export OMLX_HOST=127.0.0.1

omlx serve
```

### 3.3 验证测试环境

```bash
# 检查测试环境健康状态
curl http://127.0.0.1:8002/health

# 检查正式环境健康状态
curl http://127.0.0.1:8000/health
```

---

## 四、测试场景设计

### 4.1 功能测试

| 测试项 | 方法 | 通过标准 |
|--------|------|----------|
| 模型加载 | 加载测试模型 | 成功加载无报错 |
| 推理请求 | 发送测试请求 | 正常返回结果 |
| 缓存命中 | 重复相同请求 | 缓存生效 |
| 并发处理 | 多请求并发 | 无崩溃 |
| 内存保护 | 高负载测试 | 保护机制触发 |

### 4.2 性能测试

| 测试项 | 工具 | 指标 |
|--------|------|------|
| TTFT | 官方基准测试 | < 2s |
| PP速度 | 官方基准测试 | > 100 tok/s |
| TG速度 | 官方基准测试 | > 30 tok/s |
| 内存占用 | 系统监控 | < 48GB |

### 4.3 稳定性测试

| 测试项 | 方法 | 通过标准 |
|--------|------|----------|
| 长时间运行 | 持续运行24小时 | 无崩溃 |
| 请求失败率 | 混合请求测试 | < 1% |
| 内存泄漏 | 长时间监控 | 无持续增长 |

---

## 五、测试流程

### 5.1 测试前检查

```bash
# 1. 确认正式环境正常运行
curl http://127.0.0.1:8000/health

# 2. 确认测试环境配置正确
cat ~/.omlx-dev/settings.json

# 3. 确认测试端口未被占用
lsof -i :8002
```

### 5.2 测试执行

```bash
# 启动测试环境
omlx serve --config ~/.omlx-dev/settings.json &

# 运行测试
python -m pytest tests/ -v --tb=short

# 停止测试环境
kill %1
```

### 5.3 测试后验证

```bash
# 确认正式环境未受影响
curl http://127.0.0.1:8000/health

# 检查测试环境日志
tail -f ~/.omlx-dev/logs/server.log
```

---

## 六、安全纪律

### 6.1 禁止事项

| 禁止项 | 原因 |
|--------|------|
| 停止正式 oMLX 服务 | 影响生产 |
| 占用正式 8000 端口 | 端口冲突 |
| 修改正式服务配置 | 生产风险 |
| 删除已有模型 | 数据丢失 |
| 重复下载已有模型 | 资源浪费 |
| 同时加载过多模型 | 内存耗尽 |

### 6.2 必须事项

| 必须项 | 原因 |
|--------|------|
| 测试前确认正式环境状态 | 避免影响 |
| 使用独立测试端口 | 避免冲突 |
| 使用独立配置目录 | 避免污染 |
| 测试后验证正式环境 | 确保稳定 |
| 记录测试日志 | 可追溯 |

---

## 七、下一步行动

| 任务 | 状态 | 优先级 |
|------|------|--------|
| 创建测试配置目录 | ⏳ 待执行 | 高 |
| 创建测试配置文件 | ⏳ 待执行 | 高 |
| 启动测试环境验证 | ⏳ 待执行 | 高 |
| 运行功能测试 | ⏳ 待执行 | 中 |
| 运行性能基准测试 | ⏳ 待执行 | 中 |

---

**本文档保存在 zezong-dev 分支，作为 oMLX 项目治理资产。**
