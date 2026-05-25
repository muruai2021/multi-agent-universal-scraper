# Claude Code Skills - multi-agent-universal-scraper

## 技能简介

**multi-agent-universal-scraper** 是一款基于 Claude Code 的智能网页数据采集技能，采用多Agent协作模式，让AI自动完成登录、分析页面结构、适配选择器、验证数据质量等全流程工作。

用户只需提供网址、用户名和密码，AI即可自动识别页面结构、智能配置采集参数，并导出JSON/Excel格式数据。

## 核心特性

- **多Agent协作** - 研究员分析页面结构 → 开发者适配选择器 → 测试员验证完整性 → 评审员评估质量
- **智能自动化** - AI自动分析页面DOM结构、智能检测登录表单和数据表格
- **零配置成本** - 用户无需编写CSS选择器，AI自动推断字段映射
- **多格式导出** - 支持JSON和Excel格式导出
- **通用适配** - 支持任意网站（电商后台、订单系统、评价平台等）

## 工作流程

```
用户输入需求（网址 + 凭据）
         ↓
研究员Agent → 分析网站类型，匹配预置模板
         ↓
开发者Agent → 智能检测表单/表格/分页，生成选择器
         ↓
测试员Agent → 验证数据完整性和准确性
         ↓
评审员Agent → 评估数据质量，确认导出
```

## 触发词

| 触发词 | 功能 |
|--------|------|
| 帮我采集这个网页 | 启动智能采集流程 |
| 抓取这个网页数据 | 采集指定页面数据 |
| 数据采集 | 通用数据采集 |
| 采集订单 | 订单数据采集 |
| /采集 | 命令行快捷触发 |

## 快速开始

### 方式一：自然语言交互（推荐）

直接告诉AI：
```
帮我采集这个网页的数据：https://xxx.com/orders
用户: admin
密码: xxx
```

AI会自动：
1. 登录网站
2. 分析页面结构
3. 识别数据表格
4. 生成字段映射
5. 执行采集并导出

### 方式二：命令行调用

```bash
node scraper.js --url https://example.com/data --username user --password pass
```

### 方式三：API调用

```javascript
const { SmartScraper } = require('./scraper');

const scraper = new SmartScraper({
  loginUrl: 'https://example.com/login',
  credentials: { username: '...', password: '...' },
  targetUrl: 'https://example.com/orders'
});

// 智能采集
const data = await scraper.scrape({
  columnMappings: [
    { header: '订单号', selector: 'td:nth-child(1)' },
    { header: '金额', selector: 'td:nth-child(2)' }
  ]
});

// 导出Excel
await scraper.export(data, { format: 'xlsx' });
```

## 预置模板

技能内置多种网站模板，开箱即用：

| 模板类型 | 适用场景 | 状态 |
|----------|----------|------|
| 电商订单 | 淘宝/京东/拼多多商家后台 | 规划中 |
| 民宿订单 | 百居易Hostex | 已实现 |
| 财务报表 | 通用财务报表 | 规划中 |
| 社交媒体 | 社交平台数据采集 | 规划中 |

## 错误处理

| 错误码 | 场景 | 处理方式 |
|--------|------|----------|
| E001 | URL无效 | 检查格式，自动提示 |
| E002 | 登录失败 | 自动重试3次，提示检查凭据 |
| E003 | 选择器失败 | 自动尝试备选选择器 |
| E004 | 登录超时 | 增加等待时间重试 |
| E005 | 需验证码 | 提示用户手动处理 |
| E006 | 页面加载超时 | 自动重试 |
| E007 | 选择器未找到 | 提供候选方案交互确认 |
| E008 | 导出失败 | 保留JSON，降级处理 |
| E009 | Cookie过期 | 自动清除并重新登录 |
| E010 | 网站类型未知 | 切换手动配置模式 |
| E011 | 反爬触发 | 降低请求频率 |

## 目录结构

```
multi-agent-universal-scraper/
├── SKILL.md                    # 主入口（hermes-agent-skill-authoring标准）
├── config/
│   └── templates.yaml          # 网站模板配置
└── references/
    ├── SOP.md                  # 原始SOP文档
    ├── test_pool.md           # 测试用例池
    └── agent-prompts.md        # Agent提示词模板
```

## 技术栈

- **Playwright** ^1.59.1 - 浏览器自动化
- **xlsx** - Excel导出
- **Node.js** - 运行环境

## 安装依赖

```bash
npm install
```

## 注意事项

1. **反爬虫策略** - 部分网站有反爬机制，采集时建议设置适当间隔
2. **登录态** - Cookie有效期通常为7-30天，过期需重新登录
3. **数据安全** - 采集数据仅本地存储，请遵守网站使用条款
4. **权限合规** - 请确保采集行为符合目标网站的服务条款

## License

MIT

## 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 2.0.0 | 2026-05-25 | 多Agent协作模式重构 |
| 1.0.0 | 2026-05-25 | 初始版本 |