# Print Queue Sentry - 打印队列异常预警系统

采集全院打印 Spooler 日志，用 EWMA 控制图建立基线，把打印队列积压作为 HIS 性能下降的先行指标，提前告警信息科。

## 项目背景

在医院环境中，打印队列异常往往是 HIS（医院信息系统）性能下降的早期信号。当打印机队列积压时，通常意味着：
- 服务器负载过高
- 打印服务进程卡顿
- 网络出现问题
- 硬件设备故障

本系统通过实时监控打印队列状态，使用统计过程控制（SPC）中的 EWMA（指数加权移动平均）控制图技术，建立正常基线，当队列行为偏离基线时提前发出告警。

## 核心功能

- **打印队列采集**：通过 Windows WMI/Spooler API 采集实时队列状态
- **EWMA 控制图分析**：基于历史数据建立基线，检测异常波动
- **多级告警**：INFO / WARNING / CRITICAL 三级告警
- **实时可视化**：护士站大屏、WebSocket 实时推送
- **REST API**：提供完整的数据 API 接口
- **跨平台 CLI**：TypeScript 命令行工具

## 技术架构

```
print-queue-sentry/
├── src/
│   ├── python/           # Python 数据采集 + 分析引擎
│   │   ├── collector.py        # 打印队列采集
│   │   ├── ewma_engine.py      # EWMA 控制图引擎
│   │   ├── baseline_manager.py # 基线持久化
│   │   ├── alert_engine.py     # 告警规则引擎
│   │   ├── main.py            # 主程序入口
│   │   └── api_server.py      # FastAPI REST API
│   ├── ts/              # TypeScript CLI + Web 服务
│   │   ├── cli.ts             # 命令行入口
│   │   ├── python_bridge.ts   # Python 桥接层
│   │   ├── websocket_server.ts # WebSocket 服务
│   │   └── web_api.ts         # Express 代理 API
│   └── web/             # 前端可视化
│       ├── dashboard.html      # 护士站大屏
│       └── ewma_chart.js      # EWMA 控制图模块
├── scripts/             # 部署脚本
├── tests/               # 测试文件
└── docs/                # 文档
```

## 安装

### 前置要求

- Python 3.9+
- Node.js 18+
- Windows Server / Windows 10+（打印 Spooler API 仅 Windows 可用）

### 安装步骤

1. **克隆项目**
```bash
git clone <repository-url>
cd print-queue-sentry
```

2. **安装 Python 依赖**
```bash
pip install -r requirements.txt
```

3. **安装 Node.js 依赖**
```bash
npm install
```

4. **编译 TypeScript**
```bash
npm run build
```

## 使用方法

### 快速开始

#### 演示模式（无需真实打印服务器）

```bash
cd print-queue-sentry
python src/python/main.py --demo
```

这将使用模拟数据循环展示正常、轻度积压、严重积压三种场景。

#### 真实监控模式

```bash
# 配置打印机列表（编辑 config.yaml）
python src/python/main.py
```

### CLI 命令

```bash
# 实时监控（带颜色输出）
print-queue-sentry monitor

# 单次采集快照
print-queue-sentry snapshot

# 查看当前基线
print-queue-sentry baseline show

# 查看系统状态
print-queue-sentry status

# 查看最近告警
print-queue-sentry alerts recent --count 20

# 健康检查
print-queue-sentry health
```

### Web 大屏

启动服务后访问 `http://localhost:3000` 查看可视化看板。

## 配置说明

### config.yaml 主要配置项

```yaml
monitoring:
  interval: 60              # 采集间隔（秒）
  dry_run_mode: false        # 演示模式

alert:
  thresholds:
    info: 1.5   # σ 倍数
    warning: 2.0
    critical: 3.0
    max_age_seconds: 300     # 最大队列等待时间

baseline:
  window_size: 100          # 建立基线的历史数据点数
  lambda: 0.3               # EWMA 平滑系数

printers:
  - host: \\printsrv001
    name: 门诊打印机001
    enabled: true
```

## EWMA 控制图说明

EWMA（指数加权移动平均）控制图是一种统计过程控制工具，适用于检测持续性的小幅漂移。

- **λ（lambda）**：平滑系数，越接近 1 越重视近期数据
- **UCL/LCL**：控制上限/下限，基于历史数据计算
- **process_mean**：过程均值

当新的 EWMA 统计量超过控制限时，系统判定为异常，发出告警。

## 目录结构

```
print-queue-sentry/
├── data/                   # 数据存储
│   ├── baseline.json       # EWMA 基线参数
│   └── alert_history.json  # 告警历史
├── logs/                   # 日志文件
│   ├── print-queue-sentry.log
│   └── alerts.jsonl        # 告警日志（JSONL 格式）
├── src/
│   ├── python/             # Python 后端
│   ├── ts/                 # TypeScript CLI
│   └── web/                # Web 前端
└── scripts/                # 部署脚本
```

## 开发

### 运行测试

```bash
# Python 测试
pytest tests/python/ -v

# Node.js 测试
npm test

# 集成测试
npm run test:integration
```

### 构建

```bash
npm run build
```

## 常见问题

**Q: 提示 "Print Spooler API 不可用"**
A: 本系统依赖 Windows 打印 Spooler 服务。请确保在 Windows 环境下运行，或使用 `--demo` 参数进入演示模式。

**Q: 如何添加新的打印机？**
A: 在 `config.yaml` 的 `printers` 列表中添加新的打印机配置。

**Q: 告警没有收到邮件通知**
A: 检查 `config.yaml` 中的 SMTP 配置是否正确，确保网络可以访问邮件服务器。

## License

MIT License

---

## 支持作者

如果您觉得这个项目对您有帮助，欢迎打赏支持！
Wechat:gdgdmp
![Buy Me a Coffee](buymeacoffee.png)

**Buy me a coffee (crypto)**

| 币种 | 地址 |
|------|------|
| BTC | `bc1qc0f5tv577z7yt59tw8sqaq3tey98xehy32frzd` |
| ETH / USDT | `0x3b7b6c47491e4778157f0756102f134d05070704` |
| SOL | `6Xuk373zc6x6XWcAAuqvbWW92zabJdCmN3CSwpsVM6sd` |