# stock-market-analysis
stock market analysis project by David Lascano Rodriguez, Eduardo Almayaca, Anthony Pilamunga, Andrew, and Arham Usman

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Stock Market Analysis</title>
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@tabler/icons-webfont@latest/tabler-icons.min.css" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
 
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: #f5f5f3;
      color: #1a1a1a;
      padding: 2rem;
      min-height: 100vh;
    }
 
    @media (prefers-color-scheme: dark) {
      body { background: #1a1a1a; color: #e8e8e8; }
      .metric { background: #2a2a2a; }
      .ticker-btn { background: #2a2a2a; border-color: rgba(255,255,255,0.15); color: #e8e8e8; }
      .range-btn { border-color: rgba(255,255,255,0.15); color: #999; }
      .chart-wrapper { background: #222; border-color: rgba(255,255,255,0.08); }
      .legend-item { color: #999; }
      .ask-btn { background: #2a2a2a; border-color: rgba(255,255,255,0.15); color: #e8e8e8; }
    }
 
    h1 { font-size: 22px; font-weight: 500; margin-bottom: 1.5rem; }
 
    .ticker-row { display: flex; gap: 10px; margin-bottom: 1.25rem; flex-wrap: wrap; }
 
    .ticker-btn {
      padding: 6px 16px;
      border-radius: 8px;
      border: 0.5px solid rgba(0,0,0,0.15);
      background: #fff;
      cursor: pointer;
      font-size: 13px;
      font-weight: 500;
      color: #1a1a1a;
      transition: background 0.15s;
    }
    .ticker-btn.active { background: #378ADD; color: #fff; border-color: #378ADD; }
    .ticker-btn:hover:not(.active) { background: #f0f0ee; }
 
    .metric-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-bottom: 1.5rem; }
    @media (max-width: 600px) { .metric-grid { grid-template-columns: repeat(2, 1fr); } }
 
    .metric { background: #ebebea; border-radius: 8px; padding: 12px 14px; }
    .metric-label { font-size: 12px; color: #888; margin-bottom: 4px; }
    .metric-value { font-size: 20px; font-weight: 500; }
    .metric-change { font-size: 12px; margin-top: 2px; }
    .up { color: #2a9d5c; }
    .dn { color: #e24b4a; }
 
    .range-row { display: flex; gap: 8px; margin-bottom: 1.25rem; }
    .range-btn {
      padding: 4px 12px;
      border-radius: 8px;
      border: 0.5px solid rgba(0,0,0,0.15);
      background: transparent;
      cursor: pointer;
      font-size: 12px;
      color: #888;
      transition: all 0.15s;
    }
    .range-btn.active { border-color: #378ADD; color: #378ADD; }
    .range-btn:hover:not(.active) { color: #555; }
 
    .chart-label { font-size: 12px; color: #888; margin-bottom: 6px; }
 
    .chart-wrapper {
      background: #fff;
      border: 0.5px solid rgba(0,0,0,0.1);
      border-radius: 12px;
      padding: 1rem;
      margin-bottom: 1.25rem;
    }
 
    .legend { display: flex; gap: 16px; margin-bottom: 8px; flex-wrap: wrap; }
    .legend-item { display: flex; align-items: center; gap: 5px; font-size: 12px; color: #888; }
    .legend-swatch { width: 20px; height: 2px; display: inline-block; }
    .legend-swatch.dashed { border-top: 2px dashed; width: 20px; height: 0; }
 
    .ask-row { display: flex; gap: 8px; flex-wrap: wrap; margin-top: 1.5rem; }
    .ask-btn {
      padding: 6px 14px;
      border-radius: 8px;
      border: 0.5px solid rgba(0,0,0,0.15);
      background: #fff;
      cursor: pointer;
      font-size: 12px;
      color: #1a1a1a;
    }
    .ask-btn:hover { background: #f0f0ee; }
  </style>
</head>
<body>
 
<h1>Stock market analysis</h1>
 
<div class="ticker-row">
  <button class="ticker-btn active" onclick="selectTicker('AAPL')">AAPL</button>
  <button class="ticker-btn" onclick="selectTicker('MSFT')">MSFT</button>
  <button class="ticker-btn" onclick="selectTicker('NVDA')">NVDA</button>
  <button class="ticker-btn" onclick="selectTicker('TSLA')">TSLA</button>
</div>
 
<div class="metric-grid">
  <div class="metric"><div class="metric-label">Price</div><div class="metric-value" id="m-price">—</div><div class="metric-change" id="m-chg">—</div></div>
  <div class="metric"><div class="metric-label">52-week high</div><div class="metric-value" id="m-high">—</div></div>
  <div class="metric"><div class="metric-label">52-week low</div><div class="metric-value" id="m-low">—</div></div>
  <div class="metric"><div class="metric-label">Avg volume</div><div class="metric-value" id="m-vol">—</div></div>
</div>
 
<div class="range-row">
  <button class="range-btn active" onclick="selectRange(30,'1M')">1M</button>
  <button class="range-btn" onclick="selectRange(90,'3M')">3M</button>
  <button class="range-btn" onclick="selectRange(180,'6M')">6M</button>
  <button class="range-btn" onclick="selectRange(365,'1Y')">1Y</button>
</div>
 
<div class="chart-wrapper">
  <div class="chart-label">Price &amp; moving averages</div>
  <div class="legend">
    <span class="legend-item"><span class="legend-swatch" style="background:#378ADD;"></span>Price</span>
    <span class="legend-item"><span class="legend-swatch dashed" style="border-color:#E89A2F;"></span>MA 20</span>
    <span class="legend-item"><span class="legend-swatch dashed" style="border-color:#2a9d5c;"></span>MA 50</span>
  </div>
  <div style="position:relative; width:100%; height:240px;">
    <canvas id="priceChart" role="img" aria-label="Stock price line chart with 20-day and 50-day moving averages"></canvas>
  </div>
</div>
 
<div class="chart-wrapper">
  <div class="chart-label">Volume</div>
  <div style="position:relative; width:100%; height:100px;">
    <canvas id="volChart" role="img" aria-label="Daily trading volume bar chart"></canvas>
  </div>
</div>
 
<div class="chart-wrapper">
  <div class="chart-label">RSI (14-day) — overbought &gt;70, oversold &lt;30</div>
  <div style="position:relative; width:100%; height:90px;">
    <canvas id="rsiChart" role="img" aria-label="RSI momentum indicator chart"></canvas>
  </div>
</div>
 
<div class="ask-row">
  <span style="font-size:12px;color:#888;align-self:center;">Learn more:</span>
  <button class="ask-btn">What does RSI mean?</button>
  <button class="ask-btn">Moving average signals</button>
  <button class="ask-btn">More indicators</button>
</div>
 
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.js"></script>
<script>
  let currentTicker = 'AAPL';
  let currentRange = 30;
  let priceChart, volChart, rsiChart;
 
  const seeds = {
    AAPL: { base: 178, vol: 52e6, trend: 0.0003 },
    MSFT: { base: 415, vol: 22e6, trend: 0.0004 },
    NVDA: { base: 875, vol: 40e6, trend: 0.0006 },
    TSLA: { base: 175, vol: 90e6, trend: 0.0001 }
  };
 
  function generateData(ticker, days) {
    const s = seeds[ticker];
    let price = s.base;
    const prices = [], vols = [];
    for (let i = 0; i < days; i++) {
      const change = (Math.random() - 0.48) * 0.025 + s.trend;
      price = price * (1 + change);
      prices.push(+price.toFixed(2));
      vols.push(Math.round(s.vol * (0.6 + Math.random() * 0.8)));
    }
    return { prices, vols };
  }
 
  function movingAvg(data, n) {
    return data.map((_, i) =>
      i < n - 1 ? null : +(data.slice(i - n + 1, i + 1).reduce((a, b) => a + b, 0) / n).toFixed(2)
    );
  }
 
  function calcRSI(prices, period = 14) {
    return prices.map((_, i) => {
      if (i < period) return null;
      let gains = 0, losses = 0;
      for (let j = i - period + 1; j <= i; j++) {
        const d = prices[j] - prices[j - 1];
        if (d > 0) gains += d; else losses -= d;
      }
      const rs = gains / (losses || 0.0001);
      return +(100 - 100 / (1 + rs)).toFixed(1);
    });
  }
 
  function makeLabels(days) {
    const now = new Date();
    return Array.from({ length: days }, (_, i) => {
      const d = new Date(now);
      d.setDate(d.getDate() - (days - 1 - i));
      return d.toLocaleDateString('en-US', { month: 'short', day: 'numeric' });
    });
  }
 
  function updateMetrics(prices, vols) {
    const last = prices[prices.length - 1];
    const prev = prices[prices.length - 2];
    const chg = last - prev;
    const pct = (chg / prev * 100).toFixed(2);
    const high = Math.max(...prices).toFixed(2);
    const low = Math.min(...prices).toFixed(2);
    const avgVol = Math.round(vols.reduce((a, b) => a + b, 0) / vols.length);
 
    document.getElementById('m-price').textContent = '$' + last.toFixed(2);
    const chgEl = document.getElementById('m-chg');
    chgEl.textContent = (chg >= 0 ? '+' : '') + chg.toFixed(2) + ' (' + (chg >= 0 ? '+' : '') + pct + '%)';
    chgEl.className = 'metric-change ' + (chg >= 0 ? 'up' : 'dn');
    document.getElementById('m-high').textContent = '$' + high;
    document.getElementById('m-low').textContent = '$' + low;
    document.getElementById('m-vol').textContent = (avgVol / 1e6).toFixed(1) + 'M';
  }
 
  function render() {
    const { prices, vols } = generateData(currentTicker, currentRange);
    const labels = makeLabels(currentRange);
    const ma20 = movingAvg(prices, 20);
    const ma50 = movingAvg(prices, 50);
    const rsi = calcRSI(prices);
 
    updateMetrics(prices, vols);
 
    const isDark = matchMedia('(prefers-color-scheme:dark)').matches;
    const gridColor = isDark ? 'rgba(255,255,255,0.07)' : 'rgba(0,0,0,0.07)';
    const textColor = isDark ? '#999' : '#888';
    const upColor = prices[prices.length - 1] >= prices[0] ? '#378ADD' : '#e24b4a';
 
    if (priceChart) priceChart.destroy();
    if (volChart) volChart.destroy();
    if (rsiChart) rsiChart.destroy();
 
    priceChart = new Chart(document.getElementById('priceChart'), {
      type: 'line',
      data: {
        labels,
        datasets: [
          { label: 'Price', data: prices, borderColor: upColor, borderWidth: 2, pointRadius: 0, tension: 0.3, fill: false },
          { label: 'MA 20', data: ma20, borderColor: '#E89A2F', borderWidth: 1.5, borderDash: [4, 3], pointRadius: 0, fill: false },
          { label: 'MA 50', data: ma50, borderColor: '#2a9d5c', borderWidth: 1.5, borderDash: [4, 3], pointRadius: 0, fill: false }
        ]
      },
      options: {
        responsive: true, maintainAspectRatio: false,
        plugins: {
          legend: { display: false },
          tooltip: { mode: 'index', intersect: false, callbacks: { label: ctx => ctx.dataset.label + ': $' + ctx.parsed.y?.toFixed(2) } }
        },
        scales: {
          x: { ticks: { color: textColor, maxTicksLimit: 8, font: { size: 11 } }, grid: { color: gridColor } },
          y: { ticks: { color: textColor, font: { size: 11 }, callback: v => '$' + v }, grid: { color: gridColor } }
        }
      }
    });
 
    volChart = new Chart(document.getElementById('volChart'), {
      type: 'bar',
      data: {
        labels,
        datasets: [{ label: 'Volume', data: vols, backgroundColor: isDark ? 'rgba(55,138,221,0.4)' : 'rgba(55,138,221,0.3)', borderWidth: 0 }]
      },
      options: {
        responsive: true, maintainAspectRatio: false,
        plugins: { legend: { display: false }, tooltip: { callbacks: { label: ctx => 'Vol: ' + (ctx.parsed.y / 1e6).toFixed(1) + 'M' } } },
        scales: {
          x: { ticks: { display: false }, grid: { color: gridColor } },
          y: { ticks: { color: textColor, font: { size: 10 }, callback: v => (v / 1e6).toFixed(0) + 'M' }, grid: { color: gridColor } }
        }
      }
    });
 
    rsiChart = new Chart(document.getElementById('rsiChart'), {
      type: 'line',
      data: {
        labels,
        datasets: [
          { label: 'RSI', data: rsi, borderColor: '#7F77DD', borderWidth: 1.5, pointRadius: 0, fill: false, tension: 0.3 },
          { label: 'Overbought', data: Array(currentRange).fill(70), borderColor: 'rgba(226,75,74,0.5)', borderWidth: 1, borderDash: [3, 3], pointRadius: 0, fill: false },
          { label: 'Oversold', data: Array(currentRange).fill(30), borderColor: 'rgba(42,157,92,0.5)', borderWidth: 1, borderDash: [3, 3], pointRadius: 0, fill: false }
        ]
      },
      options: {
        responsive: true, maintainAspectRatio: false,
        plugins: { legend: { display: false } },
        scales: {
          x: { ticks: { display: false }, grid: { color: gridColor } },
          y: { min: 0, max: 100, ticks: { color: textColor, font: { size: 10 }, stepSize: 25 }, grid: { color: gridColor } }
        }
      }
    });
  }
 
  function selectTicker(t) {
    currentTicker = t;
    document.querySelectorAll('.ticker-btn').forEach(b => b.classList.toggle('active', b.textContent === t));
    render();
  }
 
  function selectRange(n, label) {
    currentRange = n;
    document.querySelectorAll('.range-btn').forEach(b => b.classList.toggle('active', b.textContent === label));
    render();
  }
 
  render();
</script>
</body>
</html>