# OffWorld
Stock Portfolio Tracker
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>My Live Stock Portfolio</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />

  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

  <style>
    :root {
      --bg: #ffffff;
      --card: #f8fafc;
      --accent: #0ea5e9;
      --accent-soft: rgba(14, 165, 233, 0.12);
      --text: #1e293b;
      --muted: #64748b;
      --danger: #dc2626;
      --success: #16a34a;
      --border: #e2e8f0;
      --font: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      padding: 0;
      font-family: var(--font);
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
    }

    .app {
      width: 100%;
      max-width: 1100px;
      padding: 24px 16px 40px;
    }

    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: flex-start;
      gap: 16px;
      margin-bottom: 24px;
    }

    .title-block h1 {
      margin: 0 0 4px;
      font-size: 1.8rem;
    }

    .title-block p {
      margin: 0;
      color: var(--muted);
      font-size: 0.9rem;
    }

    .pill {
      padding: 4px 10px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: #f1f5f9;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      font-size: 0.8rem;
    }

    .pill-refresh {
      cursor: pointer;
      color: var(--accent);
    }

    .summary {
      display: grid;
      grid-template-columns: repeat(3, minmax(0, 1fr));
      gap: 12px;
      margin-bottom: 20px;
    }

    .summary-card {
      background: var(--card);
      border-radius: 14px;
      padding: 12px 14px;
      border: 1px solid var(--border);
      box-shadow: 0 4px 12px rgba(0,0,0,0.06);
    }

    .summary-label {
      font-size: 0.75rem;
      color: var(--muted);
      margin-bottom: 4px;
    }

    .summary-value {
      font-size: 1.1rem;
      font-weight: 600;
    }

    .chip {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 0.7rem;
      border: 1px solid var(--border);
      background: #f1f5f9;
    }

    .chip.positive { color: var(--success); }
    .chip.negative { color: var(--danger); }

    .card {
      background: var(--card);
      border-radius: 16px;
      border: 1px solid var(--border);
      box-shadow: 0 4px 12px rgba(0,0,0,0.06);
      overflow: hidden;
      margin-top: 20px;
    }

    .card-header {
      padding: 12px 16px;
      border-bottom: 1px solid var(--border);
    }

    .card-header h2 {
      margin: 0;
      font-size: 1rem;
      color: var(--text);
    }

    .card-header p {
      margin: 2px 0 0;
      font-size: 0.8rem;
      color: var(--muted);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.8rem;
    }

    thead {
      background: #f1f5f9;
    }

    th, td {
      padding: 8px 10px;
      text-align: right;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }

    th:first-child, td:first-child { text-align: left; padding-left: 16px; }
    th:last-child, td:last-child { padding-right: 16px; }

    tbody tr:nth-child(even) { background: #f8fafc; }
    tbody tr:hover { background: #eef2f7; }

    .ticker { font-weight: 600; }
    .name { font-size: 0.7rem; color: var(--muted); }

    .gain-positive { color: var(--success); }
    .gain-negative { color: var(--danger); }

    .footer {
      margin-top: 10px;
      font-size: 0.7rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }
  </style>
</head>

<body>
<div class="app">

  <header>
    <div class="title-block">
      <h1>My Live Portfolio</h1>
      <p>Real-time snapshot of my holdings, performance, and allocation.</p>
    </div>

    <div class="pill pill-refresh" id="manual-refresh">⟳ Refresh</div>
  </header>

  <!-- SUMMARY -->
  <section class="summary">
    <div class="summary-card">
      <div class="summary-label">Portfolio value</div>
      <div class="summary-value" id="total-value">$0.00</div>
      <div class="summary-sub"><span class="chip" id="positions-count">0 positions</span></div>
    </div>

    <div class="summary-card">
      <div class="summary-label">Total P&L</div>
      <div class="summary-value" id="total-pl">$0.00</div>
      <div class="summary-sub"><span class="chip" id="total-pl-pct">0.00%</span></div>
    </div>

    <div class="summary-card">
      <div class="summary-label">Today</div>
      <div class="summary-value" id="total-day">$0.00</div>
      <div class="summary-sub"><span class="chip" id="total-day-pct">0.00%</span></div>
    </div>
  </section>

  <!-- HOLDINGS TABLE -->
  <section class="card">
    <div class="card-header">
      <h2>Holdings</h2>
      <p>Tracking price, value, and performance per position.</p>
    </div>
    <table>
      <thead>
        <tr>
          <th>Symbol</th>
          <th>Last</th>
          <th>Change</th>
          <th>Day %</th>
          <th>Shares</th>
          <th>Cost /sh</th>
          <th>Value</th>
          <th>P&L</th>
          <th>P&L %</th>
          <th>Alloc</th>
        </tr>
      </thead>
      <tbody id="holdings-body"></tbody>
    </table>
  </section>

  <!-- SECTOR PIE CHART -->
  <section class="card">
    <div class="card-header">
      <h2>Sector Allocation</h2>
      <p>Portfolio weight by sector</p>
    </div>
    <div style="padding:20px;">
      <canvas id="sectorChart" height="120"></canvas>
    </div>
  </section>

  <!-- DIVIDEND BAR CHART -->
  <section class="card">
    <div class="card-header">
      <h2>Dividend Income</h2>
      <p>Annual dividends & yield contribution</p>
    </div>
    <div style="padding:20px;">
      <canvas id="dividendChart" height="140"></canvas>
    </div>
  </section>

  <div class="footer">
    <div>Quotes are approximate. Confirm with your broker.</div>
    <div>Edit holdings inside the PORTFOLIO array in the script.</div>
  </div>

</div>

<script>
/* ============================
   1. YOUR PORTFOLIO ARRAY
   ============================ */
const PORTFOLIO = [
  // Replace these with your real holdings:
  { ticker: "SCHD", name: "Schwab U.S. Dividend Equity ETF", shares: 120, costBasis: 72.50, sector: "Dividend", dividend: 2.69 },
  { ticker: "UFO",  name: "Procure Space ETF",               shares: 80,  costBasis: 19.20, sector: "Space",    dividend: 0.14 },
  { ticker: "TCNNF",name: "Trulieve Cannabis Corp.",         shares: 300, costBasis: 7.10,  sector: "Cannabis", dividend: 0.00 },
];

/* ============================
   2. REAL-TIME QUOTE LOGIC
   ============================ */
const YF_ENDPOINT = "https://query1.finance.yahoo.com/v7/finance/quote?symbols=";

const holdingsBody = document.getElementById("holdings-body");
const totalValueEl = document.getElementById("total-value");
const totalPlEl = document.getElementById("total-pl");
const totalPlPctEl = document.getElementById("total-pl-pct");
const totalDayEl = document.getElementById("total-day");
const totalDayPctEl = document.getElementById("total-day-pct");
const positionsCountEl = document.getElementById("positions-count");

function fmtMoney(v) {
  return v.toLocaleString("en-US", { style: "currency", currency: "USD" });
}
function fmtPct(v) {
  return (v >= 0 ? "+" : "") + v.toFixed(2) + "%";
}
function classForGain(v) {
  return v > 0 ? "gain-positive" : v < 0 ? "gain-negative" : "";
}

function updateSummary(rows) {
  let totalValue = 0, totalCost = 0, totalDay = 0;

  rows.forEach(r => {
    totalValue += r.value;
    totalCost += r.cost;
    totalDay += r.dayChangeValue;
  });

  const totalPl = totalValue - totalCost;
  const totalPlPct = totalCost ? (totalPl / totalCost) * 100 : 0;
  const totalDayPct = totalValue ? (totalDay / totalValue) * 100 : 0;

  totalValueEl.textContent = fmtMoney(totalValue);
  totalPlEl.textContent = fmtMoney(totalPl);
  totalDayEl.textContent = fmtMoney(totalDay);

  totalPlPctEl.textContent = fmtPct(totalPlPct);
  totalDayPctEl.textContent = fmtPct(totalDayPct);

  totalPlPctEl.className = "chip " + (totalPl >= 0 ? "positive" : "negative");
  totalDayPctEl.className = "chip " + (totalDay >= 0 ? "positive" : "negative");

  positionsCountEl.textContent = `${rows.length} positions`;
}

let sectorChart = null;
let dividendChart = null;

function updateCharts(quotes) {
  const sectorTotals = {};
  const dividendLabels = [];
  const dividendValues = [];
  const dividendYieldValues = [];

  let portfolioValue = 0;

  quotes.forEach((q, i) => {
    const p = PORTFOLIO[i];
    const last = q.regularMarketPrice ?? 0;
    portfolioValue += last * p.shares;
  });

  quotes.forEach((q, i) => {
    const p = PORTFOLIO[i];
    const last = q.regularMarketPrice ?? 0;
    const value = last * p.shares;

    if (!sectorTotals[p.sector]) sectorTotals[p.sector] = 0;
    sectorTotals[p.sector] += value;

    const annualDiv = p.dividend * p.shares;
    dividendLabels.push(p.ticker);
    dividendValues.push(annualDiv);

    const yieldPct = portfolioValue ? (annualDiv / portfolioValue) * 100 : 0;
    dividendYieldValues.push(yieldPct);
  });

  const sectorLabels = Object.keys(sectorTotals);
  const sectorValues = Object.values(sectorTotals);

  if (sectorChart) sectorChart.destroy();
  sectorChart = new Chart(document.getElementById("sectorChart"), {
    type: "pie",
    data: {
      labels: sectorLabels,
      datasets: [{
        data: sectorValues,
        backgroundColor: ["#0ea5e9","#16a34a","#facc15","#fb7185","#a78bfa","#f472b6"]
      }]
    }
  });

  if (dividendChart) dividendChart.destroy();
  dividendChart = new Chart(document.getElementById("dividendChart"), {
    type: "bar",
    data: {
      labels: dividendLabels,
      datasets: [
        { label: "Annual Dividend ($)", data: dividendValues, backgroundColor: "#16a34a" },
        { label: "Yield Contribution (%)", data: dividendYieldValues, backgroundColor: "#0ea5e9" }
      ]
    }
  });
}

function renderTable(quotes) {
  holdingsBody.innerHTML = "";
  const rows = [];
  let portfolioTotal = 0;

  quotes.forEach((q, i) => {
    const p = PORTFOLIO[i];
    const last = q.regularMarketPrice ?? 0;
    portfolioTotal += last * p.shares;
  });

  quotes.forEach((q, i) => {
    const p = PORTFOLIO[i];
    const last = q.regularMarketPrice ?? 0;
    const prevClose = q.regularMarketPreviousClose ?? last;
    const dayChange = last - prevClose;
    const dayPct = prevClose ? (dayChange / prevClose) * 100 : 0;

    const value = last * p.shares;
    const cost = p.costBasis * p.shares;
    const pl = value - cost;
    const plPct = cost ? (pl / cost) * 100 : 0;
    const allocPct = portfolioTotal ? (value / portfolioTotal) * 100 : 0;
    const dayChangeValue = dayChange * p.shares;

    rows.push({ value, cost, dayChangeValue });

    const tr = document.createElement("tr");
    tr.innerHTML = `
      <td><div class="ticker">${p.ticker}</div><div class="name">${p.name}</div></td>
      <td>${fmtMoney(last)}</td>
      <td class="${classForGain(dayChange)}">${fmtMoney(dayChange)}</td>
      <td class="${classForGain(dayPct)}">${fmtPct(dayPct)}</td>
      <td>${p.shares}</td>
      <td>${fmtMoney(p.costBasis)}</td>
      <td>${fmtMoney(value)}</td>
      <td class="${classForGain(pl)}">${fmtMoney(pl)}</td>
      <td class="${classForGain(plPct)}">${fmtPct(plPct)}</td>
      <td>${allocPct.toFixed(1)}%</td>
    `;
    holdingsBody.appendChild(tr);
  });

  updateSummary(rows);
  updateCharts(quotes);
}

async function fetchQuotes() {
  const symbols = PORTFOLIO.map(p => p.ticker).join(",");
  const res = await fetch(YF_ENDPOINT + symbols);
  const data = await res.json();
  const quotes = data.quoteResponse.result;
  renderTable(quotes);
}

document.getElementById("manual-refresh").onclick = fetchQuotes;

fetchQuotes();
setInterval(fetchQuotes, 60000);
</script>

</body>
</html>
