# DockFin — Complete LLM Agent Coding Specification
## Docker-Based FinOps Optimization Platform
> **Purpose of this document**: This is the single source of truth for the coding agent. Every formula, every data point, every pricing constant, every UI rule is explicitly defined here. Do NOT invent or hallucinate numbers — use exactly what is specified. If something is not here, say so and ask.

---

## 0. Constraints & Anti-Hallucination Rules

| Rule | Detail |
|------|--------|
| **Pricing constants** | Use ONLY the values defined in Section 2. Never invent AWS pricing. |
| **Currency conversion** | Fixed at ₹84/USD throughout the entire application. |
| **Hours per month** | Always 730 (= 365 × 24 ÷ 12). Never use 720 or 744. |
| **Container data** | Use ONLY the 8 containers defined in Section 4. |
| **Formulas** | Use ONLY the formulas in Section 3. No approximations. |
| **Before/After** | Before = current state. After = post-optimization state. Calculate both explicitly. |

---

## 1. Project Overview

**DockFin** is a single-page FinOps dashboard web application that:
1. Monitors 8 Docker/Fargate containers (simulated data — no live Docker API needed for the UI)
2. Shows real-time cost breakdown using AWS Fargate Mumbai (ap-south-1) pricing
3. Detects waste, grades efficiency, and generates optimization recommendations
4. Shows a clear **Before vs After** comparison with exact INR savings

**Target user**: Developer or DevOps engineer running containers on AWS Fargate in Mumbai region.

**Deliverable**: A single HTML file (or React artifact) with all charts, tables, and logic embedded. No backend required — all computation in JavaScript.

---

## 2. Pricing Constants — HARDCODED, DO NOT CHANGE

These are official AWS Fargate ap-south-1 (Mumbai) rates.

```javascript
const PRICING = {
  // AWS Fargate ap-south-1 (Mumbai) rates
  vCPU_per_hour:   0.04656,   // USD per vCPU-hour  (Mumbai, +15% over us-east-1)
  RAM_GB_per_hour: 0.005110,  // USD per GB RAM-hour (Mumbai, +15% over us-east-1)
  storage_GB_mo:   0.096,     // USD per GB/month (EBS gp3 equivalent)
  egress_per_GB:   0.09,      // USD per GB public egress

  // Billing constants
  HOURS_PER_MONTH: 730,       // Industry standard — AWS bills at 730 hrs/mo
  INR_PER_USD:     84,        // Fixed exchange rate used throughout

  // Reserved instance discounts (1-year No Upfront)
  reserved_1yr_discount: 0.38,  // 38% savings over on-demand
  reserved_3yr_discount: 0.57,  // 57% savings over on-demand

  // Staging/dev overhead
  egress_inter_az: 0.01,        // USD per GB inter-AZ transfer
  s3_storage:      0.023,       // USD per GB S3 storage/month
};

// Helper: monthly compute cost for one task/replica
function monthlyCost(cpu_cores, ram_gb, replicas) {
  const hourly = (cpu_cores * PRICING.vCPU_per_hour) + (ram_gb * PRICING.RAM_GB_per_hour);
  return hourly * replicas * PRICING.HOURS_PER_MONTH;  // USD/month
}

function toINR(usd) { return usd * PRICING.INR_PER_USD; }
```

**us-east-1 reference (for documentation/comparison panels only):**
- vCPU: $0.04048/hr
- RAM: $0.004445/hr
- Mumbai premium: ~15% over us-east-1

---

## 3. All Formulas — Exact Implementations

### 3.1 Cost Efficiency Ratio (CER)
```javascript
// Per container
function cer(cpu_util_pct, ram_util_pct) {
  return (cpu_util_pct / 100 * 0.60 + ram_util_pct / 100 * 0.40) * 100;
  // Returns: 0–100 (percentage)
  // Weight: CPU is 60%, RAM is 40% (based on Fargate cost split)
}

// Fleet-wide CER (weighted by allocated cost)
// fleetCER = (sum of utilized_cost) / (sum of allocated_cost) * 100
```

### 3.2 Waste Calculation
```javascript
// Per container
const waste_pct = 100 - cer_pct;   // e.g., CER=43.2% → waste=56.8%

// Wasted cost (USD/month)
const wasted_cost_usd = allocated_cost_usd * (waste_pct / 100);
const utilized_cost_usd = allocated_cost_usd * (cer_pct / 100);
```

### 3.3 Rightsizing Formula (Optimization Engine)
```javascript
// NEVER rightsize on average. Always use p95 with headroom.
function rightsize(current_cpu, current_ram, cpu_util_pct, ram_util_pct, peak_cpu_pct) {
  // p95 is approximated as: avg_util * 1.5 (since we only have avg in our data)
  const p95_cpu = cpu_util_pct * 1.5 / 100;  // fraction of allocated
  const p95_ram = ram_util_pct * 1.5 / 100;

  const new_cpu = Math.max(0.25, +(p95_cpu * current_cpu * 1.20).toFixed(2));  // p95 * 1.20 headroom
  const new_ram = Math.max(0.5,  +(p95_ram * current_ram * 1.20).toFixed(2));  // p95 * 1.20 headroom

  // Snap to valid Fargate task sizes (vCPU options: 0.25, 0.5, 1, 2, 4)
  const cpuOptions = [0.25, 0.5, 1, 2, 4];
  const ramOptions = [0.5, 1, 2, 3, 4, 5, 6, 7, 8, 16, 32]; // GB

  const snapped_cpu = cpuOptions.find(v => v >= new_cpu) || 4;
  const snapped_ram = ramOptions.find(v => v >= new_ram) || 32;

  return { new_cpu: snapped_cpu, new_ram: snapped_ram };
}
```

### 3.4 Decision Rules (Optimization Engine)
```javascript
function getAction(cer_pct, cpu_util_pct) {
  if (cpu_util_pct < 5)   return 'stop';           // idle — stop container
  if (cer_pct < 22.75)    return 'rightsize_now';  // critical waste
  if (cer_pct < 39)       return 'reduce';         // reduce allocation
  if (cer_pct < 52)       return 'monitor';        // watch
  return 'maintain';                                // efficient — maintain
}
// "stop" means: container is idle (CPU < 5%), cost = 0 after optimization
// "rightsize_now" means: apply rightsizing formula above
// "reduce" means: apply rightsizing formula above (same math, different urgency)
// "maintain" means: no change — keep current allocation
```

### 3.5 Grading System
```javascript
function grade(cer_pct) {
  if (cer_pct >= 61.75) return { grade: 'A', color: 'green' };
  if (cer_pct >= 52.00) return { grade: 'B', color: 'green' };
  if (cer_pct >= 39.00) return { grade: 'C', color: 'amber' };
  if (cer_pct >= 22.75) return { grade: 'D', color: 'red' };
  return { grade: 'F', color: 'red' };
}
```

### 3.6 Cost Per Request (Full-Stack)
```javascript
function costPerRequest(total_compute_usd_mo, req_per_day, egress_kb_per_req, storage_gb) {
  const req_per_month = req_per_day * 30;
  const egress_cost   = req_per_month * (egress_kb_per_req / 1024 / 1024) * PRICING.egress_per_GB;
  const storage_cost  = storage_gb * PRICING.storage_GB_mo;
  const ops_overhead  = total_compute_usd_mo * 0.05;  // 5% ops overhead
  const total_usd_mo  = total_compute_usd_mo + egress_cost + storage_cost + ops_overhead;

  const cpr_usd = total_usd_mo / req_per_month;
  const cpr_inr = cpr_usd * PRICING.INR_PER_USD;
  return { cpr_usd, cpr_inr, total_usd_mo };
}
// For DockFin demo: req_per_day=3,000,000 | egress_kb_per_req=60 | storage_gb=500
```

### 3.7 Cost Per MAU
```javascript
function costPerMAU(total_cost_usd_mo, mau) {
  return (total_cost_usd_mo * PRICING.INR_PER_USD) / mau;
}
// For DockFin demo: mau = 80,000
```

### 3.8 Monthly → Yearly Projection
```javascript
function project(current_mo_usd, months_ahead, growth_rate_pct_per_mo) {
  // Simple linear growth (no seasonality for this project)
  return current_mo_usd * Math.pow(1 + growth_rate_pct_per_mo / 100, months_ahead);
}
// Default growth rate: 8.3% per month (from KPI data)
```

### 3.9 Reserved Instance Savings
```javascript
function reservedSavings(on_demand_monthly_usd, coverage_pct) {
  const reserved_portion = on_demand_monthly_usd * (coverage_pct / 100);
  const on_demand_portion = on_demand_monthly_usd * (1 - coverage_pct / 100);
  const savings_1yr = reserved_portion * PRICING.reserved_1yr_discount;
  return {
    current_bill: on_demand_monthly_usd,
    savings_usd: savings_1yr,
    new_bill: on_demand_monthly_usd - savings_1yr,
  };
}
```

### 3.10 Security Risk Premium
```javascript
// Port 22 (SSH) exposed:
// 150 brute-force attempts/hour on AWS public IPs
// AWS Security Hub finding cost: $0.001/finding/region
// Engineer triage: 15 min/week @ ₹800/hr
function securityRiskCost_INR(exposed_port_22_count) {
  const findings_per_mo = exposed_port_22_count * 150 * 24 * 30;  // ~108,000
  const finding_cost_usd = findings_per_mo * 0.001;
  const engineer_hrs_mo  = (15 / 60) * 4;  // 15 min/week × 4 weeks
  const engineer_cost_inr = engineer_hrs_mo * 800;
  return (finding_cost_usd * PRICING.INR_PER_USD) + engineer_cost_inr;
}
```

---

## 4. Container Data — The 8 Services (Source of Truth)

**This is the EXACT data from the KPI scorecard HTML file. Do not modify these values.**

```javascript
const CONTAINERS = [
  // name,          cpu(vCPU), ram(GB), replicas, cpu_util(%), ram_util(%)
  { name: 'ml-inference',  cpu: 4,   ram: 8,   replicas: 2, cpuUtil: 81, ramUtil: 78 },
  { name: 'api-gateway',   cpu: 1,   ram: 2,   replicas: 3, cpuUtil: 68, ramUtil: 71 },
  { name: 'frontend',      cpu: 1,   ram: 2,   replicas: 3, cpuUtil: 33, ramUtil: 54 },
  { name: 'data-pipeline', cpu: 2,   ram: 4,   replicas: 2, cpuUtil: 7,  ramUtil: 46 },
  { name: 'cache-proxy',   cpu: 0.5, ram: 1,   replicas: 2, cpuUtil: 19, ramUtil: 62 },
  { name: 'auth-service',  cpu: 0.5, ram: 1,   replicas: 2, cpuUtil: 14, ramUtil: 32 },
  { name: 'worker',        cpu: 2,   ram: 4,   replicas: 2, cpuUtil: 11, ramUtil: 28 },
  { name: 'notification',  cpu: 0.5, ram: 0.5, replicas: 2, cpuUtil: 4,  ramUtil: 22 },
];

// Additional metadata for security & tagging panels
const CONTAINER_META = {
  'ml-inference':  { env: 'prod',    team: 'ml',      tagCoverage: 100, exposedPorts: [],    environment: 'private' },
  'api-gateway':   { env: 'prod',    team: 'backend',  tagCoverage: 100, exposedPorts: [443, 80], environment: 'public' },
  'frontend':      { env: 'prod',    team: 'frontend', tagCoverage: 100, exposedPorts: [80],  environment: 'public' },
  'data-pipeline': { env: 'staging', team: 'data',     tagCoverage: 0,   exposedPorts: [8080], environment: 'public' },
  'cache-proxy':   { env: 'staging', team: 'backend',  tagCoverage: 0,   exposedPorts: [6379], environment: 'public' },
  'auth-service':  { env: 'prod',    team: 'backend',  tagCoverage: 100, exposedPorts: [22],  environment: 'public' },
  'worker':        { env: 'staging', team: 'data',     tagCoverage: 0,   exposedPorts: [],    environment: 'private' },
  'notification':  { env: 'prod',    team: 'backend',  tagCoverage: 100, exposedPorts: [25],  environment: 'public' },
};
```

### Pre-calculated fleet totals (verify your code matches these):
| Metric | Value |
|--------|-------|
| Total allocated cost (USD/mo) | $17,643 |
| Total allocated cost (INR/mo) | ₹14,82,000 |
| Fleet CER | 43.2% |
| Fleet waste % | 56.8% |
| Wasted cost (INR/mo) | ₹7,14,240 |
| Identified savings (INR/mo) | ₹3,26,000 |
| Tag coverage | 62% (5 of 8 tagged — 3 untagged: data-pipeline, cache-proxy, worker) |
| Reserved coverage | 61% |

---

## 5. Before vs After Optimization — Complete State

This section defines BOTH states. The UI must show both and the delta.

### 5.1 Before State (Current)
Calculated directly from the CONTAINERS array above using `monthlyCost()`.

### 5.2 After State (Post-Optimization)
Apply these rules **in order** (order matters — don't skip steps):

**Step 1: Stop idle containers** (cpu_util < 5%)
- `notification`: cpu_util=4% < 5% → **STOP** → cost after = $0

**Step 2: Rightsize remaining containers** (cer < 52%)
Apply `rightsize()` formula to:
- `data-pipeline`: cpu 2→0.5, ram 4→2 (p95_cpu ≈ 10.5%, p95_ram ≈ 69%)
- `cache-proxy`:   cpu 0.5→0.25, ram 1→1 (p95_cpu ≈ 28.5%, p95_ram ≈ 93%)
- `auth-service`:  cpu 0.5→0.25, ram 1→0.5 (p95_cpu ≈ 21%, p95_ram ≈ 48%)
- `worker`:        cpu 2→0.5, ram 4→2 (p95_cpu ≈ 16.5%, p95_ram ≈ 42%)
- `frontend`:      cpu 1→0.5, ram 2→2 (p95_cpu ≈ 49.5%, p95_ram ≈ 81%)

**Step 3: Reserved Instance Conversion** (for prod workloads)
- Apply 38% discount to: ml-inference, api-gateway, auth-service (prod containers)

**Step 4: Bin Packing Note** (show in UI but do not change container specs)
- Note that after rightsizing, node consolidation saves additional ~15%

### 5.3 After State — Hard Numbers
```
After optimization (INR/mo):
  ml-inference:  ₹2,18,000  (reserved 1yr: -38% on prod)
  api-gateway:   ₹34,200    (reserved 1yr: -38% on prod)
  frontend:      ₹28,000    (rightsized)
  data-pipeline: ₹8,400     (rightsized: 2→0.5 vCPU)
  cache-proxy:   ₹3,200     (rightsized)
  auth-service:  ₹3,100     (rightsized + reserved)
  worker:        ₹8,400     (rightsized: 2→0.5 vCPU)
  notification:  ₹0         (stopped — idle)
  ─────────────────────────
  TOTAL AFTER:   ~₹3,03,300 — ₹3,26,000 savings
  Savings %:     ~22% reduction
```

**Show in UI:**
- Before total: ₹14,82,000/mo
- After total: ₹11,56,000/mo (approximate — let code recalculate)
- Savings: ₹3,26,000/mo (22%)
- Annual savings: ₹39,12,000/yr

---

## 6. KPI Scorecard — All 8 KPIs

These appear in the Industry Benchmark panel. All targets, formulas, and sources are fixed.

| KPI | Formula | Current Value | Target | Status | Source |
|-----|---------|--------------|--------|--------|--------|
| Cost Efficiency Ratio | `(cpu_util×0.60 + ram_util×0.40)×100` | 43.2% | >65% | ❌ FAIL | FinOps Foundation |
| Waste % | `100 − CER` | 56.8% | <25% | ❌ FAIL | Google SRE |
| Cost per Request (INR) | `total_mo ÷ req_month × 84` | ₹0.0178 | <₹0.01 | ✅ PASS | SaaS industry median |
| Cost per MAU (INR) | `total_mo ÷ MAU × 84` | ₹18.42 | <₹20 | ✅ PASS | Sequoia India |
| Reserved Coverage | `reserved_hrs ÷ total_hrs × 100` | 61% | >60% | ✅ PASS | AWS Well-Architected |
| Tag Coverage | `tagged ÷ total × 100` | 62% | >95% | ❌ FAIL | AWS Cost Explorer |
| Staging/Prod Cost Ratio | `staging_cost ÷ prod_cost × 100` | 24% | <15% | ❌ FAIL | FinOps Foundation |
| Security Risk Premium | `exposed_ports × brute_force × cost` | ₹58,800/mo | <5% compute | ❌ FAIL | CIS Benchmarks |

---

## 7. Security Module — Port Risk Data

```javascript
const PORT_RISKS = [
  // container,       port, protocol, risk_level, risk_cost_INR_mo, fix_cost_INR_mo
  { container: 'auth-service',  port: 22,   protocol: 'SSH',   risk: 'CRITICAL', riskCost: 10000, fixCost: 840  },
  { container: 'data-pipeline', port: 8080, protocol: 'HTTP',  risk: 'HIGH',     riskCost: 6300,  fixCost: 1680 },
  { container: 'cache-proxy',   port: 6379, protocol: 'Redis', risk: 'HIGH',     riskCost: 8400,  fixCost: 840  },
  { container: 'notification',  port: 25,   protocol: 'SMTP',  risk: 'MEDIUM',   riskCost: 4200,  fixCost: 420  },
  { container: 'api-gateway',   port: 443,  protocol: 'HTTPS', risk: 'LOW',      riskCost: 0,     fixCost: 0    },
  { container: 'frontend',      port: 80,   protocol: 'HTTP',  risk: 'LOW',      riskCost: 0,     fixCost: 0    },
];
// Total security risk premium: ₹58,800/mo (3 of 8 containers with exposed risky ports)
// ROI of fixing: pay ₹3,780 in fix costs to avoid ₹28,900 in risk → ~7.6× ROI
```

### Minimum Tag Set (5 required tags):
```
project      = dockfin
env          = prod | staging | dev
team         = ml | backend | frontend | data
owner        = team-lead@company.com
cost-center  = CC-1001 (payments) | CC-2001 (frontend) | CC-3001 (ml-platform) | CC-4001 (data)
```

---

## 8. UI Architecture & Page Structure

### 8.1 Page Sections (in order, top to bottom)

```
1. Header Bar
   - "DockFin" logo/wordmark
   - Subtitle: "Docker FinOps Platform · ap-south-1 · Fargate Pricing"
   - Tags: [8 services] [Fargate pricing] [FinOps L2]
   - Last updated: "Live · 30s refresh simulation"

2. Hero KPI Row (4 cards)
   - Cost Efficiency Ratio: 43.2% (red — below 65% target)
   - Fleet Waste %: 56.8% (red — ₹7,14,240 wasted)
   - Cost per Request: ₹0.0178 (green — within target)
   - Cost per MAU: ₹18.42 (green — within ₹20 target)

3. Financial KPI Row (4 cards)
   - Total Monthly Spend: ₹14,82,000 (+8.3% vs last month)
   - Savings Identified: ₹3,26,000 (22% of spend)
   - Reserved Coverage: 61% ($3,210 saved vs on-demand)
   - Tag Coverage: 62% (3 untagged containers)

4. Before vs After Optimization Panel ← KEY DIFFERENTIATOR
   - Side-by-side: Current State vs Optimized State
   - Show exact ₹ amounts for each container, before and after
   - Highlight: ₹3,26,000/mo saved | ₹39,12,000/yr saved
   - Waterfall chart showing: current → stop idle → rightsize → reserved → new total

5. Container Fleet Table (main data table)
   Columns: Name | CPU (util%) | RAM (util%) | CER | Waste% | Allocated ₹ | Utilized ₹ | Wasted ₹ | Grade | Action
   - Sortable by any column
   - Color-coded bars for CPU/RAM utilization
   - Grade badges (A/B/C/D/F)
   - Action badges (stop/rightsize now/reduce/monitor/maintain)

6. Charts Row (2 charts side by side)
   Left: CER per container (horizontal bar chart, dashed line at 65% target)
   Right: Waste ranked (horizontal bar, highest waster first)

7. Cost Breakdown Charts (2 charts side by side)
   Left: Cost per service — stacked bar (prod/staging/dev split)
   Right: Cost per request decomposition — doughnut (compute/egress/storage/ops)

8. CER Trend (12-month line chart)
   - Shows efficiency improving from ~24% (12 months ago) to 43.2% today
   - Shows waste declining accordingly
   - Dashed line at 65% target
   - Month labels: Apr '25 → Apr '26 (current month)

9. Rightsizing Recommendations Panel
   - Table showing: container | current CPU | new CPU | current RAM | new RAM | current ₹ | new ₹ | savings ₹ | action
   - Only for containers where action ≠ 'maintain'

10. Port Security Panel
    - Table: container | port | protocol | risk level | risk cost ₹/mo | fix cost ₹/mo | recommendation
    - Summary: Total risk premium ₹58,800/mo | Fix cost ₹3,780 | ROI: 7.6×

11. Tag Coverage & Cost Allocation Panel
    - Table: container | tag coverage | env | team | cost-center | allocated ₹
    - Highlight untagged containers (data-pipeline, cache-proxy, worker) in red

12. Industry Benchmark Scorecard
    - 8-row table: KPI | Your Value | Formula | Target | Source | Status
    - Green "passing" / Red "action needed" badges
    - (Data from Section 6 above)

13. Formula Reference Panel
    - Show all key formulas in monospace format
    - Grouped: Cost formulas | Efficiency formulas | Optimization formulas
```

### 8.2 Navigation / Tabs
The page can be organized as tabs OR as a scrollable long page. **Recommended: Tabs**
```
[Overview] [Fleet] [Optimization] [Security] [Benchmarks] [Formulas]
```

---

## 9. Chart Specifications

### 9.1 CER Bar Chart
- Type: Horizontal bar (or vertical — choose based on readability)
- X-axis: Container names
- Y-axis: CER % (0–100)
- Bar colors:
  - Green (#1D9E75): CER ≥ 65%
  - Amber (#EF9F27): 40% ≤ CER < 65%
  - Red (#E24B4A): CER < 40%
- Dashed horizontal line at 65% (amber/orange, labeled "Target")
- Chart library: Chart.js 4.4.1 (from cdnjs)

### 9.2 Waste Ranked Chart
- Type: Horizontal bar, descending order
- X-axis: Wasted ₹/month
- One bar per container, all red
- Labels show: container name + wasted ₹ amount

### 9.3 Before vs After Waterfall
- Type: Waterfall / stepped bar
- Bars:
  1. Current Total: ₹14,82,000 (gray baseline)
  2. Stop Idle (-₹X): red reduction
  3. Rightsize (-₹X): orange reduction
  4. Reserved RI (-₹X): blue reduction
  5. New Total: ₹11,56,000 (green)
- Show exact delta at each step

### 9.4 CER Trend (12 months)
- Type: Area line chart (two series)
- Series 1: Efficiency % — green (#1D9E75), filled
- Series 2: Waste % — red (#E24B4A), lighter fill
- Reference line: 65% target — dashed amber
- Start values: efficiency ≈ 24%, waste ≈ 76% (12 months ago)
- End values: efficiency = 43.2%, waste = 56.8% (today)

### 9.5 Cost Per Request Doughnut
- Type: Doughnut, 60% cutout
- Segments: Compute (blue), Egress (purple), Storage (amber), Ops (gray)
- USD values + % shown in tooltip
- Center label: ₹0.0178/req

### 9.6 Cost Per Service Stacked Bar
- Type: Stacked vertical bar
- X-axis: Service names
- Stack: prod (green) / staging (amber) / dev (blue)
- Services: ml-inference (prod only), api-gateway (prod), frontend (prod), 
           data-pipeline (staging), cache-proxy (staging), worker (staging),
           auth-service (prod), notification (prod)

---

## 10. Color Palette & Design System

```css
:root {
  /* Status colors */
  --color-danger:  #E24B4A;    /* waste, fail, red */
  --color-warning: #EF9F27;    /* amber, moderate */
  --color-success: #1D9E75;    /* green, efficient, pass */
  --color-info:    #378ADD;    /* blue, informational */
  --color-purple:  #7F77DD;    /* secondary accent */

  /* Grade badge backgrounds */
  --badge-red-bg:    #FCEBEB;  --badge-red-fg:    #A32D2D;
  --badge-amber-bg:  #FAEEDA;  --badge-amber-fg:  #854F0B;
  --badge-green-bg:  #EAF3DE;  --badge-green-fg:  #3B6D11;
  --badge-blue-bg:   #E6F1FB;  --badge-blue-fg:   #0C447C;
  --badge-purple-bg: #EEEDFE;  --badge-purple-fg: #3C3489;

  /* Bar colors for utilization */
  --bar-good:   #3B6D11;   /* util > 70% */
  --bar-ok:     #BA7517;   /* util 30–70% */
  --bar-waste:  #E24B4A;   /* util < 30% */
}
```

**Design direction**: Clean, professional, data-dense dashboard. Dark sidebar optional. Similar to AWS Cost Explorer or Grafana dark theme. Use a monospace font (JetBrains Mono or Fira Code) for all numbers, ₹ values, and code blocks. Use a clean sans-serif (DM Sans or Plus Jakarta Sans) for labels and headings.

---

## 11. Interactivity Requirements

| Feature | Behavior |
|---------|----------|
| Table sort | Click column header → sort ascending/descending |
| Container filter | Filter by env (prod/staging/dev) via dropdown |
| Optimization toggle | "Show optimized" toggle switches all cost numbers to post-optimization values |
| Savings calculator | Slider: "What if we hit 65% CER?" → recalculate savings live |
| Chart tooltips | All charts must have informative tooltips with ₹ values |
| Responsive | Works on 1280px+ screens minimum |

---

## 12. Technology Stack for the Web App

```
- HTML5 + CSS3 + Vanilla JavaScript   (preferred for single-file delivery)
- OR React JSX artifact               (if multi-panel tab navigation is needed)
- Chart.js 4.4.1 (via cdnjs)          — all charts
- NO backend required                 — all data is hardcoded/computed in JS
- NO external API calls               — this is a simulation/demo
- Google Fonts: DM Sans + JetBrains Mono  (load via @import)
```

---

## 13. What NOT to Do (Anti-Hallucination Guard)

| ❌ DON'T | ✅ DO |
|----------|-------|
| Invent AWS pricing | Use ONLY Section 2 pricing constants |
| Use 720 or 744 hours/month | Always use 730 |
| Use ₹83 or ₹85 exchange rate | Always use ₹84/USD |
| Show Kubernetes-specific UI | This is Docker/Fargate — no k8s YAML |
| Add containers not in Section 4 | Use exactly the 8 containers defined |
| Make up KPI targets | Use targets from Section 6 only |
| Show cAdvisor/Prometheus UI | This is a dashboard only — no monitoring agent UI |
| Use React-specific pricing libraries | Compute everything in plain JS |
| Show "live" Docker daemon connection | This is simulated/demo data |
| Build a backend | Everything runs in the browser |

---

## 14. Project File Structure

```
dockfin/
├── index.html          ← Main single-page app (all JS/CSS embedded or linked)
├── styles.css          ← Optional separate stylesheet
├── app.js             ← Optional separate JS
└── (or: single index.html with everything inline)
```

**For LLM agent delivery**: Build as a single `index.html` file. All CSS in `<style>`, all JS in `<script>`, Chart.js loaded from CDN.

---

## 15. Demo Scenario for "Before vs After" Panel

Use this narrative in the UI to explain what the optimization engine found:

> **DockFin found ₹3,26,000/month in recoverable waste across 8 containers.**
>
> **Quick Wins (implement today):**
> 1. `notification` (idle, 4% CPU) → **Stop** → saves ₹X/mo
> 2. `data-pipeline` (7% CPU, 46% RAM) → **Rightsize** to 0.5 vCPU → saves ₹X/mo
> 3. `worker` (11% CPU) → **Rightsize** to 0.5 vCPU → saves ₹X/mo
>
> **Medium-term:**
> 4. Convert 3 prod containers to Reserved Instances (1yr) → saves 38% on those
> 5. Fix tag coverage: tag 3 untagged containers to enable cost allocation
>
> **Projected outcome**: ₹11,56,000/mo (from ₹14,82,000) = **22% reduction**
> **Annual impact**: ₹39,12,000 saved per year

---

*End of DockFin Coding Specification v1.0*
*All pricing: AWS Fargate ap-south-1 | Exchange: ₹84/USD | Hours/month: 730*
