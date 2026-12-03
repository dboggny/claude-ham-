---
title: 'PropMap part 2: map page (propmap.html) for the FT8/WSPR to CW map'
category: software
author: KD2RCQ
tags: [propagation, WSJT-X, map, javascript, canvas, FT8, WSPR, CW]
bands: [160m, 80m, 60m, 40m, 30m, 20m, 17m, 15m, 12m, 10m, 6m]
modes: [FT8, WSPR, CW]
created: '2026-12-01'
---

## Summary
The map page for PropMap: draws the outlines, great-circle lines, median SNR coloring and side list, and holds the settings (home grid, green and red cutoffs, report windows). Save as map\propmap.html next to PropMap.ahk from part 1.

## Details
This is part 2 of 2. Part 1 (PropMap part 1: FT8/WSPR to CW propagation map, setup and AHK program) has setup, the research behind the cutoffs, and PropMap.ahk. Save the code below as map\propmap.html.

Before first use, change HOME_GRID at the top of the script to your own Maidenhead grid. GREEN_AT (-6) and RED_AT (-18) are the color cutoffs, and FT8_WINDOW_MIN (15) and WSPR_WINDOW_MIN (30) are the minutes a report counts toward the median. See part 1 for how those numbers were chosen. The page needs map\countries.js (window.COUNTRIES) and map\us_states.js (window.US_STATES) built from Natural Earth GeoJSON, as described in part 1.

--- map\propmap.html ---
```html
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title>FT8 to CW Map</title>
<style>
  html, body { margin: 0; height: 100%; background: #fff; color: #000; font: 13px "Segoe UI", sans-serif; overflow: hidden; }
  #bar { position: absolute; left: 0; right: 0; top: 0; height: 34px; display: flex; align-items: center; gap: 16px;
         padding: 0 10px; border-bottom: 1px solid #999; background: #f4f4f4; white-space: nowrap; }
  #bar input[type=number] { width: 52px; }
  #bar label { cursor: pointer; }
  .sw { display: inline-block; width: 18px; height: 4px; vertical-align: middle; margin-right: 3px; }
  #map { position: absolute; left: 0; top: 35px; width: calc(100% - 260px); height: calc(100% - 35px); cursor: grab; display: block; }
  #side { position: absolute; top: 35px; right: 0; width: 259px; bottom: 0; border-left: 1px solid #999; overflow-y: auto; }
  #side table { border-collapse: collapse; width: 100%; }
  #side th, #side td { padding: 2px 6px; text-align: left; border-bottom: 1px solid #e4e4e4; }
  #side th { position: sticky; top: 0; background: #f4f4f4; }
  #status { margin-left: auto; color: #444; }
</style>
</head>
<body>
<div id="bar">
  <span>Band <select id="bandSel"><option value="live">Live</option></select></span>
  <span>Lines <input id="maxLines" type="number" min="1" max="999" value="50"></span>
  <label><input id="showG" type="checkbox" checked><span class="sw" style="background:#1a9e3a"></span>Green <span id="rngG"></span></label>
  <label><input id="showY" type="checkbox" checked><span class="sw" style="background:#e0a800"></span>Yellow <span id="rngY"></span></label>
  <label><input id="showR" type="checkbox" checked><span class="sw" style="background:#d02020"></span>Red <span id="rngR"></span></label>
  <span id="status">Waiting for WSJT-X...</span>
</div>
<canvas id="map"></canvas>
<div id="side">
  <table>
    <thead><tr><th>Call</th><th>Grid</th><th>dB</th><th>n</th><th>Min</th></tr></thead>
    <tbody id="list"></tbody>
  </table>
</div>

<script src="countries.js"></script>
<script src="us_states.js"></script>
<script>
// ---------------- Settings (edit here) ----------------
const HOME_GRID   = "AA00AA";   // CHANGE THIS to your own Maidenhead grid
const GREEN_AT    = -6;         // median SNR at or above this = green (solid copy)
const RED_AT      = -18;        // median SNR at or below this = red (not copyable)
                                // between the two = yellow (marginal)
const FT8_WINDOW_MIN  = 15;     // minutes an FT8 report counts toward the median
const WSPR_WINDOW_MIN = 30;     // minutes a WSPR report counts toward the median
// -------------------------------------------------------

const COLORS = { G: "#1a9e3a", Y: "#e0a800", R: "#d02020" };
document.getElementById("rngG").textContent = `(${GREEN_AT} dB or better)`;
document.getElementById("rngY").textContent = `(${GREEN_AT - 1} to ${RED_AT + 1} dB)`;
document.getElementById("rngR").textContent = `(${RED_AT} dB or worse)`;

function gridToLatLon(g) {
  g = g.toUpperCase();
  let lon = (g.charCodeAt(0) - 65) * 20 - 180 + (g.charCodeAt(2) - 48) * 2;
  let lat = (g.charCodeAt(1) - 65) * 10 - 90 + (g.charCodeAt(3) - 48);
  if (g.length >= 6) {
    lon += (g.charCodeAt(4) - 65) * (5 / 60) + 2.5 / 60;
    lat += (g.charCodeAt(5) - 65) * (2.5 / 60) + 1.25 / 60;
  } else { lon += 1; lat += 0.5; }
  return [lat, lon];
}
const HOME = gridToLatLon(HOME_GRID);

function bandOf(hz) {
  const mhz = hz / 1e6;
  const bands = [[1.8,2,"160m"],[3.5,4,"80m"],[5.3,5.5,"60m"],[7,7.3,"40m"],[10.1,10.15,"30m"],[14,14.35,"20m"],
                 [18.068,18.168,"17m"],[21,21.45,"15m"],[24.89,24.99,"12m"],[28,29.7,"10m"],[50,54,"6m"]];
  for (const b of bands) if (mhz >= b[0] && mhz <= b[1]) return b[2];
  return mhz.toFixed(3) + " MHz";
}

// ---------------- Data ----------------
let band = "", dial = 0, wsjtMode = "", lastPacket = 0, decodeCount = 0;
const stations = new Map();   // key band|call -> {call, grid, lat, lon, band, reports:[{t,snr}], last}

function colorOf(snr) { return snr >= GREEN_AT ? "G" : (snr <= RED_AT ? "R" : "Y"); }
function median(a) { const s = a.slice().sort((x, y) => x - y), m = s.length >> 1; return s.length % 2 ? s[m] : (s[m - 1] + s[m]) / 2; }

function parseFT8(msg) {
  const tk = msg.trim().split(/\s+/);
  if (tk.length < 2) return null;
  const grid = tk[tk.length - 1];
  if (!/^[A-R]{2}[0-9]{2}$/.test(grid) || grid === "RR73") return null;
  let i = tk.length - 2;
  if (tk[i] === "R" && i > 0) i--;
  const call = tk[i].replace(/[<>]/g, "");
  if (!/^[A-Z0-9\/]{3,}$/.test(call) || !/[0-9]/.test(call) || !/[A-Z]/.test(call) || call === "CQ") return null;
  return { call, grid };
}

function onSpot(d) {
  decodeCount++;
  if (d.mode !== "~") return;           // "~" is FT8 in the WSJT-X Decode message
  const p = parseFT8(d.msg);
  if (!p || !band) return;
  addReport(band, p.call, p.grid, d.snr, FT8_WINDOW_MIN);
}

function onWspr(d) {
  decodeCount++;
  const call = (d.call || "").replace(/[<>]/g, "");
  const grid = (d.grid || "").toUpperCase();
  if (!/^[A-R]{2}[0-9]{2}([A-X]{2})?$/.test(grid) || !/^[A-Z0-9\/]{3,}$/.test(call) || call === "...") return;
  addReport(bandOf(d.freq), call, grid, d.snr, WSPR_WINDOW_MIN);
}

function addReport(bd, call, grid, snr, winMin) {
  const key = bd + "|" + call, now = Date.now();
  let s = stations.get(key);
  if (!s) {
    const [lat, lon] = gridToLatLon(grid);
    s = { call, grid, lat, lon, band: bd, reports: [] };
    stations.set(key, s);
  } else if (s.grid !== grid) {
    [s.lat, s.lon] = gridToLatLon(grid); s.grid = grid;
  }
  s.reports.push({ t: now, snr, until: now + winMin * 60000 });
  s.last = now;
  scheduleDraw();
}

function prune() {
  const now = Date.now();
  for (const [k, s] of stations) {
    s.reports = s.reports.filter(r => r.until >= now);
    if (!s.reports.length) stations.delete(k);
  }
}

function viewBand() { const v = el("bandSel").value; return v === "live" ? band : v; }

function refreshBandList() {
  const sel = el("bandSel"), cur = sel.value;
  const bands = new Set(); for (const s of stations.values()) bands.add(s.band);
  if (cur !== "live") bands.add(cur);
  const want = ["live", ...[...bands].sort((a, b) => parseFloat(b) - parseFloat(a))];
  const sig = want.join() + "|" + band;
  if (sel.dataset.sig === sig) return;
  sel.dataset.sig = sig;
  sel.innerHTML = want.map(b => `<option value="${b}">${b === "live" ? "Live" + (band ? " (" + band + ")" : "") : b}</option>`).join("");
  sel.value = cur;
}

function shown() {
  const want = { G: el("showG").checked, Y: el("showY").checked, R: el("showR").checked };
  const max = Math.max(1, parseInt(el("maxLines").value) || 1);
  const out = [], vb = viewBand();
  for (const s of stations.values()) {
    if (s.band !== vb) continue;
    s.med = median(s.reports.map(r => r.snr));
    s.col = colorOf(s.med);
    if (want[s.col]) out.push(s);
  }
  out.sort((a, b) => b.last - a.last);
  return out.slice(0, max);
}

// ---------------- Map drawing ----------------
const cv = el("map"), ctx = cv.getContext("2d");
let view = { cx: -40, cy: 25, k: 1 };   // center lon/lat and pixels per degree
let W = 0, H = 0;

function buildPath(fc) {
  const p = new Path2D();
  for (const f of fc.features) {
    const g = f.geometry; if (!g) continue;
    const polys = g.type === "Polygon" ? [g.coordinates] : g.type === "MultiPolygon" ? g.coordinates : [];
    for (const poly of polys) for (const ring of poly) {
      ring.forEach((c, i) => i ? p.lineTo(c[0], -c[1]) : p.moveTo(c[0], -c[1]));
      p.closePath();
    }
  }
  return p;
}
const countryPath = buildPath(window.COUNTRIES);
const statePath = buildPath(window.US_STATES);

function resetView() { view = { cx: -40, cy: 25, k: Math.min(W / 360, H / 150) * 1.6 }; }

function resize() {
  const r = cv.getBoundingClientRect(), dpr = window.devicePixelRatio || 1;
  W = r.width; H = r.height;
  cv.width = W * dpr; cv.height = H * dpr;
  if (view.k === 1) resetView();
  draw();
}

// great-circle points between two lat/lon, broken at the date line
function gcSegments(a, b, n = 64) {
  const rad = Math.PI / 180, deg = 180 / Math.PI;
  const [la1, lo1, la2, lo2] = [a[0] * rad, a[1] * rad, b[0] * rad, b[1] * rad];
  const v1 = [Math.cos(la1) * Math.cos(lo1), Math.cos(la1) * Math.sin(lo1), Math.sin(la1)];
  const v2 = [Math.cos(la2) * Math.cos(lo2), Math.cos(la2) * Math.sin(lo2), Math.sin(la2)];
  const om = Math.acos(Math.min(1, Math.max(-1, v1[0] * v2[0] + v1[1] * v2[1] + v1[2] * v2[2])));
  const segs = [[]];
  let prevLon = null;
  for (let i = 0; i <= n; i++) {
    const t = i / n;
    let x, y, z;
    if (om < 1e-6) { [x, y, z] = v1; }
    else {
      const s1 = Math.sin((1 - t) * om) / Math.sin(om), s2 = Math.sin(t * om) / Math.sin(om);
      x = s1 * v1[0] + s2 * v2[0]; y = s1 * v1[1] + s2 * v2[1]; z = s1 * v1[2] + s2 * v2[2];
    }
    const lat = Math.atan2(z, Math.hypot(x, y)) * deg, lon = Math.atan2(y, x) * deg;
    if (prevLon !== null && Math.abs(lon - prevLon) > 180) segs.push([]);
    segs[segs.length - 1].push([lon, -lat]);
    prevLon = lon;
  }
  return segs;
}

let drawPending = false;
function scheduleDraw() { if (!drawPending) { drawPending = true; requestAnimationFrame(() => { drawPending = false; draw(); }); } }

function draw() {
  const dpr = window.devicePixelRatio || 1, k = view.k;
  ctx.setTransform(1, 0, 0, 1, 0, 0);
  ctx.fillStyle = "#fff"; ctx.fillRect(0, 0, cv.width, cv.height);
  ctx.setTransform(k * dpr, 0, 0, k * dpr, (W / 2 - view.cx * k) * dpr, (H / 2 + view.cy * k) * dpr);
  ctx.lineJoin = "round";
  ctx.strokeStyle = "#000"; ctx.lineWidth = 0.6 / k; ctx.stroke(countryPath);
  ctx.strokeStyle = "#555"; ctx.lineWidth = 0.4 / k; ctx.stroke(statePath);

  refreshBandList();
  const list = shown();
  const order = { R: 0, Y: 1, G: 2 };   // draw red first so green sits on top
  list.slice().sort((a, b) => order[a.col] - order[b.col]).forEach(s => {
    ctx.strokeStyle = COLORS[s.col]; ctx.lineWidth = 2 / k;
    for (const seg of gcSegments([s.lat, s.lon], HOME)) {
      ctx.beginPath(); seg.forEach((p, i) => i ? ctx.lineTo(p[0], p[1]) : ctx.moveTo(p[0], p[1])); ctx.stroke();
    }
    ctx.fillStyle = COLORS[s.col];
    ctx.beginPath(); ctx.arc(s.lon, -s.lat, 3.5 / k, 0, 7); ctx.fill();
  });
  ctx.fillStyle = "#000";
  ctx.beginPath(); ctx.arc(HOME[1], -HOME[0], 4.5 / k, 0, 7); ctx.fill();

  // side list
  const now = Date.now();
  el("list").innerHTML = list.map(s =>
    `<tr><td><span class="sw" style="background:${COLORS[s.col]}"></span>${s.call}</td><td>${s.grid}</td>` +
    `<td>${Math.round(s.med)}</td><td>${s.reports.length}</td><td>${Math.floor((now - s.last) / 60000)}</td></tr>`).join("");
  updateStatus();
}

function updateStatus() {
  const vb = viewBand();
  let n = 0; for (const s of stations.values()) if (s.band === vb) n++;
  let txt = `Showing ${vb || "?"}: ${n} senders`;
  if (!lastPacket) txt = "Waiting for WSJT-X on UDP 2237...";
  else if (Date.now() - lastPacket > 60000) txt += "  |  No data from WSJT-X for " + Math.floor((Date.now() - lastPacket) / 60000) + " min";
  else txt += `  |  WSJT-X: ${band || "?"} ${wsjtMode}`;
  if (wsjtMode && wsjtMode !== "FT8" && wsjtMode !== "WSPR") txt += "  |  not FT8 or WSPR";
  el("status").textContent = txt;
}

// ---------------- Pan and zoom ----------------
let drag = null;
cv.addEventListener("mousedown", e => { drag = { x: e.clientX, y: e.clientY, cx: view.cx, cy: view.cy }; cv.style.cursor = "grabbing"; });
window.addEventListener("mouseup", () => { drag = null; cv.style.cursor = "grab"; });
window.addEventListener("mousemove", e => {
  if (!drag) return;
  view.cx = drag.cx - (e.clientX - drag.x) / view.k;
  view.cy = drag.cy + (e.clientY - drag.y) / view.k;
  scheduleDraw();
});
cv.addEventListener("wheel", e => {
  e.preventDefault();
  const r = cv.getBoundingClientRect(), mx = e.clientX - r.left - W / 2, my = e.clientY - r.top - H / 2;
  const lon = view.cx + mx / view.k, lat = view.cy - my / view.k;
  view.k = Math.min(400, Math.max(0.5, view.k * (e.deltaY < 0 ? 1.25 : 0.8)));
  view.cx = lon - mx / view.k; view.cy = lat + my / view.k;
  scheduleDraw();
}, { passive: false });
cv.addEventListener("dblclick", () => { resetView(); draw(); });

// ---------------- Controls (remembered between runs) ----------------
function el(id) { return document.getElementById(id); }
const CTRL = ["maxLines", "showG", "showY", "showR"];
try {
  const saved = JSON.parse(localStorage.getItem("propmap") || "{}");
  for (const id of CTRL) if (id in saved) el(id)[id === "maxLines" ? "value" : "checked"] = saved[id];
} catch (e) {}
for (const id of CTRL) el(id).addEventListener("input", () => {
  try { const o = {}; for (const c of CTRL) o[c] = c === "maxLines" ? el(c).value : el(c).checked; localStorage.setItem("propmap", JSON.stringify(o)); } catch (e) {}
  draw();
});

// ---------------- Messages from AHK ----------------
if (window.chrome && window.chrome.webview) {
  window.chrome.webview.addEventListener("message", e => {
    const d = e.data;
    lastPacket = Date.now();
    if (d.type === "status") { dial = d.dial; band = bandOf(d.dial); wsjtMode = d.mode; scheduleDraw(); }
    else if (d.type === "spot") onSpot(d);
    else if (d.type === "wspr") onWspr(d);
  });
}

el("bandSel").addEventListener("change", draw);
setInterval(() => { prune(); draw(); }, 15000);
window.addEventListener("resize", resize);
resize();
</script>
</body>
</html>
```

## Sources
Companion entry: PropMap part 1 | PA3FWM, SNR of digital modes: https://www.pa3fwm.nl/technotes/tn09b.html | K0NR, weak-signal performance of common modulation formats: https://www.amateurradio.com/weak-signal-performance-of-common-modulation-formats/ | Natural Earth GeoJSON (public domain): https://github.com/martynafford/natural-earth-geojson
