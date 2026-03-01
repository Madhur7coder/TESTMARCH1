const BASE = "https://financialmodelingprep.com/api/v3";

async function fmp(endpoint) {
  const sep = endpoint.includes("?") ? "&" : "?";
  const url = `${BASE}${endpoint}${sep}apikey=${process.env.FMP_API_KEY}`;
  try {
    const res = await fetch(url, { cache: "no-store" });
    if (!res.ok) throw new Error(`FMP ${res.status}`);
    return await res.json();
  } catch (e) {
    console.error(`FMP fetch failed: ${endpoint}`, e.message);
    return null;
  }
}

// Batch fetch price changes (1D, 5D, 1M, YTD, etc.)
async function getPriceChanges(symbols) {
  const data = await fmp(`/stock-price-change/${symbols.join(",")}`);
  if (!data) return {};
  const map = {};
  for (const item of data) {
    map[item.symbol] = item;
  }
  return map;
}

// Batch fetch quotes (current price, daily change)
async function getQuotes(symbols) {
  const data = await fmp(`/quote/${symbols.join(",")}`);
  if (!data) return {};
  const map = {};
  for (const item of data) {
    map[item.symbol] = item;
  }
  return map;
}

export async function fetchAllMarketData() {
  const now = new Date();
  const timestamp = now.toLocaleString("en-US", {
    weekday: "long",
    year: "numeric",
    month: "long",
    day: "numeric",
    hour: "2-digit",
    minute: "2-digit",
    timeZone: "Asia/Dubai",
    timeZoneName: "short",
  });

  // ─── 1. INDICES & TREASURY ───
  const indexSymbols = ["%5EGSPC", "%5EIXIC", "%5ETNX"]; // S&P 500, Nasdaq, 10Y yield
  const indexQuotes = await getQuotes(indexSymbols);
  const indexChanges = await getPriceChanges(["SPY", "QQQ"]); // Use ETFs for period changes

  // ACWI ETF as proxy for MSCI ACWI
  const acwiQuotes = await getQuotes(["ACWI"]);
  const acwiChanges = await getPriceChanges(["ACWI"]);

  const sp = indexQuotes["%5EGSPC"] || indexQuotes["^GSPC"] || {};
  const nq = indexQuotes["%5EIXIC"] || indexQuotes["^IXIC"] || {};
  const tn = indexQuotes["%5ETNX"] || indexQuotes["^TNX"] || {};
  const acwi = acwiQuotes["ACWI"] || {};
  const acwiChg = acwiChanges["ACWI"] || {};
  const spyChg = indexChanges["SPY"] || {};
  const qqqChg = indexChanges["QQQ"] || {};

  const treasury = {
    yield: tn.price?.toFixed(2) || "N/A",
    change1d: tn.change ? (tn.change * 100).toFixed(1) : null,
    change1w: null, // Will be approximated
  };

  const indices = [
    {
      name: "MSCI ACWI (ETF)",
      level: acwi.price?.toLocaleString() || "N/A",
      d1: acwi.changesPercentage?.toFixed(2) || null,
      w1: acwiChg["5D"]?.toFixed(2) || null,
      m1: acwiChg["1M"]?.toFixed(2) || null,
      ytd: acwiChg.ytd?.toFixed(2) || null,
    },
    {
      name: "S&P 500",
      level: sp.price?.toLocaleString() || "N/A",
      d1: sp.changesPercentage?.toFixed(2) || null,
      w1: spyChg["5D"]?.toFixed(2) || null,
      m1: spyChg["1M"]?.toFixed(2) || null,
      ytd: spyChg.ytd?.toFixed(2) || null,
    },
    {
      name: "Nasdaq Composite",
      level: nq.price?.toLocaleString() || "N/A",
      d1: nq.changesPercentage?.toFixed(2) || null,
      w1: qqqChg["5D"]?.toFixed(2) || null,
      m1: qqqChg["1M"]?.toFixed(2) || null,
      ytd: qqqChg.ytd?.toFixed(2) || null,
    },
  ];

  // ─── 2. COMMODITIES ───
  const commoditySymbols = ["GCUSD", "SIUSD", "BTCUSD", "CLUSD", "HGUSD"];
  const comQuotes = await getQuotes(commoditySymbols);
  const comChanges = await getPriceChanges(commoditySymbols);

  const comMap = [
    { sym: "GCUSD", name: "Gold", icon: "\u{1F947}", unit: "/oz", prefix: "$" },
    { sym: "SIUSD", name: "Silver", icon: "\u{1FA99}", unit: "/oz", prefix: "$" },
    { sym: "BTCUSD", name: "Bitcoin", icon: "\u20BF", unit: "", prefix: "$" },
    { sym: "CLUSD", name: "Crude Oil (WTI)", icon: "\u{1F6E2}", unit: "/bbl", prefix: "$" },
    { sym: "HGUSD", name: "Copper", icon: "\u{1FA78}", unit: "/lb", prefix: "$" },
  ];

  const commodities = comMap.map((c) => {
    const q = comQuotes[c.sym] || {};
    const ch = comChanges[c.sym] || {};
    return {
      name: c.name,
      icon: c.icon,
      price: q.price ? `${c.prefix}${q.price.toLocaleString()}` : "N/A",
      unit: c.unit,
      d1: q.changesPercentage?.toFixed(2) || null,
      w1: ch["5D"]?.toFixed(2) || null,
      m1: ch["1M"]?.toFixed(2) || null,
      ytd: ch.ytd?.toFixed(2) || null,
    };
  });

  // ─── 3. S&P 500 SECTORS (via SPDR ETFs) ───
  const sectorETFs = [
    { sym: "XLE", name: "Energy" },
    { sym: "XLU", name: "Utilities" },
    { sym: "XLV", name: "Health Care" },
    { sym: "XLP", name: "Consumer Staples" },
    { sym: "XLRE", name: "Real Estate" },
    { sym: "XLB", name: "Materials" },
    { sym: "XLI", name: "Industrials" },
    { sym: "XLF", name: "Financials" },
    { sym: "XLC", name: "Comm. Services" },
    { sym: "XLY", name: "Consumer Disc." },
    { sym: "XLK", name: "Info. Technology" },
  ];

  const sectorSyms = sectorETFs.map((s) => s.sym);
  const sectorQuotes = await getQuotes(sectorSyms);
  const sectorChanges = await getPriceChanges(sectorSyms);

  const sectors = sectorETFs
    .map((s) => {
      const q = sectorQuotes[s.sym] || {};
      const ch = sectorChanges[s.sym] || {};
      return {
        name: s.name,
        d1: q.changesPercentage?.toFixed(2) || null,
        w1: ch["5D"]?.toFixed(2) || null,
        ytd: ch.ytd?.toFixed(2) || null,
      };
    })
    .sort((a, b) => parseFloat(b.ytd || 0) - parseFloat(a.ytd || 0));

  // ─── 4. TOP / BOTTOM STOCKS (>$10B market cap) ───
  const gainers = await fmp("/stock_market/gainers");
  const losers = await fmp("/stock_market/losers");

  // Filter for >$10B market cap and get YTD data
  const filterLargeCap = async (list, limit = 10) => {
    if (!list) return [];
    // Get quotes to check market cap
    const syms = list.slice(0, 30).map((s) => s.symbol);
    const quotes = await getQuotes(syms);
    const changes = await getPriceChanges(syms);

    return list
      .filter((s) => {
        const q = quotes[s.symbol];
        return q && q.marketCap && q.marketCap > 10_000_000_000;
      })
      .slice(0, limit)
      .map((s) => {
        const ch = changes[s.symbol] || {};
        return {
          ticker: s.symbol,
          name: s.name?.substring(0, 25) || s.symbol,
          w1: ch["5D"]?.toFixed(2) || null,
          m1: ch["1M"]?.toFixed(2) || null,
          ytd: ch.ytd?.toFixed(2) || null,
        };
      });
  };

  const topStocks = await filterLargeCap(gainers, 10);
  const bottomStocks = await filterLargeCap(losers, 10);

  // ─── 5. GLOBAL MARKETS ───
  const globalIndices = [
    { sym: "%5EGDAXI", name: "DAX", country: "Germany", flag: "\u{1F1E9}\u{1F1EA}" },
    { sym: "%5EFTSE", name: "FTSE 100", country: "United Kingdom", flag: "\u{1F1EC}\u{1F1E7}" },
    { sym: "%5EN225", name: "Nikkei 225", country: "Japan", flag: "\u{1F1EF}\u{1F1F5}" },
    { sym: "%5EHSI", name: "Hang Seng", country: "Hong Kong", flag: "\u{1F1ED}\u{1F1F0}" },
    { sym: "%5EIBEX", name: "IBEX 35", country: "Spain", flag: "\u{1F1EA}\u{1F1F8}" },
    { sym: "%5EBVSP", name: "Bovespa", country: "Brazil", flag: "\u{1F1E7}\u{1F1F7}" },
    { sym: "%5EMXX", name: "IPC", country: "Mexico", flag: "\u{1F1F2}\u{1F1FD}" },
    { sym: "%5EKS11", name: "KOSPI", country: "South Korea", flag: "\u{1F1F0}\u{1F1F7}" },
    { sym: "%5ENSEI", name: "Nifty 50", country: "India", flag: "\u{1F1EE}\u{1F1F3}" },
    { sym: "%5ESSEC", name: "SSE Composite", country: "China", flag: "\u{1F1E8}\u{1F1F3}" },
  ];

  // Use ETF proxies for global markets (more reliable on FMP)
  const globalETFs = [
    { sym: "EWG", name: "DAX", country: "Germany", flag: "\u{1F1E9}\u{1F1EA}" },
    { sym: "EWU", name: "FTSE 100", country: "United Kingdom", flag: "\u{1F1EC}\u{1F1E7}" },
    { sym: "EWJ", name: "Nikkei 225", country: "Japan", flag: "\u{1F1EF}\u{1F1F5}" },
    { sym: "EWH", name: "Hang Seng", country: "Hong Kong", flag: "\u{1F1ED}\u{1F1F0}" },
    { sym: "EWP", name: "IBEX 35", country: "Spain", flag: "\u{1F1EA}\u{1F1F8}" },
    { sym: "EWZ", name: "Bovespa", country: "Brazil", flag: "\u{1F1E7}\u{1F1F7}" },
    { sym: "EWW", name: "IPC", country: "Mexico", flag: "\u{1F1F2}\u{1F1FD}" },
    { sym: "EWY", name: "KOSPI", country: "South Korea", flag: "\u{1F1F0}\u{1F1F7}" },
    { sym: "INDA", name: "Nifty 50", country: "India", flag: "\u{1F1EE}\u{1F1F3}" },
    { sym: "FXI", name: "CSI 300", country: "China", flag: "\u{1F1E8}\u{1F1F3}" },
  ];

  const gSyms = globalETFs.map((g) => g.sym);
  const gQuotes = await getQuotes(gSyms);
  const gChanges = await getPriceChanges(gSyms);

  const globalAll = globalETFs
    .map((g) => {
      const q = gQuotes[g.sym] || {};
      const ch = gChanges[g.sym] || {};
      return {
        country: g.country,
        flag: g.flag,
        index: g.name,
        level: q.price?.toLocaleString() || "N/A",
        ytd: ch.ytd ? parseFloat(ch.ytd.toFixed(2)) : 0,
      };
    })
    .sort((a, b) => b.ytd - a.ytd);

  const topMarkets = globalAll.slice(0, 5);
  const bottomMarkets = globalAll.slice(-5).reverse();

  return {
    asOf: timestamp,
    source: `Market data as of ${now.toLocaleDateString("en-US", { month: "short", day: "numeric", year: "numeric" })}`,
    treasury,
    indices,
    commodities,
    sectors,
    topStocks,
    bottomStocks,
    topMarkets,
    bottomMarkets,
  };
}
