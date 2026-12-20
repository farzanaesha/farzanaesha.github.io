---
layout: page
title: Projects
permalink: /projects/
---

<section class="page-section">
  <h1 class="page-title">Projects</h1>

  <div class="card">
    <p class="card-meta">Web scraping · Data cleaning · Dashboard · Choropleth map</p>
    <h3>Bangladesh Election 2026: From Web Scraping to Dashboard</h3>
    <p>Scraped seat-by-seat results for the 2026 parliamentary election and merged them with a candidate list and a Bangla-language voter list into one clean table of 300 constituencies across 64 districts.</p>
    <ul class="card-list">
      <li>Standardised 31 district spelling variants and translated Bangla names and digits</li>
      <li>Detected and logged duplicates, missing seats, and 31 <code>TBD</code> and 3 postponed results</li>
      <li>Built an interactive dashboard, a 64-district choropleth map and an Excel report</li>
    </ul>
    <p class="card-tools">Python · pandas · openpyxl · Plotly · GeoJSON · Excel</p>
    <a href="https://github.com/farzanaesha/bangladesh-election-2026-analysis" class="read-more">View on GitHub →</a>
  </div>

  <div class="card">
    <p class="card-meta">Public health · Exploratory analysis · Interactive maps</p>
    <h3>Global COVID-19 Impact Analysis</h3>
    <p>Cleaned and explored Our World in Data's global COVID-19 dataset and built 12 interactive Plotly charts: mortality waves, a Bangladesh time series, a policy-stringency map and a deaths-per-million map.</p>
    <ul class="card-list">
      <li>Median age correlates strongly with deaths per million (r = 0.69); diabetes prevalence does not (r = −0.02)</li>
      <li>Policy stringency vs. deaths shows near-zero correlation even with a 21-day lag, a sign of reverse causality</li>
    </ul>
    <p class="card-tools">Python · pandas · Plotly · Jupyter</p>
    <a href="https://github.com/farzanaesha/covid-global-trends" class="read-more">View on GitHub →</a>
  </div>

  <div class="card">
    <p class="card-meta">Finance · Time series · Live dashboard</p>
    <h3>Crypto Analysis &amp; Live Dashboard</h3>
    <p>Exploratory analysis of Bitcoin, Ethereum, BNB and XRP (Jan 2023 to Oct 2025) plus a live Dash app that streams one-minute XRP/USDT candles from Binance.</p>
    <ul class="card-list">
      <li>Cumulative returns: XRP +641%, BTC +559%, BNB +346%, ETH +220%</li>
      <li>Daily volatility from 2.5% (BTC) to 4.6% (XRP); BNB–BTC price correlation 0.91</li>
      <li>Bollinger Bands, candlestick charts and real-time updates</li>
    </ul>
    <p class="card-tools">Python · yfinance · ccxt · Plotly Dash</p>
    <a href="https://github.com/farzanaesha/crypto_analysis" class="read-more">View on GitHub →</a>
  </div>
</section>
