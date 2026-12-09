# TreadView 本地实战操作手册（与 US Stock 课程配套）

> **一句话定位**：US Stock 工程教你「为什么这么交易、风控铁律是什么」，**TreadView** 是把这些铁律落成可日常操作的本地决策与风控驾驶舱。  
> **核心理念**：先控风险，再谈出手；任何时候只保留唯一决策入口「现在买吗（`/now`）」，数据不清或触发熔断时默认 fail-closed（拒绝放行）。

---

## 一、主功能入口总览（4 条主线 + 折叠工具区）

日常使用只需围绕左侧导航最上方的 **4 个主线页面** 闭环运转，其余分析/行情工具均折叠在「更多工具」下按需使用，避免信息过载诱导冲动下单。

| 主线入口 | 路径 | 解决什么问题 | 是否需要 LLM |
|---|---|---|---|
| **1. 现在买吗** | `/now` | **唯一买前决策门禁**：拉取实时报价 + 读取个人风控档案与今日熔断状态，算清最大试探股数、参考止损价与 2R 目标价，给出 `BUY / WAIT / HOLD_OFF / NO_GO` 硬结论。 | 否（零成本确定性规则） |
| **2. 持仓观察** | `/portfolio` | **自选股与个人持仓台账**：管理真实观察清单、手填持仓成本与止损线、价格提醒（下方折叠区保留 Paper 模拟账户，与个人真实台账物理隔离）。 | 否 |
| **3. 复盘** | `/journal` | **交易日志与计划快照库**：承接 `/now` 一键带入的买前判断快照（标记为「未平仓 / 计划」，不污染胜率），记录真实平仓盈亏；当日已平仓亏损自动喂给 `v3` 熔断引擎。 | 否 |
| **4. 设置** | `/settings` | **个人风控规则档案 + 系统门禁体检**：持久化资金、风险比例、滑点缓冲、连亏/回撤熔断阈值；查看历史研究、Paper 引擎、实时行情三大 readiness 门禁与 LLM 配置。 | 否（配 LLM 时可选） |

### 折叠在「更多工具」里的辅助页面（按需打开，不作买卖裁决）
- **研究与学习**：
  - `/notes`（交易笔记与实战指南，顶部内置 5 节《本系统实战指南》）
  - `/dashboard`（研究驾驶舱：生成 `evidence-only` 仅证据历史研究卷宗）
  - `/history`（历史研究卷宗库：查看已存档的审计卷宗与结构完整度）
  - `/lab`（多智能体研究实验室：10-Agent 实验讨论与美股重点观察清单）
  - `/copilot`（AI 交易问答终端：解释复盘与指标，不替代 `/now` 做裁决）
- **行情与发现**：`/market`（市场主页）、`/scan`（美股/A股筛选）、`/stock/:symbol`（个股详情 + 实时报价 + SEC 财报 + 新闻）、`/multichart`（多图盯盘）、`/etf`（行业 ETF 板块与 QDII 溢价）、`/dashboard/macro`（宏观面板）、`/reports`（盘报归档）、`/whales`（聪明钱/国会归档）。
- **模拟与实验**：`/tactical`（夜间不盯盘战术指挥所 · CNY/USD 隔离 Paper 子账户）、`/arena`（AI 竞技场）、`/gpu-prices`（GPU 算力价格，需配置供应商 Key）。

---

## 二、标准买前决策流程（每天 5 步闭环）

1. **先配一次风控档案（`/settings`）**  
   打开设置页顶部的 **「个人风控规则档案」** 卡片，填入你的真实参数并点击「保存风控档案」（写入本地 SQLite `desk_profiles` 表，刷新与重启不丢失）：
   - 账户总资金（默认 `$20,000`）
   - 单笔最大风险 %（推荐 `1%`，自动推导单笔最大亏损 `$200`）
   - 单票名义仓位上限 %（推荐 `20%`，自动推导单票上限 `$4,000`）
   - 默认止损幅度 %（默认 `5%`）
   - 每股滑点缓冲（默认 `$0.05`）
   - 连亏熔断笔数（默认 `3` 笔）与当日已实现回撤熔断 %（默认 `2.5%`）

2. **买前只问 `/now`（现在买吗）**  
   - 输入代码（如 `NVDA`、`AAPL`、`MSFT`）或点击快捷标签/已有持仓标签；
   - 顶部状态条会自动显示你的资金、单票上限、今日连亏和日回撤；表单自动带入档案算出的默认最大亏损与止损幅度；
   - 点击 **「告诉我现在能不能买」**，后端执行 `decision/v3-risk-circuit` 6 项硬门禁：
     1. **连亏熔断（VETO）**：今日已平仓连亏达到阈值 → 直接红牌 `NO_GO`，禁止开新仓；
     2. **日回撤熔断（VETO）**：今日已实现亏损占总资金比例达上限 → 直接红牌 `NO_GO`；
     3. **行情通道**：必须有非 mock、带真实供应商时间戳的有效价格；
     4. **波动门限**：单日涨跌绝对值超过 `12%` 噪声过大 → 拒绝追单；
     5. **交易时段**：非美股正常连续竞价时段（盘前/盘后/休市）绝不升级为 `BUY`，只允许 `WAIT` 记计划；
     6. **风险预算与单票上限**：按 `maxShares = min(floor(最大亏损 / (现价 × 止损% + 滑点)), floor(总资金 × 单票上限% / 现价))` 计算最大试探股数，并给出参考止损价与 2R 目标价。

3. **勾选买前防冲动 3 问自检**  
   - 我已写清错在哪里离场（止损位，绝不扛单）
   - 这笔最大亏损在预算内，不会影响心态与生活
   - 不是因为刚大涨怕踏空（FOMO）而临时追买

4. **保存决策快照或一键带入复盘**  
   - 点击 **「仅存本地快照」**：把当前价格、结论、参考止损价（`suggestedStopPrice`）、2R 目标价（`target2RPrice`）与试探股数写入本地 SQLite `decision_snapshots` 表；
   - 或点击 **「一键带入复盘（保存判断快照）」**：自动跳转 `/journal` 预填判断记录，保存为「计划 / 未平仓」（不影响已平仓胜率和熔断统计）。

5. **成交平仓后回 `/journal` 闭环**  
   - 真实平仓后补录出场价与盈亏，`ComputeCircuitState` 会实时重算今日连亏笔数与日回撤百分比，一旦触发熔断，下一次打开 `/now` 会立刻出现红色 **「风控熔断拦截（VETO）」** 横幅。

---

## 三、历史研究卷宗使用方式（`/dashboard` → `/history`）

当你想对一只标的做基本面与历史时点（Point-in-Time）研究，而不是只看盘面时：
1. 进入「更多工具 → 研究与学习 → 研究驾驶舱（`/dashboard`）」；
2. 优先使用 **「仅证据研究包（Evidence-Only Dossier）」**：不依赖 LLM，直接抓取并固化带日期的 Nasdaq 历史 OHLCV、SEC EDGAR 财报披露日与编号、以及标的新闻证据，生成可审计卷宗；
3. 生成完成后到 **历史研究卷宗（`/history`）** 查看 `publishable`（是否通过发布门禁）、`structure_status`、`source_status` 和完整证据明细；
4. 如已配置 LLM（如 DeepSeek / Gemini），可在 `/lab` 运行多智能体实验讨论作为补充视角，但最终下单仍须回到 `/now` 过风控门禁。

---

## 四、数据源与新鲜度机制说明

TreadView 遵循 **「透明标源 + 过期不装新鲜」** 原则，每个接口均通过响应头 `X-Data-Source`、`X-Data-Time`、`X-Data-Stale` 诚实报告数据状态：

| 数据域 | 接口 / 通道 | 数据来源 | 典型状态与说明 |
|---|---|---|---|
| **核心个股实时报价 & 决策** | `/api/quote?syms=...`<br>`/api/decision/now` | Nasdaq 实时报价链（秒级时间戳） | 主线最高优先级，`/now`、`/stock/:symbol`、`/lab` 美股清单均直接复用此通道；在 `/now`、`/portfolio`、`/journal`、`/settings` 顶栏显示为绿色「核心个股实时就绪」。 |
| **本地个人账本与日志** | `/api/desk/*`<br>`/api/trades`<br>`/api/paper-orders/*` | 本地 SQLite 数据库 | 100% 本地持久存储，不依赖外网，毫秒级响应。 |
| **财报 / 个股新闻 / 板块 ETF** | `/api/fundamentals`<br>`/api/news`<br>`/api/etf/sectors` | SEC EDGAR CompanyFacts / Yahoo RSS / 本地 ETF 刷新任务 | 真实权威源，无过期警告。 |
| **实时异动 & 宏观指标** | `/api/market/anomalies`<br>`/api/macro` | 动态派生实时美股异动 / Yahoo Chart 宏观序列 | 宏观指标在非交易时段允许 24h 内最新收盘观察有效；异动接口在静态文件过期时自动切换实时派生模式（零 503 报错）。 |
| **外围批量旧快照** | `/api/market`、`/api/a-market`、`/api/reports`、`/api/flash`、`/api/whales/*`、`/api/arena` | 本地归档历史快照 | 仅供离线浏览与归档参考，页面诚实标注「过期快照」，**严禁作为买前交易依据**。 |

---

## 五、本地启动与日常运维方式

### 1. 环境准备
- **Go 1.22+**（后端 Gin + GORM + SQLite）
- **Node.js 20+ & npm**（前端 React + Vite + Tailwind）
- 可选 `.env`（位于项目根目录或 `app/backend/.env`）：仅在需要使用 AI 问答 / 多智能体实验时配置 `DEEPSEEK_API_KEY` 或 `GEMINI_API_KEY`；**不配任何 LLM 密钥也可完整运行 4 条主线与全部风控门禁**。

### 2. 编译与启动（推荐前后端一体本地托管模式）

```bash
# 1) 构建前端静态产物（输出到 app/frontend/dist）
cd app/frontend
npm install
npm run build

# 2) 编译后端服务
cd ../backend
go build -o /tmp/tradingagents-backend .

# 3) 启动服务（默认监听 http://127.0.0.1:8765）
STOCKGOD_LOCAL_FRONTEND=true \
STOCKGOD_ADMIN_TOKEN_FILE="$(pwd)/.stockgod-admin-token" \
/tmp/tradingagents-backend
```

> **开发热重载模式**：后端按上面启动后，另开终端在 `app/frontend` 运行 `npm run dev`（默认 Vite 端口 `5173`，自动代理 `/api` 到 `:8765`）。

### 3. 启动后快速自检

```bash
# 1. 服务健康检查
curl -s http://127.0.0.1:8765/api/health

# 2. 检查个人风控档案与今日熔断状态
curl -s http://127.0.0.1:8765/api/desk/profile

# 3. 检查实时报价与 v3 决策门禁
curl -s 'http://127.0.0.1:8765/api/decision/now?symbol=NVDA'

# 4. 浏览器打开主入口
# http://127.0.0.1:8765/now
```

### 4. 管理授权与安全边界
- 本机回环访问（`127.0.0.1` / `localhost`）时，前端会自动通过 `/api/admin/session/local` 建立 HttpOnly 短期管理会话，用于保存风控档案、写入复盘记录、保存决策快照与刷新数据，无需手动粘贴令牌；
- 若通过命令行脚本调用写接口（`PUT /api/desk/profile`、`POST /api/trades` 等），在请求头附带 `Authorization: Bearer $(cat app/backend/.stockgod-admin-token)` 即可；
- **安全提醒**：请勿将 `.env`、`.stockgod-admin-token` 或任何 API Key 提交到 Git 仓库。

---

## 六、与 US Stock 课程的对应速查

| US Stock 课程核心纪律 | TreadView 对应落地位置 |
|---|---|
| 单笔最大风险 1% + 滑点缓冲公式 | `/settings` 风控档案 + `/now` `decision/v3-risk-circuit` 自动算股数 |
| 单标的名义仓位上限 20% | `/now` 自动在风险股数与 20% 名义上限股数间取较小值 |
| 连亏 3 笔 / 当日回撤 2.5% 强制停手熔断 | `/journal` 真实平仓自动喂给 `ComputeCircuitState` → `/now` 红色 VETO 拦截 |
| 买前防冲动自检 + 写清止损与 2R 目标 | `/now` 防冲动 3 问 + 止损/2R 快照直存 SQLite & 一键带入 `/journal` |
| 仅证据研究（不靠拍脑袋与消息面 FOMO） | `/dashboard` 仅证据卷宗 + `/history` 审计留档 |
