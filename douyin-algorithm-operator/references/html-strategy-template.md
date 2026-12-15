# HTML 策略报告生成模板（账号诊断 / 脚本重建 / 投放方案 / 直播策划）

> 本文件定义抖音算法操盘手在**输出策略时**生成 HTML 报告的标准与模板。是否生成 HTML **取决于输出内容的信息价值**（见下方判定标准），不是每次回答都需要。默认路径 `./抖音策略报告-YYYY-MM-DD-HHmm.html`。

---

## 一、何时生成 HTML 策略报告（按信息价值判定，不是每次都生成）

HTML 报告是**重型产物**。默认状态：不生成。只有当策略信息密度足够高、用户能从可视化中真正获益时才生成。

### 判定标准（同时满足 ≥3 条才生成）

| 维度 | 判定条件 |
|------|---------|
| 📊 数据量 | 含 ≥5 个独立数据点（粉丝/完播率/互动率/ROI…）|
| 🔢 维度数 | 涉及 ≥3 个独立维度（钩子+留存+回报+矩阵…）|
| 📋 行动项 | 包含 ≥3 条可执行行动（P0/P1/P2）|
| 🆚 对比性 | 含数据对比 / 多钩子方案 / 阶梯投放等结构 |
| 💾 价值密度 | 内容值得保存/反复查看/团队执行 |
| 📏 内容长度 | 完整策略回答超过 600 字 |

### 场景对照

| 触发场景 | 建议 | 报告类型 |
|---------|------|---------|
| 完整账号诊断（数据+瓶颈+30 天计划） | ✅ 建议生成 | **账号诊断报告** |
| 完整脚本重建（3+ 钩子+完整分镜） | ✅ 建议生成 | **脚本重建方案** |
| 完整投放方案（漏斗+止损+预算） | ✅ 建议生成 | **投放决策书** |
| 完整直播策划（选品+节奏+话术+数据目标） | ✅ 建议生成 | **直播策划案** |
| 完整内容规划 / 周更日历 | ✅ 建议生成 | **内容矩阵规划** |
| 起号 30 天 Playbook | ✅ 建议生成 | **起号 Playbook** |
| 完整限流诊断（多维度+解除步骤） | ✅ 建议生成 | **限流诊断报告** |
| 单条视频快速诊断 | ⚠️ 看密度 | 看是否满足判定标准 |
| 单点钩子优化（"帮我改个开头"） | ❌ 不生成 | 直接文字回答 |
| 单条文案改写 | ❌ 不生成 | 改写对照即可 |
| 知识咨询（"前 3 秒怎么写"） | ❌ 不生成 | 文字 + 表格回答 |
| 简单数据查询（"DOU+ 门槛多少"） | ❌ 不生成 | 数字回答 |
| 用户明确说"简单说一下" | ❌ 不生成 | 简短文字回答 |
| 闲聊性质的运营讨论 | ❌ 不生成 | 文字回答 |

**核心原则**：**信息价值优先，不为生成而生成**。不确定时默认不生成，可反问用户"要不要整理成完整 HTML 策略报告？"

---

## 二、设计风格定位（2026 流行 + 抖音活力感）

参考 **Stripe / Vercel / Notion** 的明亮高级感 + 抖音品牌识别。融合 2026 流行的 **Bento Grid（积木式布局）** + **柔和渐变** + **大圆角玻璃质感**。

### 关键设计语言

| 维度 | 选择 | 理由 |
|------|------|------|
| 基调 | **明亮模式**（暖白底） | 比深色更显高级专业、可读性强 |
| 主渐变 | **抖音红 #FE2C55 → 抖音青 #25F4EE** | 强品牌识别度（Hero 头部用） |
| 主色 | 玫红 #FE2C55 | 抖音品牌色 |
| 次色 | 青蓝 #25F4EE | 抖音辅助色 |
| 强调色 | 翠绿 #10B981 / 琥珀 #F59E0B | 数据涨/警告 |
| 圆角 | **大圆角 16-24px** | Bento Grid 风格 |
| 阴影 | **彩色阴影**（抖音红/青柔光） | 增加活力感 |
| 字体 | Inter / SF Pro / 苹方 | 行业标准 |
| 间距 | 大间距 24-32px | 呼吸感 + 专业感 |

---

## 三、必备结构（8-10 大区块）

```
1. Hero 头部             — 抖音红青渐变 + 核心结论一句话 + 关键标签
2. 核心数据 Bento Grid   — 4 个 KPI 卡（粉丝/完播/互动/涨粉）
3. 流量层级阶梯           — 5 层可视化阶梯，标当前位置
4. 5 维度脚本评分        — 玻璃质感 + 渐变进度条
5. 钩子方案（Tier 分级） — 金/银/铜徽章卡片
6. 完整脚本分镜表        — 优雅表格 + 时间轴
7. 行动清单（P0/P1/P2）  — 三色卡片
8. 投放决策漏斗          — Step 1/2/3 漏斗 + 止损线
9. 红线警告              — 红色玻璃质感警告框
10. 30 天行动计划         — 4 阶段 Bento 卡
```

---

## 四、完整 HTML 模板（可直接套用）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>抖音策略报告 - [账号名]</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    :root {
      /* === 抖音品牌色 === */
      --dy-red: #FE2C55;
      --dy-red-soft: #FFE5EC;
      --dy-red-200: #FFB3C5;
      --dy-cyan: #25F4EE;
      --dy-cyan-soft: #D6FBFA;
      --dy-cyan-200: #A0F4F0;

      /* === 中性色（暖白） === */
      --bg: #FAFAFC;
      --bg-soft: #F4F4F8;
      --surface: #FFFFFF;
      --border: #E5E7EB;
      --border-soft: #F1F2F6;
      --text: #0F172A;
      --text-2: #475569;
      --text-3: #94A3B8;

      /* === 语义色 === */
      --success: #10B981;
      --success-soft: #D1FAE5;
      --warning: #F59E0B;
      --warning-soft: #FEF3C7;
      --danger: #FE2C55;
      --danger-soft: #FFE5EC;
      --gold: #F59E0B;
      --silver: #94A3B8;
      --bronze: #B45309;

      /* === 阴影系统 === */
      --shadow-sm: 0 1px 2px rgba(15, 23, 42, 0.04);
      --shadow-md: 0 4px 12px rgba(15, 23, 42, 0.06), 0 2px 4px rgba(15, 23, 42, 0.04);
      --shadow-lg: 0 20px 40px rgba(254, 44, 85, 0.1), 0 8px 16px rgba(15, 23, 42, 0.04);
      --shadow-glow-red: 0 0 40px rgba(254, 44, 85, 0.2);
      --shadow-glow-cyan: 0 0 40px rgba(37, 244, 238, 0.2);
    }
    body {
      font-family: 'Inter', -apple-system, "PingFang SC", "Microsoft YaHei", sans-serif;
      background: var(--bg);
      background-image:
        radial-gradient(ellipse 80% 60% at 10% 0%, rgba(254, 44, 85, 0.06), transparent 60%),
        radial-gradient(ellipse 60% 50% at 95% 30%, rgba(37, 244, 238, 0.06), transparent 60%);
      background-attachment: fixed;
      color: var(--text);
      line-height: 1.65;
      padding: 32px 24px 80px;
      letter-spacing: -0.005em;
      -webkit-font-smoothing: antialiased;
    }
    .container { max-width: 1180px; margin: 0 auto; }

    /* ====================================================
       1. Hero 头部 — 抖音红青渐变
    ==================================================== */
    .hero {
      position: relative;
      background: linear-gradient(135deg, #FE2C55 0%, #C026D3 50%, #25F4EE 100%);
      border-radius: 28px;
      padding: 40px 44px;
      margin-bottom: 24px;
      overflow: hidden;
      box-shadow: var(--shadow-lg);
      color: #fff;
    }
    .hero::before {
      content: '';
      position: absolute;
      top: -120px; right: -100px;
      width: 400px; height: 400px;
      background: radial-gradient(circle, rgba(255,255,255,0.3), transparent 70%);
      border-radius: 50%;
      filter: blur(40px);
    }
    .hero::after {
      content: '抖音';
      position: absolute;
      bottom: -60px; right: -10px;
      font-size: 220px; font-weight: 900;
      color: rgba(255,255,255,0.08);
      letter-spacing: -12px;
      line-height: 1;
      font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
    }
    .hero-content { position: relative; z-index: 2; }
    .hero-eyebrow {
      display: inline-flex; align-items: center; gap: 6px;
      padding: 5px 12px;
      background: rgba(255,255,255,0.2);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border: 1px solid rgba(255,255,255,0.3);
      border-radius: 100px;
      font-size: 12px; font-weight: 600;
      margin-bottom: 14px;
    }
    .hero h1 { font-size: 34px; font-weight: 800; letter-spacing: -0.02em; margin-bottom: 12px; line-height: 1.15; }
    .hero-meta { display: flex; gap: 18px; flex-wrap: wrap; font-size: 13px; opacity: 0.92; margin-bottom: 22px; }
    .hero-meta span { display: inline-flex; align-items: center; gap: 6px; }
    .hero-meta span::before { content: '·'; opacity: 0.4; }
    .hero-meta span:first-child::before { display: none; }

    /* Hero 中的核心结论 */
    .hero-conclusion {
      background: rgba(255,255,255,0.18);
      backdrop-filter: blur(20px);
      -webkit-backdrop-filter: blur(20px);
      border: 1px solid rgba(255,255,255,0.3);
      border-radius: 16px;
      padding: 18px 22px;
      box-shadow: 0 8px 30px rgba(0,0,0,0.1), inset 0 1px 0 rgba(255,255,255,0.4);
      font-size: 15px;
      line-height: 1.7;
    }
    .hero-conclusion strong { font-weight: 700; }
    .hero-conclusion .icon {
      display: inline-flex;
      width: 28px; height: 28px;
      background: #fff; color: var(--dy-red);
      border-radius: 50%; align-items: center; justify-content: center;
      font-size: 16px; font-weight: 700;
      margin-right: 8px; vertical-align: middle;
    }

    /* ====================================================
       2. Bento Grid 核心数据
    ==================================================== */
    .bento {
      display: grid;
      grid-template-columns: repeat(12, 1fr);
      gap: 16px;
      margin-bottom: 24px;
    }
    .b-card {
      background: var(--surface);
      border: 1px solid var(--border-soft);
      border-radius: 20px;
      padding: 24px;
      box-shadow: var(--shadow-sm);
      transition: 220ms cubic-bezier(0.4, 0, 0.2, 1);
      position: relative;
      overflow: hidden;
    }
    .b-card:hover {
      transform: translateY(-2px);
      box-shadow: var(--shadow-md);
    }
    .b-card.span-3 { grid-column: span 3; }
    .b-card.span-4 { grid-column: span 4; }
    .b-card.span-6 { grid-column: span 6; }
    .b-card.span-8 { grid-column: span 8; }

    /* 顶部渐变线 */
    .b-card.gradient::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--dy-red), var(--dy-cyan));
    }

    .b-label {
      font-size: 12px; font-weight: 500;
      color: var(--text-3); text-transform: uppercase;
      letter-spacing: 0.06em; margin-bottom: 10px;
      display: flex; align-items: center; gap: 6px;
    }
    .b-value {
      font-family: 'JetBrains Mono', monospace;
      font-size: 36px; font-weight: 800;
      letter-spacing: -0.02em;
      line-height: 1.1;
      background: linear-gradient(135deg, var(--dy-red), #C026D3);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
    }
    .b-value.success { background: linear-gradient(135deg, #10B981, #059669); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
    .b-value.warning { background: linear-gradient(135deg, #F59E0B, #D97706); -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text; }
    .b-delta {
      display: inline-flex; align-items: center; gap: 4px;
      padding: 3px 8px; margin-top: 10px;
      border-radius: 100px;
      font-size: 12px; font-weight: 600;
    }
    .b-delta.up { background: var(--success-soft); color: var(--success); }
    .b-delta.down { background: var(--danger-soft); color: var(--danger); }
    .b-delta.flat { background: var(--bg-soft); color: var(--text-2); }

    /* ====================================================
       3. Section 通用样式
    ==================================================== */
    section {
      background: var(--surface);
      border: 1px solid var(--border-soft);
      border-radius: 24px;
      padding: 32px;
      margin-bottom: 20px;
      box-shadow: var(--shadow-sm);
    }
    .sec-head {
      display: flex; align-items: center; gap: 14px;
      margin-bottom: 24px;
    }
    .sec-icon {
      width: 40px; height: 40px;
      background: linear-gradient(135deg, var(--dy-red-soft), var(--dy-cyan-soft));
      border-radius: 12px;
      display: flex; align-items: center; justify-content: center;
      font-size: 20px;
    }
    .sec-head h2 {
      font-size: 20px; font-weight: 700;
      letter-spacing: -0.01em;
    }
    .sec-head .sub {
      color: var(--text-3); font-size: 13px;
      margin-top: 2px; font-weight: 400;
    }
    h3 {
      font-size: 14px; font-weight: 600;
      color: var(--text-2); margin: 20px 0 12px;
      text-transform: uppercase; letter-spacing: 0.06em;
    }

    /* ====================================================
       4. 流量层级阶梯（明亮高级版）
    ==================================================== */
    .ladder {
      display: flex; flex-direction: column-reverse;
      gap: 10px;
    }
    .ladder-step {
      display: flex; justify-content: space-between; align-items: center;
      padding: 16px 22px;
      background: var(--bg-soft);
      border-radius: 14px;
      border-left: 4px solid var(--border);
      transition: 200ms;
    }
    .ladder-step.passed {
      background: linear-gradient(to right, var(--success-soft), transparent);
      border-left-color: var(--success);
      opacity: 0.7;
    }
    .ladder-step.current {
      background: linear-gradient(to right, var(--dy-red-soft), var(--dy-cyan-soft));
      border-left-color: var(--dy-red);
      box-shadow: var(--shadow-md), var(--shadow-glow-red);
      transform: scale(1.02);
    }
    .ladder-step .info { display: flex; flex-direction: column; }
    .ladder-step .name { font-weight: 700; font-size: 15px; }
    .ladder-step .range {
      color: var(--text-3); font-size: 13px;
      font-family: 'JetBrains Mono', monospace;
      margin-top: 2px;
    }
    .ladder-step .badge {
      padding: 6px 14px; border-radius: 100px;
      font-size: 12px; font-weight: 700;
      background: var(--border);
      color: var(--text-2);
    }
    .ladder-step.passed .badge { background: var(--success); color: #fff; }
    .ladder-step.current .badge {
      background: linear-gradient(135deg, var(--dy-red), #C026D3);
      color: #fff;
      box-shadow: 0 4px 12px rgba(254, 44, 85, 0.3);
    }

    /* ====================================================
       5. 5 维度评分（玻璃质感）
    ==================================================== */
    .dim {
      background: linear-gradient(135deg, #fff, var(--bg-soft));
      border: 1px solid var(--border-soft);
      border-radius: 16px;
      padding: 20px 22px;
      margin-bottom: 12px;
      transition: 200ms;
    }
    .dim:hover { border-color: var(--dy-red-200); box-shadow: var(--shadow-sm); }
    .dim-head {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 10px;
    }
    .dim-title {
      font-size: 15px; font-weight: 600;
      display: flex; align-items: center; gap: 8px;
    }
    .dim-weight {
      font-size: 11px; color: var(--text-3);
      background: var(--bg-soft);
      padding: 2px 8px; border-radius: 100px;
      margin-left: 8px;
    }
    .dim-score {
      font-family: 'JetBrains Mono', monospace;
      font-size: 22px; font-weight: 700;
      background: linear-gradient(135deg, var(--dy-red), #C026D3);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      letter-spacing: -0.02em;
    }
    .dim-bar {
      height: 8px; background: var(--bg-soft);
      border-radius: 100px; overflow: hidden;
      margin: 8px 0 10px;
    }
    .dim-bar-fill {
      height: 100%; border-radius: 100px;
      background: linear-gradient(90deg, var(--dy-red), var(--dy-cyan));
      transition: width 800ms cubic-bezier(0.34, 1.56, 0.64, 1);
      box-shadow: 0 0 10px rgba(254, 44, 85, 0.3);
    }
    .dim-bar-fill.success { background: linear-gradient(90deg, #34D399, #10B981); box-shadow: 0 0 10px rgba(16, 185, 129, 0.3); }
    .dim-bar-fill.warning { background: linear-gradient(90deg, #FBBF24, #F59E0B); box-shadow: 0 0 10px rgba(245, 158, 11, 0.3); }
    .dim-note { font-size: 13px; color: var(--text-2); line-height: 1.6; }

    /* 综合评分卡 */
    .total-score {
      margin-top: 20px; padding: 24px;
      background: linear-gradient(135deg, var(--dy-red-soft), var(--dy-cyan-soft));
      border-radius: 18px;
      text-align: center;
      border: 1px solid var(--dy-red-200);
    }
    .total-score .label { font-size: 13px; color: var(--text-2); letter-spacing: 0.05em; text-transform: uppercase; margin-bottom: 6px; }
    .total-score .score {
      font-family: 'JetBrains Mono', monospace;
      font-size: 52px; font-weight: 800;
      letter-spacing: -0.03em;
      background: linear-gradient(135deg, var(--dy-red), #C026D3);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      line-height: 1;
      margin-bottom: 6px;
    }
    .total-score .desc { font-size: 13px; color: var(--text-2); }

    /* ====================================================
       6. 钩子方案（Tier 分级）
    ==================================================== */
    .hook {
      padding: 22px;
      margin-bottom: 14px;
      background: var(--surface);
      border: 1.5px solid var(--border-soft);
      border-radius: 18px;
      transition: 200ms;
      position: relative;
      overflow: hidden;
    }
    .hook:hover { transform: translateY(-2px); box-shadow: var(--shadow-md); }
    .hook.tier-1 { border-color: var(--gold); }
    .hook.tier-1::before {
      content: ''; position: absolute;
      top: 0; left: 0; bottom: 0; width: 4px;
      background: linear-gradient(180deg, #FFD700, #FFA500);
    }
    .hook.tier-2::before {
      content: ''; position: absolute;
      top: 0; left: 0; bottom: 0; width: 4px;
      background: linear-gradient(180deg, #C0C0C0, #909090);
    }
    .hook-head {
      display: flex; justify-content: space-between; align-items: center;
      margin-bottom: 14px;
    }
    .hook-title { font-size: 15px; font-weight: 700; }
    .tier-badge {
      padding: 5px 14px; border-radius: 100px;
      font-size: 11px; font-weight: 800;
      letter-spacing: 0.05em;
      box-shadow: var(--shadow-sm);
    }
    .tier-badge.gold { background: linear-gradient(135deg, #FFD700, #FFA500); color: #fff; }
    .tier-badge.silver { background: linear-gradient(135deg, #E5E7EB, #9CA3AF); color: #fff; }
    .tier-badge.bronze { background: linear-gradient(135deg, #D97706, #92400E); color: #fff; }
    .hook-text {
      font-size: 17px; font-weight: 600;
      padding: 16px 20px;
      background: linear-gradient(135deg, var(--bg-soft), var(--surface));
      border-radius: 12px;
      margin: 10px 0 14px;
      border-left: 3px solid var(--dy-cyan);
      line-height: 1.5;
      color: var(--text);
    }
    .hook-meta {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 8px 24px;
      font-size: 13px;
    }
    .hook-meta-item {
      display: flex; justify-content: space-between;
      padding: 6px 0;
      border-bottom: 1px dashed var(--border-soft);
    }
    .hook-meta-item .key { color: var(--text-3); }
    .hook-meta-item .val { font-weight: 600; font-family: 'JetBrains Mono', monospace; }

    /* ====================================================
       7. 脚本分镜表
    ==================================================== */
    .table-wrap {
      border: 1px solid var(--border-soft);
      border-radius: 14px;
      overflow: hidden;
    }
    table {
      width: 100%; border-collapse: collapse;
      font-size: 13px;
    }
    th {
      background: linear-gradient(90deg, var(--dy-red-soft), var(--dy-cyan-soft));
      color: var(--text);
      font-weight: 700;
      letter-spacing: 0.03em;
      font-size: 12px;
      text-align: left;
      padding: 12px 14px;
      border-bottom: 1px solid var(--border);
    }
    td {
      padding: 14px;
      border-bottom: 1px solid var(--border-soft);
      vertical-align: top;
      color: var(--text);
      line-height: 1.6;
    }
    tr:last-child td { border-bottom: none; }
    tr:hover td { background: var(--bg-soft); }
    td.time {
      font-family: 'JetBrains Mono', monospace;
      font-weight: 700; color: var(--dy-red);
      white-space: nowrap;
    }
    td.num { font-family: 'JetBrains Mono', monospace; font-weight: 600; }

    /* ====================================================
       8. 行动清单
    ==================================================== */
    .action {
      display: flex; gap: 16px;
      padding: 18px 20px;
      margin-bottom: 12px;
      border-radius: 16px;
      background: var(--surface);
      border: 1px solid var(--border-soft);
      transition: 200ms;
    }
    .action:hover { transform: translateX(4px); }
    .action.p0 { border-left: 4px solid var(--dy-red); background: linear-gradient(to right, var(--dy-red-soft), transparent 40%); }
    .action.p1 { border-left: 4px solid var(--warning); background: linear-gradient(to right, var(--warning-soft), transparent 40%); }
    .action.p2 { border-left: 4px solid var(--dy-cyan); background: linear-gradient(to right, var(--dy-cyan-soft), transparent 40%); }
    .action-icon {
      flex-shrink: 0; width: 36px; height: 36px;
      border-radius: 10px;
      display: flex; align-items: center; justify-content: center;
      font-size: 16px; font-weight: 700;
    }
    .p0 .action-icon { background: var(--dy-red); color: #fff; }
    .p1 .action-icon { background: var(--warning); color: #fff; }
    .p2 .action-icon { background: var(--dy-cyan); color: #fff; }
    .action-body { flex: 1; }
    .action-title {
      font-size: 15px; font-weight: 700;
      margin-bottom: 4px;
      display: flex; align-items: center; gap: 8px;
    }
    .action-badge {
      padding: 2px 8px; border-radius: 6px;
      font-size: 11px; font-weight: 700;
      letter-spacing: 0.05em;
    }
    .p0 .action-badge { background: var(--dy-red); color: #fff; }
    .p1 .action-badge { background: var(--warning); color: #fff; }
    .p2 .action-badge { background: var(--dy-cyan); color: #fff; }
    .action-detail {
      font-size: 13px; color: var(--text-2);
      margin-top: 6px; line-height: 1.7;
    }

    /* ====================================================
       9. 投放决策漏斗
    ==================================================== */
    .funnel {
      display: flex; flex-direction: column; gap: 12px;
      margin: 20px 0;
    }
    .funnel-step {
      padding: 20px 24px;
      background: linear-gradient(to right, var(--dy-red-soft), var(--bg-soft));
      border-radius: 16px;
      border-left: 4px solid var(--dy-red);
      position: relative;
      transition: 200ms;
    }
    .funnel-step:hover { transform: translateX(4px); box-shadow: var(--shadow-sm); }
    .funnel-step + .funnel-step::before {
      content: '↓'; position: absolute;
      top: -22px; left: 28px;
      width: 28px; height: 22px;
      color: var(--dy-cyan);
      font-size: 22px; font-weight: 700;
      display: flex; align-items: center; justify-content: center;
    }
    .funnel-step .head {
      font-weight: 700; margin-bottom: 8px;
      color: var(--text);
      font-size: 15px;
    }
    .funnel-step .body { font-size: 14px; color: var(--text-2); margin-bottom: 8px; }
    .funnel-step .gate {
      margin-top: 10px; padding: 10px 14px;
      background: rgba(245, 158, 11, 0.12);
      border-left: 3px solid var(--warning);
      border-radius: 8px;
      font-size: 13px;
      color: var(--text);
    }
    .funnel-step .gate strong { color: var(--warning); }

    /* ====================================================
       10. 红线警告
    ==================================================== */
    .redline {
      background: linear-gradient(135deg, var(--dy-red-soft), #FFF5F7);
      border: 1px solid var(--dy-red-200);
      border-radius: 16px;
      padding: 22px 24px;
      box-shadow: 0 8px 24px rgba(254, 44, 85, 0.08);
    }
    .redline-head {
      color: var(--dy-red); font-weight: 800;
      margin-bottom: 14px;
      font-size: 15px;
      display: flex; align-items: center; gap: 8px;
    }
    .redline ul { list-style: none; }
    .redline li {
      padding: 8px 0;
      padding-left: 28px;
      position: relative;
      font-size: 14px;
      color: var(--text);
      border-bottom: 1px dashed rgba(254, 44, 85, 0.15);
    }
    .redline li:last-child { border-bottom: none; }
    .redline li::before {
      content: '⚠';
      position: absolute; left: 0; top: 8px;
      width: 20px; height: 20px;
      background: var(--dy-red); color: #fff;
      border-radius: 50%;
      display: flex; align-items: center; justify-content: center;
      font-size: 11px;
    }

    /* ====================================================
       11. 30 天计划 Bento
    ==================================================== */
    .plan-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 14px;
    }
    .plan-card {
      padding: 22px 20px;
      background: linear-gradient(135deg, #fff, var(--bg-soft));
      border: 1px solid var(--border-soft);
      border-radius: 18px;
      transition: 200ms;
      position: relative;
      overflow: hidden;
    }
    .plan-card:hover { transform: translateY(-3px); box-shadow: var(--shadow-md); }
    .plan-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: linear-gradient(90deg, var(--dy-red), var(--dy-cyan));
    }
    .plan-phase {
      display: inline-block;
      padding: 4px 10px;
      background: linear-gradient(135deg, var(--dy-red), #C026D3);
      color: #fff;
      border-radius: 100px;
      font-size: 11px; font-weight: 700;
      letter-spacing: 0.05em;
      margin-bottom: 12px;
    }
    .plan-target {
      font-weight: 700; font-size: 16px;
      margin-bottom: 12px;
      display: flex; align-items: center; gap: 6px;
    }
    .plan-card ul { list-style: none; font-size: 13px; line-height: 1.8; }
    .plan-card li {
      padding-left: 16px; position: relative;
      color: var(--text-2);
    }
    .plan-card li::before {
      content: '●'; position: absolute; left: 0;
      color: var(--dy-cyan);
      font-size: 10px; top: 6px;
    }

    /* ====================================================
       12. 标签 / 徽章
    ==================================================== */
    .tag {
      display: inline-flex; align-items: center;
      padding: 4px 10px;
      background: var(--dy-red-soft);
      color: var(--dy-red);
      border-radius: 100px;
      font-size: 12px; font-weight: 600;
      margin: 2px;
    }
    .tag.success { background: var(--success-soft); color: var(--success); }
    .tag.warning { background: var(--warning-soft); color: var(--warning); }
    .tag.cyan { background: var(--dy-cyan-soft); color: #0891B2; }

    /* ====================================================
       13. 页脚
    ==================================================== */
    footer {
      text-align: center;
      margin-top: 32px;
      padding: 24px;
      color: var(--text-3);
      font-size: 13px;
      line-height: 2;
    }
    footer strong {
      background: linear-gradient(135deg, var(--dy-red), var(--dy-cyan));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-clip: text;
      font-weight: 700;
    }

    /* ====================================================
       14. 响应式
    ==================================================== */
    @media (max-width: 900px) {
      .b-card.span-3, .b-card.span-4 { grid-column: span 6; }
      .b-card.span-6, .b-card.span-8 { grid-column: span 12; }
      .plan-grid { grid-template-columns: repeat(2, 1fr); }
      .hero h1 { font-size: 26px; }
      .hook-meta { grid-template-columns: 1fr; }
    }
    @media (max-width: 600px) {
      body { padding: 16px 12px 60px; }
      .hero { padding: 28px 24px; }
      section { padding: 24px 20px; }
      .b-card.span-3 { grid-column: span 12; }
      .plan-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
<div class="container">

  <!-- ===== 1. Hero 头部 ===== -->
  <header class="hero">
    <div class="hero-content">
      <span class="hero-eyebrow">📊 抖音账号深度诊断</span>
      <h1>@账号名 · 完整诊断与 30 天起号方案</h1>
      <div class="hero-meta">
        <span>赛道 美妆测评</span>
        <span>当前粉丝 1.2万</span>
        <span>📅 2026-06-04 15:25</span>
      </div>
      <div class="hero-conclusion">
        <span class="icon">💡</span><strong>核心结论</strong>：你当前卡在【流量层级 Phase 2（500-5000 推流池）】，瓶颈是<strong>完播率仅 28%</strong>，必须立即优化前 3 秒钩子，否则继续烧 DOU+ 都是浪费。
      </div>
    </div>
  </header>

  <!-- ===== 2. Bento Grid 核心数据 ===== -->
  <div class="bento">
    <div class="b-card span-3 gradient">
      <div class="b-label">📺 平均完播率</div>
      <div class="b-value warning">28%</div>
      <span class="b-delta down">↓ 低于赛道均值 12%</span>
    </div>
    <div class="b-card span-3 gradient">
      <div class="b-label">💬 平均互动率</div>
      <div class="b-value success">4.2%</div>
      <span class="b-delta up">↑ 持平赛道均值</span>
    </div>
    <div class="b-card span-3 gradient">
      <div class="b-label">👥 月涨粉率</div>
      <div class="b-value warning">2.1%</div>
      <span class="b-delta down">↓ 低于良好线 13%</span>
    </div>
    <div class="b-card span-3 gradient">
      <div class="b-label">⏱ 3 秒留存</div>
      <div class="b-value">52%</div>
      <span class="b-delta down">↓ 警戒线 70%</span>
    </div>
  </div>

  <!-- ===== 3. 流量层级阶梯 ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">🚦</div>
      <div>
        <h2>你当前所在的流量层级</h2>
        <div class="sub">基于近 10 条视频的曝光数据测算</div>
      </div>
    </div>
    <div class="ladder">
      <div class="ladder-step">
        <div class="info"><div class="name">Phase 5 · 推荐流量池</div><div class="range">100,000+ 曝光</div></div>
        <span class="badge">未达</span>
      </div>
      <div class="ladder-step">
        <div class="info"><div class="name">Phase 4 · 大流量池</div><div class="range">10,000 - 100,000 曝光</div></div>
        <span class="badge">未达</span>
      </div>
      <div class="ladder-step">
        <div class="info"><div class="name">Phase 3 · 中流量池</div><div class="range">5,000 - 10,000 曝光</div></div>
        <span class="badge">未达</span>
      </div>
      <div class="ladder-step current">
        <div class="info"><div class="name">Phase 2 · 测试池</div><div class="range">500 - 5,000 曝光</div></div>
        <span class="badge">★ 当前</span>
      </div>
      <div class="ladder-step passed">
        <div class="info"><div class="name">Phase 1 · 冷启动池</div><div class="range">100 - 500 曝光</div></div>
        <span class="badge">✓ 已通过</span>
      </div>
    </div>
    <p style="margin-top:18px;color:var(--text-2);font-size:14px;padding:14px 18px;background:var(--bg-soft);border-radius:12px">
      💡 <strong>突破 Phase 2 的关键</strong>：完播率必须从 28% 提到 40%+，且互动率保持 5% 以上。算法会在 2 小时窗口内判定是否给到更大流量池。
    </p>
  </section>

  <!-- ===== 4. 5 维度脚本评分 ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">📝</div>
      <div>
        <h2>当前脚本 5 维评分</h2>
        <div class="sub">基于近 5 条视频的脚本分析</div>
      </div>
    </div>

    <div class="dim">
      <div class="dim-head">
        <div class="dim-title">🎣 钩子质量<span class="dim-weight">权重 30%</span></div>
        <div class="dim-score">5.5</div>
      </div>
      <div class="dim-bar"><div class="dim-bar-fill warning" style="width:55%"></div></div>
      <div class="dim-note">前 3 秒"今天给大家分享..."是死亡气味，必换。</div>
    </div>

    <div class="dim">
      <div class="dim-head">
        <div class="dim-title">📌 留存结构<span class="dim-weight">权重 25%</span></div>
        <div class="dim-score">6.0</div>
      </div>
      <div class="dim-bar"><div class="dim-bar-fill warning" style="width:60%"></div></div>
      <div class="dim-note">中段 15-30 秒信息密度低，缺少留存压力点。</div>
    </div>

    <div class="dim">
      <div class="dim-head">
        <div class="dim-title">🎁 回报/结尾<span class="dim-weight">权重 20%</span></div>
        <div class="dim-score">7.5</div>
      </div>
      <div class="dim-bar"><div class="dim-bar-fill" style="width:75%"></div></div>
      <div class="dim-note">结尾有钩子但缺 Loop 设计。</div>
    </div>

    <div class="dim">
      <div class="dim-head">
        <div class="dim-title">💡 信息密度<span class="dim-weight">权重 15%</span></div>
        <div class="dim-score">8.0</div>
      </div>
      <div class="dim-bar"><div class="dim-bar-fill success" style="width:80%"></div></div>
    </div>

    <div class="dim">
      <div class="dim-head">
        <div class="dim-title">⚖️ 合规性<span class="dim-weight">权重 10%</span></div>
        <div class="dim-score">9.5</div>
      </div>
      <div class="dim-bar"><div class="dim-bar-fill success" style="width:95%"></div></div>
    </div>

    <div class="total-score">
      <div class="label">综合评分</div>
      <div class="score">6.7</div>
      <div class="desc">仅能上 Phase 2，无法突破到 Phase 3</div>
    </div>
  </section>

  <!-- ===== 5. 钩子方案（Tier 分级） ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">🎣</div>
      <div>
        <h2>推荐的 3 个钩子方案</h2>
        <div class="sub">按 Tier 分级排序，A > B > C</div>
      </div>
    </div>

    <div class="hook tier-1">
      <div class="hook-head">
        <div class="hook-title">方案 A · 反预期型</div>
        <span class="tier-badge gold">⭐ Tier 1 · 顶级</span>
      </div>
      <div class="hook-text">"花了 3000 块才发现，最贵的眼霜其实是智商税。"</div>
      <div class="hook-meta">
        <div class="hook-meta-item"><span class="key">预期完播率</span><span class="val" style="color:var(--success)">78%+</span></div>
        <div class="hook-meta-item"><span class="key">3 秒留存</span><span class="val" style="color:var(--success)">88%+</span></div>
        <div class="hook-meta-item"><span class="key">钩子类型</span><span class="val">Pattern Interrupt</span></div>
        <div class="hook-meta-item"><span class="key">3 秒静音测试</span><span class="val" style="color:var(--success)">✓ 通过</span></div>
      </div>
    </div>

    <div class="hook tier-1">
      <div class="hook-head">
        <div class="hook-title">方案 B · 数据冲击型</div>
        <span class="tier-badge gold">⭐ Tier 1 · 顶级</span>
      </div>
      <div class="hook-text">"用过 47 款眼霜后，我只留下了这 3 款。"</div>
    </div>

    <div class="hook tier-2">
      <div class="hook-head">
        <div class="hook-title">方案 C · 共情型</div>
        <span class="tier-badge silver">🥈 Tier 2 · 中级</span>
      </div>
      <div class="hook-text">"30 岁后的女生，是不是都开始焦虑眼周细纹？"</div>
    </div>
  </section>

  <!-- ===== 6. 完整脚本分镜表 ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">🎬</div>
      <div>
        <h2>重建后完整脚本</h2>
        <div class="sub">基于方案 A 钩子的完整分镜</div>
      </div>
    </div>
    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th style="width:70px">时间</th>
            <th>画面</th>
            <th>口播</th>
            <th>字幕</th>
            <th>BGM/音效</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td class="time">0-3s</td>
            <td>特写：手拿高价眼霜 → 镜头快速拉远 → 桌上摆满 10+ 空瓶</td>
            <td>"花了 3000 块才发现，最贵的眼霜其实是智商税。"</td>
            <td><strong style="color:var(--dy-red)">花了 3000 块<br>才发现是智商税</strong></td>
            <td>BGM in + "duang"</td>
          </tr>
          <tr>
            <td class="time">3-8s</td>
            <td>对比：高价 vs 平价（侧脸特写）</td>
            <td>"对比测试 7 天后，结果颠覆我认知"</td>
            <td>对比测试 7 天</td>
            <td>BGM 弱化</td>
          </tr>
          <tr>
            <td class="time">8-25s</td>
            <td>分屏展示 3 款产品 + 价格牌</td>
            <td>"3 款替代品，最便宜只要 39 块..."</td>
            <td>每款产品名称+价格</td>
            <td>切换音效</td>
          </tr>
          <tr>
            <td class="time">25-35s</td>
            <td>真人讲解使用方法</td>
            <td>"用法很重要，记住这 3 步..."</td>
            <td>3 步标号</td>
            <td>BGM 增强</td>
          </tr>
          <tr>
            <td class="time">35-40s</td>
            <td>结尾与开头呼应（手拿高价眼霜）</td>
            <td>"现在你还觉得贵的就是好的吗？评论区告诉我"</td>
            <td><strong>评论区留言</strong></td>
            <td>BGM 收尾</td>
          </tr>
        </tbody>
      </table>
    </div>
  </section>

  <!-- ===== 7. 行动清单 ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">✅</div>
      <div>
        <h2>立即行动清单</h2>
        <div class="sub">按优先级排序，P0 必做</div>
      </div>
    </div>

    <div class="action p0">
      <div class="action-icon">!</div>
      <div class="action-body">
        <div class="action-title">立即停止 DOU+ 投放 <span class="action-badge">P0</span></div>
        <div class="action-detail">
          当前完播率 28% 远低于 DOU+ 投放门槛（&gt; 25% 是底线，&lt; 40% 不建议投）。继续投只会烧钱不出效果。<br>
          <strong>止损动作</strong>：暂停今天和接下来 3 天的 DOU+ 预算，全力优化内容。
        </div>
      </div>
    </div>

    <div class="action p0">
      <div class="action-icon">!</div>
      <div class="action-body">
        <div class="action-title">下一条视频必用 Tier 1 钩子 <span class="action-badge">P0</span></div>
        <div class="action-detail">
          采用方案 A 或 B，把"今天给大家分享..."这种死亡气味开场彻底删除。3 秒静音测试必过。
        </div>
      </div>
    </div>

    <div class="action p1">
      <div class="action-icon">⚠</div>
      <div class="action-body">
        <div class="action-title">内容矩阵调整为 40/30/20/10 <span class="action-badge">P1</span></div>
        <div class="action-detail">
          40% 测评对比（你最强势）+ 30% 平价替代 + 20% 知识科普 + 10% 互动话题。
        </div>
      </div>
    </div>

    <div class="action p2">
      <div class="action-icon">★</div>
      <div class="action-body">
        <div class="action-title">优化主页人设 <span class="action-badge">P2</span></div>
        <div class="action-detail">
          头像、简介、置顶视频统一"理性美妆测评师"人设。
        </div>
      </div>
    </div>
  </section>

  <!-- ===== 8. 投放决策漏斗 ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">💰</div>
      <div>
        <h2>投放决策（达标后再启动）</h2>
        <div class="sub">阶梯投放法 · 严格止损</div>
      </div>
    </div>
    <div class="funnel">
      <div class="funnel-step">
        <div class="head">Step 1 · 测试期</div>
        <div class="body">100 元 / 24 小时 · 智能推荐</div>
        <div class="gate">📊 <strong>通过门槛</strong>：4 小时 CTR &gt; 3% + 互动率 &gt; 5%</div>
      </div>
      <div class="funnel-step">
        <div class="head">Step 2 · 放量期</div>
        <div class="body">300 元 / 24 小时 · 自定义人群（女性 25-35 / 美妆兴趣）</div>
        <div class="gate">📊 <strong>通过门槛</strong>：8 小时 ROI &gt; 1.5</div>
      </div>
      <div class="funnel-step">
        <div class="head">Step 3 · 冲量期</div>
        <div class="body">1000 元+ · 达人相似粉丝 · 放量模式</div>
        <div class="gate">📊 <strong>止损线</strong>：ROI &lt; 1.2 立即停</div>
      </div>
    </div>
  </section>

  <!-- ===== 9. 红线警告 ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">⚠️</div>
      <div>
        <h2>必须避免的红线</h2>
        <div class="sub">触犯任一条都可能被限流甚至封号</div>
      </div>
    </div>
    <div class="redline">
      <div class="redline-head">⚠️ 强制规避（合规 + 算法）</div>
      <ul>
        <li>使用"最""第一""100%"等绝对化用语 → 触犯广告法</li>
        <li>承诺"7 天见效""根治"等夸大效果 → 化妆品广告违规</li>
        <li>视频中提到"加微信/QQ" → 立即限流</li>
        <li>使用 #fyp #foryou 等死 Hashtag → 算法不识别</li>
        <li>单日发 &gt; 3 条 → 自我蚕食流量</li>
        <li>跨平台搬运带其他平台水印 → 限流</li>
      </ul>
    </div>
  </section>

  <!-- ===== 10. 30 天行动计划 ===== -->
  <section>
    <div class="sec-head">
      <div class="sec-icon">📅</div>
      <div>
        <h2>接下来 30 天行动计划</h2>
        <div class="sub">按周拆解，每阶段有明确目标</div>
      </div>
    </div>
    <div class="plan-grid">
      <div class="plan-card">
        <span class="plan-phase">Day 1-7</span>
        <div class="plan-target">🎯 钩子改造</div>
        <ul>
          <li>每天 1 条，钩子用 Tier 1</li>
          <li>3 秒留存 &gt; 80%</li>
          <li>完播率从 28% → 45%</li>
          <li>不投 DOU+</li>
        </ul>
      </div>
      <div class="plan-card">
        <span class="plan-phase">Day 8-15</span>
        <div class="plan-target">🎯 内容矩阵</div>
        <ul>
          <li>按 40/30/20/10 出片</li>
          <li>测出 1-2 个爆款公式</li>
          <li>互动率提到 6%+</li>
          <li>开始 100 元小测投</li>
        </ul>
      </div>
      <div class="plan-card">
        <span class="plan-phase">Day 16-22</span>
        <div class="plan-target">🎯 放量</div>
        <ul>
          <li>爆款公式批量复刻</li>
          <li>DOU+ 进入 Step 2</li>
          <li>突破 Phase 3 流量池</li>
          <li>开始接广告询盘</li>
        </ul>
      </div>
      <div class="plan-card">
        <span class="plan-phase">Day 23-30</span>
        <div class="plan-target">🎯 沉淀</div>
        <ul>
          <li>1-2 个系列 IP 固化</li>
          <li>开 1-2 场直播测试</li>
          <li>粉丝突破目标数</li>
          <li>千川初投评估</li>
        </ul>
      </div>
    </div>
  </section>

  <footer>
    📅 报告生成：2026-06-04 15:25 · <strong>🔥 抖音算法操盘手 v1.0</strong><br>
    💡 7 天后请把数据发我做二次复盘
  </footer>

</div>
</body>
</html>
```

---

## 五、不同报告类型的差异

### 1. 账号诊断报告
- Hero 头部：核心结论一句话（卡在哪个 Phase + 瓶颈）
- 必含：4 数据卡 + 流量层级阶梯 + 5 维评分 + 行动清单 + 30 天计划

### 2. 脚本重建方案
- Hero 头部：原脚本评分 + 重建后预期评分
- 必含：3 个钩子方案（Tier 分级）+ 完整分镜表 + 3 秒静音测试结果

### 3. 投放决策书
- Hero 头部：决策（投/不投/暂缓）+ 一句话理由
- 必含：前置数据 + 阶梯投放漏斗 + 止损红线 + 检查节点

### 4. 直播策划案
- Hero 头部：场次目标（GMV / 在线 / 涨粉）
- 必含：选品排品表 + 时间轴节奏 + 4 段话术 + 数据看板

### 5. 内容矩阵规划
- Hero 头部：账号定位 + 核心 IP
- 必含：40/30/20/10 矩阵 + 系列 IP 卡 + 周更日历 + 每条骨架

### 6. 起号 Playbook
- Hero 头部：起号目标（粉丝/曝光/赛道地位）
- 必含：30 天 4 阶段计划 + 每阶段动作清单 + 数据节点 + 关键避坑

### 7. 限流诊断报告
- Hero 头部：限流类型 + 严重程度
- 必含：信号检测 + 原因定位 + 解除步骤 + 修复时间表

---

## 六、文件命名约定

```
默认路径：./抖音策略报告-{YYYY-MM-DD-HHmm}.html
带账号名：./抖音诊断-{账号名}-{YYYY-MM-DD}.html
脚本报告：./脚本重建-{主题}-{YYYY-MM-DD}.html
```

**保存后**：
1. 在对话中给出 HTML 文件路径
2. 使用 宿主 AI 工具的文件预览功能 让用户立即查看
3. 文字版结论保持简洁，详细策略指向 HTML

---

## 七、生成 HTML 时的红线

- ❌ 不允许把整段策略 markdown 直接转 HTML
- ❌ 不允许使用纯黑或大面积深色（必须明亮活力感）
- ❌ 不允许钩子方案不标 Tier 分级
- ❌ 不允许投放方案不标止损红线
- ❌ 不允许数据没有同环比对照
- ❌ 不允许 30 天计划没有具体行动清单
- ❌ 不允许英文术语不加中文解释（如 GMV → "成交额"）
- ✅ 必须移动端可读（响应式）
- ✅ 必须保存到桌面并提示用户路径
- ✅ 必须用抖音红 #FE2C55 + 抖音青 #25F4EE 作为主渐变（Hero 头部）

---

## 八、设计风格的取舍说明

**为什么选明亮模式而非深色**：
- 2026 行业顶级 Dashboard（Stripe / Linear / Notion / Vercel）均以浅色为主
- 浅色 + 渐变 + 玻璃质感更显**高级专业**
- 深色容易显得"工程师风"，而抖音运营领域需要灵气、活力、品牌感
- 数据驱动场景需要长时间阅读，浅色对眼睛更友好

**为什么保留抖音红 + 青作为强调色**：
- 强品牌识别度（用户一眼看出这是"抖音"报告）
- Hero 头部用渐变最强烈、视觉冲击最大
- 卡片顶部用 3px 渐变线作为辅助识别
- 主体区域采用明亮中性色，避免视觉疲劳

**Bento Grid 的运用**：
- 2026 设计趋势（Apple / Vercel / Linear 都在用）
- 数据密度高的同时保持视觉呼吸感
- 不同尺寸的卡片可以表达"重要性差异"
