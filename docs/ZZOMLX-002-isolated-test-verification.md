# oMLX 隔离测试验证报告
## 项目编号：ZZOMLX-002 V1.0
## 测试日期：2026-12-26
## 测试环境：隔离测试环境（端口 8002）

---

## 一、测试执行记录

### 1.1 测试环境启动

**启动命令：**
```bash
omlx serve \
  --model-dir ~/.omlx-dev/models \
  --host 127.0.0.1 \
  --port 8002 \
  --log-level debug \
  --memory-guard aggressive \
  --memory-guard-gb 48 \
  --paged-ssd-cache-dir ~/.omlx-dev/cache \
  --hot-cache-max-size 4GB \
  --max-concurrent-requests 4
```

**启动结果：**
- PID: 93474
- 状态: ✅ 成功启动

### 1.2 健康检查验证

**测试端点：** `GET /health`

**响应：**
```json
{
  "status": "healthy",
  "default_model": null,
  "engine_pool": {
    "model_count": 0,
    "loaded_count": 0,
    "final_ceiling": 51539607552,
    "current_model_memory": 0
  },
  "mcp": null,
  "pid": 93474
}
```

**验证结果：** ✅ 测试环境健康检查正常

### 1.3 正式环境验证

**测试端点：** `GET /health` (端口 8000)

**响应：**
```json
{
  "status": "healthy",
  "default_model": "Qwen4-35B-A3B-oQ4e-mtp",
  "engine_pool": {
    "model_count": 8,
    "loaded_count": 1,
    "final_ceiling": 93891533370,
    "current_model_memory": 23535950307
  },
  "mcp": null,
  "pid": 3348
}
```

**验证结果：** ✅ 正式环境未受影响

---

## 二、发现的问题

### 2.1 配置参数问题

**问题：** `--hot-cache-max-size` 参数不支持百分比格式

**错误信息：**
```
Configuration error: Invalid hot_cache_max_size: Invalid size string: 10%
```

**解决方案：** 使用具体大小格式，如 `4GB`、`8GB`

**状态：** ✅ 已修复

### 2.2 API 密钥问题

**问题：** 测试环境需要 API 密钥才能访问 `/v1/models` 和 `/api/status`

**分析：** 测试环境继承了正式环境的安全配置

**解决方案：** 
1. 测试环境配置中添加 API 密钥
2. 或使用 `--headless` 模式启动（不推荐用于测试）

**状态：** ⚠️ 待完善

### 2.3 模型目录为空

**问题：** `~/.omlx-dev/models` 目录为空，无可用模型

**分析：** 测试环境使用独立模型目录，避免污染正式环境

**解决方案：**
1. 创建小型测试模型用于验证
2. 或符号链接正式模型（只读）

**状态：** ⚠️ 待完善

---

## 三、测试结论

### 3.1 已验证功能

| 功能 | 验证结果 | 说明 |
|------|----------|------|
| 服务启动 | ✅ 成功 | 端口 8002 正常监听 |
| 健康检查 | ✅ 正常 | `/health` 返回 healthy |
| 正式环境隔离 | ✅ 正常 | 端口 8000 未受影响 |
| 内存保护配置 | ✅ 正常 | 48GB 上限生效 |
| 缓存目录配置 | ✅ 正常 | 独立缓存目录 |

### 3.2 待完善功能

| 功能 | 问题 | 优先级 |
|------|------|--------|
| API 密钥配置 | 测试环境需要密钥 | 中 |
| 测试模型准备 | 目录为空 | 中 |
| 并发测试 | 未执行 | 中 |
| 性能对比测试 | 未执行 | 低 |

---

## 四、改进建议

### 4.1 测试环境配置优化

**建议配置：**
```json
{
  "server": {
    "port": 8002,
    "host": "127.0.0.1",
    "log_level": "debug"
  },
  "auth": {
    "api_key": "test-key-for-isolated-env",
    "skip_api_key_verification": false
  },
  "model": {
    "model_dir": "~/.omlx-dev/models"
  }
}
```

### 4.2 测试模型准备

**方案 A：下载小型测试模型**
```bash
# 下载 Qwen3.5-0.8B-OptiQ-4bit 作为测试模型
omlx serve --model-dir ~/.omlx-dev/models \
  --download Qwen3.5-0.8B-OptiQ-4bit
```

**方案 B：符号链接正式模型（只读）**
```bash
ln -s ~/.omlx/models/mlx-community/Qwen3.5-0.8B-OptiQ-4bit \
  ~/.omlx-dev/models/Qwen3.5-0.8B-OptiQ-4bit
```

### 4.3 测试脚本准备

**建议创建测试脚本：**
```bash
#!/bin/bash
# test-isolated-env.sh

# 1. 启动测试环境
omlx serve --port 8002 --model-dir ~/.omlx-dev/models &

# 2. 等待服务就绪
sleep 10

# 3. 执行健康检查
curl -s http://127.0.0.1:8002/health

# 4. 执行功能测试
python -m pytest tests/ -v --tb=short

# 5. 停止测试环境
kill %1
```

---

## 五、下轮任务

| 任务 | 优先级 | 说明 |
|------|--------|------|
| 完善测试环境配置 | 高 | 添加 API 密钥 |
| 准备测试模型 | 高 | 下载或链接小型模型 |
| 创建测试脚本 | 中 | 自动化测试流程 |
| 执行并发测试 | 中 | 验证多请求处理 |
| 执行性能对比 | 低 | 对比正式/测试环境 |

---

**本报告记录隔离测试环境实际验证过程，作为递归改进证据。**
