# evidence-trading

**Evidence-Trading（股票量化工具）公开快照站** —— 由本机 stockquant 服务每日生成数据快照，经 git 推送到本仓库后由 GitHub Pages 自动发布为公开 H5 站。

- 公开地址：`https://jeffrey-zbw.github.io/evidence-trading/`（GitHub Pages，唯一公网渠道）
- 数据更新：交易日（周一至周五）14:45 快照 + 部署
- ⚠️ 所有数据均为 AI 基于盘面技术推演的**模拟输出，不构成任何投资建议**

## 目录结构

```
├── index.html            # 根路径跳转到 frontend/index.html（相对路径，兼容 Pages 子目录）
├── vercel.json           # 旧 Vercel 配置（2026-12-02 起停用，仅存档）
├── .vercel/              # 旧 Vercel 项目信息（已停用，git 忽略）
├── frontend/             # 单文件 H5（Vue3 + Element Plus + axios，依赖全部 vendor/ 本地化，无 CDN）
│   ├── index.html        # 页面本体（复盘 / 计划 / 持仓 / 实时行情 / 回测）
│   └── vendor/           # vue / element-plus / axios 静态资源
├── backend/
│   ├── api.js            # Vercel Serverless：构建期把 data/*.json 打进函数提供 /api/*；实时行情直接调腾讯财经；回测返回 mock（与本地一致）
│   ├── app.py            # 本地 FastAPI 版（uvicorn :8000，依赖 stockquant 的 market/analysis/risk bot，供本地联调）
│   └── snapshot_export.py# 14:45 快照导出脚本（stockquant API → data/*.json）
├── data/                 # 每日快照 JSON（Pages 静态直读，前端 fetch 相对路径）
│   ├── market_summary.json   # 大盘摘要 + 14:30 关口判定
│   ├── daily_picks.json      # 每日精选池（含评分/报告文件）
│   ├── trading_plan.json     # 交易计划
│   ├── risk_check.json       # 风控检查（风险/提醒/持仓来源）
│   └── latest_quotes.json    # 实时行情快照（早期版本产物）
└── docs/
    └── 岗位说明书.md          # 项目岗位说明
```

## 快照流水线（14:45，交易日）

1. `snapshot_export.py` 从本机 stockquant 服务（默认 `http://127.0.0.1:8787`，`BASE_OVERRIDE` 可改）拉取关口判定 / 精选池 / 交易计划 / 风控 / 持仓（`X-Auth` 取自 `~/stockquant/.env`）
2. 铁律：**全部取数成功后**才在 `data/` 下建 tmp 目录写全量文件，再逐个原子替换；任何一步失败即非零退出并打印原因，**绝不写旧数据/半套数据**；所有输出带「不构成投资建议」
3. `git commit` + `push` 本仓库
4. GitHub Pages 感知 main 分支 push，自动构建发布，公开站数据更新

## 本地使用

```bash
# H5 本地跑（FastAPI + 静态，端口 8000）
python3 backend/app.py

# 手动跑一次快照（不依赖 14:45 定时）
python3 backend/snapshot_export.py
```

## 本地 API 一览（backend/app.py）

`/api/health` `/api/status` `/api/picks?n=` `/api/quote/{symbol}` `/api/kline/{symbol}?days=` `/api/backtest`（POST）`/api/risk/check` `/api/risk/alert` `/api/market/summary` `/api/trading/plan` `/api/portfolio`

## 安全与隐私

- 仓库内只有匿名化 JSON 与前端代码，**无任何密钥**（`.env` 在 `~/stockquant/`，git 不跟踪）
- 快照流水线依赖本机 SSH 私钥（`D:\stockquant-ssh`，仅本机存在，不入仓库）

> AI生成
