# 小弟金融分析师团队 (Xiaodi Financial Analyst Team)

[![版本](https://img.shields.io/badge/版本-v2.1.0-blue.svg)](https://github.com/mx6315909/xiaodi-financial-team)
[![许可证](https://img.shields.io/badge/许可证-MIT-green.svg)](LICENSE)
[![OpenClaw](https://img.shields.io/badge/OpenClaw->=1.0.0-purple.svg)](https://openclaw.ai)

**6 个专业分析师协作完成股票/基金深度分析**

---

## 🎯 核心价值

| 痛点 | 解决方案 |
|------|----------|
| 金融产品多，分析不过来 | 6 个专业分析师并行分析 |
| 持仓复杂，复盘耗时 | 自动生成结构化报告 |
| 决策难，不敢下手 | 综合评分 + 操作建议 |

---

## 👥 团队成员

| 分析师 | 职责 | 核心能力 |
|--------|------|----------|
| 🏭 **产业分析师** | 行业趋势、公司定位 | 产业链分析、竞争格局 |
| 📊 **估值分析师** | 财务数据、估值判断 | PE/PB/DCF、同业对比 |
| 📈 **技术分析师** | K线形态、买卖信号 | 支撑压力、趋势判断 |
| ⚠️ **风险分析师** | 风险排查、预警提示 | 财务风险、舆情风险 |
| 💵 **资金分析师** | 资金流向、主力动向 | 北向资金、机构持仓 |
| 🎯 **策略师** | 综合决策、操作建议 | 仓位管理、买卖策略 |

---

## 💰 支持产品

### 股票分析
- A股（沪深两市）
- 港股
- 美股（部分）

### 基金分析
- 股票型基金
- 混合型基金
- QDII 基金（规划中）

---

## 📊 三档报告模式

| 模式 | 耗时 | 适用场景 |
|------|------|----------|
| **快速版** | ~30秒 | 盘前快速诊断 |
| **标准版** | ~90秒 | 日常分析 |
| **专业版** | ~3-5分钟 | 深度研究 |

---

## 🚀 快速开始

### 安装

```bash
# 克隆仓库
git clone https://github.com/mx6315909/xiaodi-financial-team.git

# 进入目录
cd xiaodi-financial-team

# 安装依赖
pip install -r requirements.txt

# 运行安装脚本（可选）
./install.sh
```

### 使用

在 OpenClaw 对话中提及以下关键词即可触发：

- "股票分析"
- "个股诊断"
- "持仓复盘"
- "基金推荐"

---

## ⚠️ 安装前须知

### 环境变量要求
本技能会读取以下环境变量（需用户自行配置）：
- `ZHIPU_API_KEY` - 智谱 AI 密钥（可选）
- `BROWSERLESS_URL` - 浏览器服务地址（可选）
- `BROWSERLESS_API_KEY` - 浏览器服务密钥（可选）

### 配置文件访问
本技能会读取 `~/.openclaw/openclaw.json` 以自动适配 OpenClaw 配置的模型。

### 外部 HTTP 请求
本技能会向以下外部 API 发起请求：
- `https://open.bigmodel.cn/api/paas/v4` - 智谱 AI API
- `https://push2.eastmoney.com` - 东方财富行情 API
- `https://quote.eastmoney.com` - 东方财富行情页面

---

## 📦 依赖

### 必需
- OpenClaw >= 1.0.0
- Python >= 3.9

### 可选
- `akshare` >= 1.10.0 - 实时行情、财务数据
- `browserless` - PE/PB 财务数据

---

## 📝 版本历史

### v2.1.0 (2026-03-24)
- ✅ 修复 SSL 验证关闭问题
- ✅ 替换 subprocess curl 为 urllib.request
- ✅ 完善元数据声明（环境变量、外部API）
- ✅ 添加安装前安全提示
- ✅ 清理硬编码敏感信息

### v2.0.0 (2026-03-22)
- 6 个专业分析师团队
- 三档报告模式
- 自动适配 OpenClaw 模型
- 分析师迭代优化机制

---

## 📄 许可证

[MIT License](LICENSE)

---

## 🔗 相关链接

- **OpenClaw 官网**: https://openclaw.ai
- **ClawHub 技能市场**: https://clawhub.ai
- **问题反馈**: https://github.com/mx6315909/xiaodi-financial-team/issues

---

**作者**: 小弟 (xiaodi)  
**邮箱**: mxbot-xiaodi@agentmail.to