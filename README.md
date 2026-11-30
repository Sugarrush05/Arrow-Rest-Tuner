
# Arrow-Rest-Tuner<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Arrow Rest Tuner</title>
<meta name="description" content="Tune a compound bow arrow rest one axis at a time. Compare group sizes per setting with ANOVA and plan how many groups to shoot.">
<meta name="theme-color" content="#1F5FD1" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#0B1322" media="(prefers-color-scheme: dark)">
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icons/icon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="icons/apple-touch-icon.png">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Rest Tuner">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<style>
:root { color-scheme: light; padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px); }
html { -webkit-text-size-adjust: 100%; }
body { margin: 0; }
img { max-width: 100%; }
[hidden] { display: none !important; }
@font-face { font-family: 'Inter'; font-weight: 400; font-style: normal; font-display: swap; src: url('fonts/Inter-Regular.woff') format('woff'); }
@font-face { font-family: 'Inter'; font-weight: 500; font-style: normal; font-display: swap; src: url('fonts/Inter-Medium.woff') format('woff'); }
@font-face { font-family: 'Inter'; font-weight: 600; font-style: normal; font-display: swap; src: url('fonts/Inter-SemiBold.woff') format('woff'); }
@font-face { font-family: 'Inter'; font-weight: 700; font-style: normal; font-display: swap; src: url('fonts/Inter-Bold.woff') format('woff'); }
@font-face { font-family: 'Inter Display'; font-weight: 600; font-style: normal; font-display: swap; src: url('fonts/InterDisplay-SemiBold.woff') format('woff'); }
@font-face { font-family: 'Inter Display'; font-weight: 700; font-style: normal; font-display: swap; src: url('fonts/InterDisplay-Bold.woff') format('woff'); }
</style>
<style>
/* Layout: summary of both axes on top; below it one axis at a time (tabs) with entry on the left and verdict, distribution plot, ANOVA and stats on the right. */
:root {
  --bg: #FFFFFF;
  --surface: #EDF3FC;
  --field: #FFFFFF;
  --fg: #0F1F3D;
  --muted: #566887;
  --line: #C6D4EB;
  --accent: #1F5FD1;
  --accent-fg: #FFFFFF;
  --red: #D64545;
  --good: #12803F;
  --good-bg: #DDF3E6;
  --warn: #B3382F;
  --warn-bg: #FBE7E5;
  --s0: #1F5FD1;
  --s1: #D64545;
  --s2: #2AA3D8;
  --s3: #0F2F6E;
  --s4: #F08A8A;
  --s5: #7C8DB0;
  --font-display: 'Inter Display', 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
  --font-body: 'Inter', system-ui, -apple-system, 'Segoe UI', sans-serif;
  --font-mono: ui-monospace, 'SF Mono', 'Roboto Mono', Menlo, Consolas, monospace;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --bg: #0B1322;
    --surface: #131D33;
    --field: #0E182B;
    --fg: #E4ECFA;
    --muted: #93A4C4;
    --line: #25324F;
    --accent: #5B9BFF;
    --accent-fg: #06142E;
    --red: #F2777A;
    --good: #5DD28F;
    --good-bg: #12301F99;
    --warn: #F28B82;
    --warn-bg: #3A1E1F99;
    --s0: #5B9BFF;
    --s1: #F2777A;
    --s2: #5FD0F5;
    --s3: #A9C4F5;
    --s4: #F7B0B0;
    --s5: #7C8DB0;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --bg: #0B1322;
  --surface: #131D33;
  --field: #0E182B;
  --fg: #E4ECFA;
  --muted: #93A4C4;
  --line: #25324F;
  --accent: #5B9BFF;
  --accent-fg: #06142E;
  --red: #F2777A;
  --good: #5DD28F;
  --good-bg: #12301F99;
  --warn: #F28B82;
  --warn-bg: #3A1E1F99;
  --s0: #5B9BFF;
  --s1: #F2777A;
  --s2: #5FD0F5;
  --s3: #A9C4F5;
  --s4: #F7B0B0;
  --s5: #7C8DB0;
  color-scheme: dark;
}

* { box-sizing: border-box; }
body {
  background: var(--bg);
  color: var(--fg);
  font-family: var(--font-body);
  font-size: 15px;
  line-height: 1.5;
  padding-block: 20px 40px;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}
.wrap { max-width: 1180px; margin: 0 auto; display: flex; flex-direction: column; gap: 20px; }

header.top { display: flex; flex-wrap: wrap; gap: 16px 24px; align-items: flex-end; justify-content: space-between; }
header.top > div { min-width: 0; }
h1::before { content: ""; display: inline-block; width: 0.42em; height: 0.42em; border-radius: 50%; background: var(--red); margin-right: 0.32em; vertical-align: 0.08em; }
h1 { font-family: var(--font-display); font-size: 1.9rem; line-height: 1.1; margin: 0 0 4px; letter-spacing: -0.01em; text-wrap: balance; }
.sub { margin: 0; color: var(--muted); max-width: 62ch; }
.field { display: flex; flex-direction: column; gap: 4px; }
.field label, .eyebrow { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.08em; color: var(--muted); font-weight: 600; }
select, input[type="text"], input[type="number"] {
  font: inherit; color: var(--fg); background: var(--field);
  border: 1px solid var(--line); border-radius: 6px; padding: 8px 10px; min-width: 0;
}
select:focus-visible, input:focus-visible, button:focus-visible { outline: 2px solid var(--accent); outline-offset: 1px; }

.panel { background: var(--surface); border: 1px solid var(--line); border-radius: 10px; padding: 16px; min-width: 0; }
.panel h2 { font-family: var(--font-display); font-size: 1.05rem; margin: 0 0 12px; }
.panel h3 { font-size: 0.8rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); margin: 16px 0 8px; font-weight: 600; }
.num { font-family: var(--font-mono); font-variant-numeric: tabular-nums; }
.muted { color: var(--muted); }

.summary { display: flex; flex-direction: column; gap: 12px; border-color: var(--accent); }
.summary h2 { margin: 0; }
.sum-grid { display: grid; grid-template-columns: minmax(0, 1fr); gap: 12px; }
@media (min-width: 700px) { .sum-grid { grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); } }
.sum-cell { display: flex; flex-direction: column; gap: 6px; min-width: 0; padding: 12px; border: 1px solid var(--line); border-radius: 8px; }
.sum-cell .pick { font-family: var(--font-display); font-size: 1.3rem; line-height: 1.2; margin: 0; overflow-wrap: anywhere; }
.sum-cell p { margin: 0; }

.chip { display: inline-block; font-size: 0.82rem; font-weight: 500; padding: 4px 10px; border-radius: 999px; width: fit-content; max-width: 100%; }
.chip.good { background: var(--good-bg); color: var(--good); font-weight: 700; }
.chip.warn { background: var(--warn-bg); color: var(--warn); }

.tabs { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; padding: 4px; background: var(--surface); border: 1px solid var(--line); border-radius: 10px; }
.tab { display: flex; flex-direction: column; align-items: center; padding: 10px 12px; border: 0; border-radius: 7px; background: transparent; color: var(--muted); cursor: pointer; font: inherit; }
.tab b { font-family: var(--font-display); font-size: 1.05rem; color: var(--fg); }
.tab span { font-size: 0.8rem; }
.tab[aria-selected="true"] { background: var(--accent); color: var(--accent-fg); }
.tab[aria-selected="true"] b { color: var(--accent-fg); }

.layout { display: grid; grid-template-columns: minmax(0, 1fr); gap: 20px; align-items: start; }
@media (min-width: 940px) { .layout { grid-template-columns: minmax(300px, 380px) minmax(0, 1fr); } }
.col { display: flex; flex-direction: column; gap: 16px; min-width: 0; }

.notice { font-size: 0.85rem; background: var(--warn-bg); color: var(--warn); border-radius: 8px; padding: 8px 12px; }

.setup { background: var(--surface); border: 1px solid var(--line); border-radius: 10px; padding: 14px; display: flex; flex-direction: column; gap: 10px; }
.setup-head { display: flex; align-items: center; gap: 8px; }
.setup-head .title { flex: 1; font-family: var(--font-display); font-weight: 600; font-size: 1.05rem; min-width: 0; overflow-wrap: anywhere; }
.title.bad { color: var(--warn); }
.mark svg { display: block; }
.turn-row { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1fr); gap: 8px; }
.chips { display: flex; flex-wrap: wrap; gap: 6px; }
.chips button { padding: 4px 10px; font-size: 0.9rem; }
.chips button[aria-pressed="true"] { background: var(--accent); color: var(--accent-fg); border-color: var(--accent); }
.entry { display: grid; grid-template-columns: 24px minmax(0, 1fr) 32px; gap: 6px 8px; align-items: center; }
.entry .hd { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); font-weight: 600; }
.entry .idx { font-family: var(--font-mono); font-size: 0.8rem; color: var(--muted); }
.entry input[type="number"] { width: 100%; font-family: var(--font-mono); }
.turn-row input { width: 100%; font-family: var(--font-mono); }

button { font: inherit; cursor: pointer; border-radius: 6px; border: 1px solid var(--line); background: var(--field); color: var(--fg); padding: 7px 12px; }
button:hover { border-color: var(--muted); }
button:disabled { opacity: 0.45; cursor: default; }
button:disabled:hover { border-color: var(--line); }
button.primary { background: var(--accent); color: var(--accent-fg); border-color: var(--accent); font-weight: 600; }
button.ghost { background: transparent; }
button.icon { width: 32px; height: 32px; padding: 0; line-height: 1; color: var(--muted); }
button.icon:hover { color: var(--red); border-color: var(--red); }
.row-actions { display: flex; flex-wrap: wrap; gap: 8px; }

.verdict { display: flex; flex-direction: column; gap: 10px; }
.verdict .headline, .plan-result .headline { font-family: var(--font-display); font-size: 1.4rem; line-height: 1.2; margin: 0; text-wrap: balance; }
.verdict p, .plan-result p { margin: 0; }
.plan-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 12px; align-items: end; }
.plan-grid input, .plan-grid select { width: 100%; font-family: var(--font-mono); }
.plan-grid .field label { text-transform: none; letter-spacing: 0; font-size: 0.8rem; }
.plan-result { display: flex; flex-direction: column; gap: 10px; margin-top: 16px; }
.plan-intro { margin: 0 0 12px; color: var(--muted); font-size: 0.9rem; max-width: 70ch; }

.scroll { overflow-x: auto; }
table { border-collapse: collapse; width: 100%; font-size: 0.88rem; }
th, td { padding: 7px 10px; text-align: right; white-space: nowrap; border-bottom: 1px solid var(--line); }
th { font-size: 0.72rem; text-transform: uppercase; letter-spacing: 0.06em; color: var(--muted); font-weight: 600; }
th.l, td.l { text-align: left; }
td { font-family: var(--font-mono); font-variant-numeric: tabular-nums; }
td.l { font-family: var(--font-body); }
td.best { color: var(--good); font-weight: 700; }
td.sig { color: var(--good); font-weight: 700; }
.sigtext, .hint.sigtext { color: var(--good); font-weight: 700; }
tr.win td.l { font-weight: 600; }
.swatch { display: inline-block; vertical-align: -4px; margin-right: 6px; }
.rank { color: var(--muted); }
tr.win .rank { color: var(--red); font-weight: 700; }

.legend { display: flex; flex-wrap: wrap; gap: 6px 16px; font-size: 0.85rem; margin-top: 10px; }
.legend span { display: inline-flex; align-items: center; gap: 6px; }
.chart svg { width: 100%; height: auto; display: block; }
.chart text { font-family: var(--font-mono); font-size: 13px; fill: var(--muted); }
.chart .grid { stroke: var(--line); stroke-width: 1; }
.chart .axis { stroke: var(--muted); stroke-width: 1; }
.hint { font-size: 0.85rem; color: var(--muted); margin: 10px 0 0; }

.empty { color: var(--muted); margin: 0; }
.method { font-size: 0.82rem; color: var(--muted); }
.method p { margin: 0 0 6px; max-width: 80ch; }

.headline, .pick { font-weight: 600; }
button { font-family: inherit; }
</style>
</head>
<body>
<div class="wrap">
  <header class="top">
    <div>
      <h1>Arrow Rest Tuner</h1>
      <p class="sub">Tune the rest one axis at a time. Note how far you turned the adjustment knob, shoot groups, and see which setting groups tightest.</p>
    </div>
    <div class="field">
      <label for="unit">Group size unit</label>
      <select id="unit">
        <option value="mm">Millimetres</option>
        <option value="cm">Centimetres</option>
        <option value="in">Inches</option>
      </select>
    </div>
    <div class="row-actions" role="group" aria-label="History">
      <button type="button" id="undo" disabled title="Undo the last change (Ctrl+Z)">&#8630; Undo</button>
      <button type="button" id="redo" disabled title="Redo (Ctrl+Shift+Z)">Redo &#8631;</button>
    </div>
  </header>

  <section class="panel summary" aria-live="polite">
    <h2>Recommended rest setup</h2>
    <div class="sum-grid" id="summary"></div>
  </section>

  <div class="tabs" role="tablist" aria-label="Axis">
    <button class="tab" role="tab" id="tab-h" type="button" data-axis="h"><b>Horizontal</b><span>Left / right</span></button>
    <button class="tab" role="tab" id="tab-v" type="button" data-axis="v"><b>Vertical</b><span>Up / down</span></button>
  </div>

  <div class="layout">
    <div class="col">
      <div class="notice" id="example-note" hidden>Example numbers are loaded so you can see how it works. Edit them or clear them and enter your own groups.</div>
      <div class="col" id="editor"></div>
      <div class="row-actions">
        <button class="primary" id="add-setup" type="button">Add setting</button>
        <button class="ghost" id="clear-all" type="button">Clear</button>
      </div>
    </div>

    <div class="col">
      <section class="panel verdict" id="verdict" aria-live="polite"></section>
      <section class="panel">
        <h2 id="chart-title">Distribution of group sizes</h2>
        <div class="chart" id="chart"></div>
        <div class="legend" id="legend"></div>
        <p class="hint" id="chart-hint"></p>
      </section>
      <section class="panel">
        <h2>ANOVA</h2>
        <div id="anova"></div>
      </section>
      <section class="panel">
        <h2>Statistics per setting</h2>
        <div class="scroll" id="table"></div>
      </section>
      <section class="panel" id="plan-panel">
        <h2 id="plan-title">Plan how many groups to shoot</h2>
        <p class="plan-intro">Power is the chance of spotting a real difference between settings. Tell the planner how scattered your group sizes are and how small a difference matters, and it works out how many groups each setting needs.</p>
        <div class="plan-grid">
          <div class="field"><label for="plan-sigma" id="plan-sigma-l">Scatter of group sizes (SD)</label><input type="number" inputmode="decimal" min="0" step="any" id="plan-sigma" data-field="sigma"></div>
          <div class="field"><label for="plan-delta" id="plan-delta-l">Smallest difference to detect</label><input type="number" inputmode="decimal" min="0" step="any" id="plan-delta" data-field="delta"></div>
          <div class="field"><label for="plan-k">Settings to compare</label><input type="number" inputmode="numeric" min="2" max="20" step="1" id="plan-k" data-field="k"></div>
          <div class="field"><label for="plan-power">Power</label><select id="plan-power" data-field="power"><option value="0.8">80%</option><option value="0.9">90%</option><option value="0.95">95%</option></select></div>
        </div>
        <div class="plan-result" id="plan-out" aria-live="polite"></div>
      </section>
      <section class="panel method">
        <p><b>Turns.</b> Enter each setting as the turns of the adjustment knob away from your starting position, for example a quarter turn down. Write turns as 1/4, 1 1/2 or 0.25, or tap a preset. Zero turns is the starting position itself, which makes a good first setting to shoot.</p>
        <p><b>Groups to enter.</b> Measure each group along the axis you are tuning: the widest horizontal spread when you move the rest left or right, the tallest vertical spread when you move it up or down. Shoot every group at the same distance with the same number of arrows, and change only the rest between settings.</p>
        <p><b>Power.</b> The planner uses the F-test behind the ANOVA, with significance level 0.05. It assumes at least one pair of settings differs by the smallest difference you enter and the others sit in between, which is the hardest case to detect and so gives a safe number. Leave the scatter empty to use the pooled spread of the groups you have entered.</p>
        <p><b>Statistics.</b> Variance and standard deviation use n&minus;1. A one-way ANOVA tests whether the settings share one true average group size. A p-value below 0.05 means at least one setting differs. It assumes the spread is similar across settings, so a setting with far wider scatter than the others can bend the result. When the ANOVA is clear, the best setting is compared with each other setting using Welch t-tests with Holm correction, to show which ones it clearly beats. Each curve is a normal distribution with the mean and standard deviation of that setting&rsquo;s groups. Sizes cannot go below zero, so with only a few groups the curve is a rough picture.</p>
      </section>
    </div>
  </div>
</div>
<script>
// STATS-START
function lgamma(x){var c=[76.18009172947146,-86.50532032941677,24.01409824083091,-1.231739572450155,0.1208650973866179e-2,-0.5395239384953e-5];var y=x,t=x+5.5;t-=(x+0.5)*Math.log(t);var s=1.000000000190015;for(var j=0;j<6;j++){y+=1;s+=c[j]/y}return -t+Math.log(2.5066282746310005*s/x)}
function betacf(a,b,x){var FPMIN=1e-300,qab=a+b,qap=a+1,qam=a-1,c=1,d=1-qab*x/qap;if(Math.abs(d)<FPMIN)d=FPMIN;d=1/d;var h=d;for(var m=1;m<=200;m++){var m2=2*m,aa=m*(b-m)*x/((qam+m2)*(a+m2));d=1+aa*d;if(Math.abs(d)<FPMIN)d=FPMIN;c=1+aa/c;if(Math.abs(c)<FPMIN)c=FPMIN;d=1/d;h*=d*c;aa=-(a+m)*(qab+m)*x/((a+m2)*(qap+m2));d=1+aa*d;if(Math.abs(d)<FPMIN)d=FPMIN;c=1+aa/c;if(Math.abs(c)<FPMIN)c=FPMIN;d=1/d;var del=d*c;h*=del;if(Math.abs(del-1)<3e-12)break}return h}
function ibeta(x,a,b){if(x<=0)return 0;if(x>=1)return 1;var bt=Math.exp(lgamma(a+b)-lgamma(a)-lgamma(b)+a*Math.log(x)+b*Math.log(1-x));if(x<(a+1)/(a+b+2))return bt*betacf(a,b,x)/a;return 1-bt*betacf(b,a,1-x)/b}
function stats(arr){var n=arr.length;if(!n)return{n:0,mean:null,variance:null,sd:null,min:null,max:null};var mean=arr.reduce(function(a,b){return a+b},0)/n;var variance=null,sd=null;if(n>1){variance=arr.reduce(function(a,b){return a+(b-mean)*(b-mean)},0)/(n-1);sd=Math.sqrt(variance)}return{n:n,mean:mean,variance:variance,sd:sd,min:Math.min.apply(null,arr),max:Math.max.apply(null,arr)}}
function welchP(a,b){if(a.n<2||b.n<2)return null;var va=a.variance/a.n,vb=b.variance/b.n,se2=va+vb;if(se2===0)return a.mean===b.mean?1:0;var t=(a.mean-b.mean)/Math.sqrt(se2);var df=se2*se2/(va*va/(a.n-1)+vb*vb/(b.n-1));return ibeta(df/(df+t*t),df/2,0.5)}
function normPdf(x,m,s){var z=(x-m)/s;return Math.exp(-0.5*z*z)/(s*Math.sqrt(2*Math.PI))}
function fPvalue(F,d1,d2){if(!isFinite(F))return 0;if(F<=0)return 1;return ibeta(d2/(d2+d1*F),d2/2,d1/2)}
function anovaOf(arrays){
  arrays=arrays.filter(function(a){return a.length>0});
  var k=arrays.length,N=arrays.reduce(function(s,a){return s+a.length},0);
  if(k<2||N-k<1)return null;
  var all=[].concat.apply([],arrays),M=all.reduce(function(a,b){return a+b},0)/N,ssb=0,ssw=0;
  arrays.forEach(function(a){var m=a.reduce(function(x,y){return x+y},0)/a.length;ssb+=a.length*(m-M)*(m-M);a.forEach(function(x){ssw+=(x-m)*(x-m)})});
  var dfb=k-1,dfw=N-k,msb=ssb/dfb,msw=ssw/dfw,F=msw===0?(msb===0?0:Infinity):msb/msw;
  return{k:k,N:N,ssb:ssb,ssw:ssw,sst:ssb+ssw,dfb:dfb,dfw:dfw,dft:N-1,msb:msb,msw:msw,F:F,p:fPvalue(F,dfb,dfw),eta2:(ssb+ssw)>0?ssb/(ssb+ssw):0};
}
function holm(ps){
  var idx=[],i;for(i=0;i<ps.length;i++)if(ps[i]!==null)idx.push(i);
  idx.sort(function(a,b){return ps[a]-ps[b]});
  var m=idx.length,out=ps.map(function(){return null}),run=0;
  idx.forEach(function(j,r){var adj=Math.min(1,(m-r)*ps[j]);run=Math.max(run,adj);out[j]=run});
  return out;
}
// STATS-END

// POWER-START
var ALPHA = 0.05;
var fcritCache = {};
function fCritUpper(alpha, d1, d2) {
  var key = alpha + '|' + d1 + '|' + d2;
  if (fcritCache[key] !== undefined) return fcritCache[key];
  var lo = 0, hi = 1;
  while (fPvalue(hi, d1, d2) > alpha && hi < 1e7) hi *= 2;
  for (var i = 0; i < 80; i++) { var mid = (lo + hi) / 2; if (fPvalue(mid, d1, d2) > alpha) lo = mid; else hi = mid; }
  return (fcritCache[key] = (lo + hi) / 2);
}
function ncfCdf(x, d1, d2, lam) {
  var u = d1 * x / (d1 * x + d2);
  if (lam <= 0) return ibeta(u, d1 / 2, d2 / 2);
  var h = lam / 2, jmax = Math.min(3000, Math.ceil(h + 10 * Math.sqrt(h) + 30)), sum = 0, lh = Math.log(h);
  for (var j = 0; j <= jmax; j++) {
    var w = Math.exp(-h + j * lh - lgamma(j + 1));
    if (w < 1e-14 && j > h) break;
    sum += w * ibeta(u, d1 / 2 + j, d2 / 2);
  }
  return sum;
}
function powerAnova(f, k, n, alpha) {
  var d1 = k - 1, d2 = k * (n - 1);
  if (n < 2 || d2 < 1) return 0;
  var fc = fCritUpper(alpha, d1, d2);
  return Math.max(0, Math.min(1, 1 - ncfCdf(fc, d1, d2, k * n * f * f)));
}
function neededN(f, k, target, alpha) {
  if (!(f > 0)) return null;
  if (powerAnova(f, k, 2, alpha) >= target) return 2;
  var lo = 2, hi = 4;
  while (powerAnova(f, k, hi, alpha) < target) { lo = hi; hi *= 2; if (hi > 4000) return null; }
  while (hi - lo > 1) { var mid = Math.floor((lo + hi) / 2); if (powerAnova(f, k, mid, alpha) >= target) hi = mid; else lo = mid; }
  return hi;
}
function effectF(delta, sigma, k) { return delta / (sigma * Math.sqrt(2 * k)); }
function defaultPlan() {
  return { h: { sigma: '', delta: '5', k: '', power: '0.8' }, v: { sigma: '', delta: '5', k: '', power: '0.8' } };
}
// POWER-END

// TURNS-START
var GLYPH={'1/8':'⅛','1/4':'¼','3/8':'⅜','1/2':'½','5/8':'⅝','3/4':'¾','7/8':'⅞','1/3':'⅓','2/3':'⅔'};
var UNI={'¼':' 1/4','½':' 1/2','¾':' 3/4','⅛':' 1/8','⅜':' 3/8','⅝':' 5/8','⅞':' 7/8','⅓':' 1/3','⅔':' 2/3'};
function parseTurns(str){
  var s=String(str===undefined||str===null?'':str).replace(/[¼½¾⅛-⅞⅓⅔]/g,function(c){return UNI[c]}).trim().replace(/\s+/g,' ');
  if(!s)return null;
  var m;
  if((m=s.match(/^(\d+) (\d+)\/(\d+)$/))){return +m[3]>0?+m[1]+ +m[2]/+m[3]:null}
  if((m=s.match(/^(\d+)\/(\d+)$/))){return +m[2]>0?+m[1]/+m[2]:null}
  if(/^\d*[.,]?\d+$|^\d+[.,]$/.test(s)){var v=parseFloat(s.replace(',','.'));return isFinite(v)?v:null}
  return null;
}
function fmtTurns(x){
  var whole=Math.floor(x+1e-9),frac=x-whole,ds=[2,3,4,8],i,d,n;
  if(frac<0.005)return String(whole);
  if(frac>0.995)return String(whole+1);
  for(i=0;i<ds.length;i++){d=ds[i];n=Math.round(frac*d);if(n>0&&n<d&&Math.abs(frac*d-n)<0.02){var key=n+'/'+d,g=GLYPH[key];
    if(!g){var cands=['1/2','1/4','3/4','1/8','3/8','5/8','7/8','1/3','2/3'];for(var j=0;j<cands.length;j++){var q=cands[j].split('/');if(Math.abs(q[0]/q[1]-frac)<0.005){g=GLYPH[cands[j]];break}}}
    if(g)return whole>0?whole+g:g}}
  return String(Math.round(x*100)/100);
}
// TURNS-END

var STORE_KEY = 'arrow-rest-tuner-v3';
var AX = {
  h: { name: 'Horizontal', dim: 'width', adv: 'horizontally', sub: 'Left / right', dirs: ['left', 'right'] },
  v: { name: 'Vertical', dim: 'height', adv: 'vertically', sub: 'Up / down', dirs: ['up', 'down'] }
};
var PRESETS = ['1/8', '1/4', '1/2', '3/4', '1', '2'];

function exampleState() {
  return {
    unit: 'mm', axis: 'h', example: true, plan: defaultPlan(),
    axes: {
      h: { nextId: 4, setups: [
        { id: 1, amt: '0', dir: 'left', groups: ['58','63','52','66','60'] },
        { id: 2, amt: '1/4', dir: 'left', groups: ['41','36','48','39','44'] },
        { id: 3, amt: '1/2', dir: 'left', groups: ['47','52','44','55','49'] }
      ] },
      v: { nextId: 4, setups: [
        { id: 1, amt: '0', dir: 'up', groups: ['52','47','58','50','55'] },
        { id: 2, amt: '1/4', dir: 'up', groups: ['38','43','35','40','36'] },
        { id: 3, amt: '1/2', dir: 'up', groups: ['44','41','49','46','43'] }
      ] }
    }
  };
}

var state = exampleState();
try {
  var saved = localStorage.getItem(STORE_KEY);
  if (saved) {
    var p = JSON.parse(saved);
    if (p && p.axes && p.axes.h && p.axes.v && Array.isArray(p.axes.h.setups) && Array.isArray(p.axes.v.setups)) state = p;
  }
} catch (e) {}
if (!state.plan) state.plan = defaultPlan();

function save() { try { localStorage.setItem(STORE_KEY, JSON.stringify(state)); } catch (e) {} }
function esc(s) { return String(s).replace(/[&<>"']/g, function (c) { return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]; }); }
function colorVar(i) { return 'var(--s' + (i % 6) + ')'; }
function cur() { return state.axes[state.axis]; }

function shapeSvg(i, x, y, r, extra) {
  var k = i % 3;
  extra = extra || '';
  if (k === 0) return '<circle cx="' + x + '" cy="' + y + '" r="' + r + '" ' + extra + '/>';
  if (k === 1) return '<rect x="' + (x - r) + '" y="' + (y - r) + '" width="' + (2 * r) + '" height="' + (2 * r) + '" ' + extra + '/>';
  return '<path d="M' + x + ' ' + (y - r * 1.2) + ' L' + (x + r * 1.15) + ' ' + (y + r * 0.85) + ' L' + (x - r * 1.15) + ' ' + (y + r * 0.85) + ' Z" ' + extra + '/>';
}
function markSvg(i) {
  return '<svg width="18" height="18" viewBox="0 0 18 18" aria-hidden="true">' + shapeSvg(i, 9, 9, 6, 'fill="' + colorVar(i) + '"') + '</svg>';
}
function fmt(x, d) {
  if (x === null || x === undefined || !isFinite(x)) return '–';
  return x.toFixed(d === undefined ? 1 : d);
}
function fmtP(p) {
  if (p === null || p === undefined) return '–';
  return p < 0.001 ? '< 0.001' : p.toFixed(3);
}
function labelOf(s, i) {
  var t = parseTurns(s.amt);
  if (t === null) return 'Setting ' + (i + 1);
  if (t === 0) return 'Starting position';
  return fmtTurns(t) + (t <= 1 ? ' turn ' : ' turns ') + s.dir;
}
function nameOf(r) { return r.label; }

function analyze(key) {
  var res = state.axes[key].setups.map(function (s, i) {
    var vals = [];
    s.groups.forEach(function (g) {
      var v = parseFloat(g);
      if (isFinite(v) && v >= 0) vals.push(v);
    });
    return { setup: s, idx: i, label: labelOf(s, i), vals: vals, n: vals.length, st: stats(vals) };
  });
  var live = res.filter(function (r) { return r.n > 0; });
  var ranked = live.slice().sort(function (a, b) {
    if (a.st.mean !== b.st.mean) return a.st.mean - b.st.mean;
    return (a.st.sd === null ? Infinity : a.st.sd) - (b.st.sd === null ? Infinity : b.st.sd);
  });
  var anova = anovaOf(live.map(function (r) { return r.vals; }));
  var pairs = [];
  if (ranked.length >= 2) {
    var w = ranked[0];
    pairs = ranked.slice(1).map(function (o) { return { r: o, diff: o.st.mean - w.st.mean, p: welchP(w.st, o.st) }; });
    var adj = holm(pairs.map(function (x) { return x.p; }));
    pairs.forEach(function (x, i) { x.padj = adj[i]; });
  }
  return { key: key, res: res, live: live, ranked: ranked, anova: anova, pairs: pairs };
}

function anovaChip(a) {
  var an = a.anova;
  if (a.ranked.length < 2) return { cls: 'warn', text: 'Add a second setting to compare.' };
  if (!an) return { cls: 'warn', text: 'ANOVA needs at least 2 groups in one of the settings.' };
  var stat = 'F(' + an.dfb + ', ' + an.dfw + ') = ' + (isFinite(an.F) ? fmt(an.F, 2) : '∞') + ', p ' + (an.p < 0.001 ? '< 0.001' : '= ' + an.p.toFixed(3));
  if (an.p < 0.05) return { cls: 'good', text: 'Settings differ clearly (' + stat + ')' };
  return { cls: 'warn', text: 'Could be chance (' + stat + ')' };
}

/* ---------- Summary of both axes ---------- */
function renderSummary() {
  var u = state.unit;
  document.getElementById('summary').innerHTML = ['h', 'v'].map(function (k) {
    var a = analyze(k), ax = AX[k];
    var head = '<div class="eyebrow">' + ax.name + ' · ' + ax.sub.toLowerCase() + '</div>';
    if (!a.ranked.length) {
      return '<div class="sum-cell">' + head + '<p class="pick muted">No data yet</p><p class="muted">Enter groups on the ' + ax.name + ' tab.</p></div>';
    }
    var w = a.ranked[0], c = anovaChip(a);
    var lead = (a.anova && a.anova.p < 0.05) ? '' : (a.ranked.length > 1 ? 'Leading: ' : '');
    return '<div class="sum-cell">' + head + '<p class="pick">' + lead + esc(nameOf(w)) + '</p>' +
      '<p class="muted">Mean ' + ax.dim + ' <span class="num">' + fmt(w.st.mean) + ' ' + u + '</span>' +
      (w.st.sd !== null ? ', SD <span class="num">' + fmt(w.st.sd) + '</span>' : '') + '</p>' +
      '<span class="chip ' + c.cls + '">' + c.text + '</span></div>';
  }).join('');
}

/* ---------- Entry column ---------- */
function renderEditor() {
  var cu = cur(), ax = AX[state.axis];
  var html = cu.setups.map(function (s, i) {
    var t = parseTurns(s.amt);
    var opts = ax.dirs.map(function (d) { return '<option value="' + d + '"' + (s.dir === d ? ' selected' : '') + '>' + d.charAt(0).toUpperCase() + d.slice(1) + '</option>'; }).join('');
    var chips = PRESETS.map(function (pv) {
      var pt = parseTurns(pv);
      return '<button type="button" data-action="set-amt" data-setup="' + s.id + '" data-val="' + pv + '" aria-pressed="' + (t !== null && Math.abs(t - pt) < 1e-9) + '">' + fmtTurns(pt) + '</button>';
    }).join('');
    var rows = '<span class="hd">#</span><span class="hd">Group ' + ax.dim + ' (' + state.unit + ')</span><span></span>';
    s.groups.forEach(function (g, gi) {
      rows += '<span class="idx">' + (gi + 1) + '</span>' +
        '<input type="number" inputmode="decimal" min="0" step="any" id="' + state.axis + s.id + '-g' + gi + '" data-setup="' + s.id + '" data-group="' + gi + '" data-field="val" value="' + esc(g) + '" aria-label="Group ' + (gi + 1) + ' ' + ax.dim + '">' +
        '<button class="icon" type="button" data-action="del-group" data-setup="' + s.id + '" data-group="' + gi + '" aria-label="Remove group ' + (gi + 1) + '">&times;</button>';
    });
    return '<section class="setup">' +
      '<div class="setup-head"><span class="mark">' + markSvg(i) + '</span>' +
      '<span class="title' + (t === null ? ' bad' : '') + '" id="title-' + s.id + '">' + (t === null ? 'Enter turns like 1/4 or 0.25' : esc(labelOf(s, i))) + '</span>' +
      '<button class="icon" type="button" data-action="del-setup" data-setup="' + s.id + '" aria-label="Remove setting">&times;</button></div>' +
      '<div class="turn-row">' +
        '<div class="field"><label for="' + state.axis + '-amt-' + s.id + '">Turns from start</label>' +
        '<input type="text" inputmode="text" autocomplete="off" id="' + state.axis + '-amt-' + s.id + '" data-setup="' + s.id + '" data-field="amt" value="' + esc(s.amt) + '" placeholder="1/4"></div>' +
        '<div class="field"><label for="' + state.axis + '-dir-' + s.id + '">Direction</label>' +
        '<select id="' + state.axis + '-dir-' + s.id + '" data-setup="' + s.id + '" data-field="dir">' + opts + '</select></div>' +
      '</div>' +
      '<div class="chips" role="group" aria-label="Preset turns">' + chips + '</div>' +
      '<div class="entry">' + rows + '</div>' +
      '<div><button type="button" data-action="add-group" data-setup="' + s.id + '">Add group</button></div>' +
      '</section>';
  }).join('');
  if (!cu.setups.length) html = '<p class="empty">No ' + ax.name.toLowerCase() + ' settings yet. Add one and enter how far you turned the knob.</p>';
  document.getElementById('editor').innerHTML = html;
  document.getElementById('example-note').hidden = !state.example;
  document.getElementById('unit').value = state.unit;
  document.getElementById('clear-all').textContent = 'Clear ' + ax.name.toLowerCase();
  ['h', 'v'].forEach(function (k) {
    document.getElementById('tab-' + k).setAttribute('aria-selected', k === state.axis ? 'true' : 'false');
  });
}

function updateTitle(s) {
  var el = document.getElementById('title-' + s.id);
  if (!el) return;
  var list = cur().setups, i = list.indexOf(s), t = parseTurns(s.amt);
  el.textContent = t === null ? 'Enter turns like 1/4 or 0.25' : labelOf(s, i);
  el.className = 'title' + (t === null ? ' bad' : '');
  var chips = document.querySelectorAll('button[data-action="set-amt"][data-setup="' + s.id + '"]');
  chips.forEach(function (b) { var pt = parseTurns(b.dataset.val); b.setAttribute('aria-pressed', String(t !== null && Math.abs(t - pt) < 1e-9)); });
}

/* ---------- Results for the open axis ---------- */
function renderVerdict(a) {
  var el = document.getElementById('verdict'), ax = AX[state.axis], u = state.unit;
  var eyebrow = '<div class="eyebrow">' + ax.name + ' recommendation</div>';
  if (a.ranked.length < 2) {
    el.innerHTML = eyebrow + '<p class="headline">Enter groups for at least two settings</p><p class="empty">A recommendation needs something to compare. Fill in the ' + ax.dim + ' of each group you shot.</p>';
    return;
  }
  var w = a.ranked[0], an = a.anova, c = anovaChip(a);
  if (!an) {
    el.innerHTML = eyebrow + '<p class="headline">Enter more groups</p><p class="empty">ANOVA needs at least two groups in one of the settings to measure how much groups vary within a setting.</p>';
    return;
  }
  var minN = Math.min.apply(null, a.live.map(function (r) { return r.n; }));
  var small = minN < 3 ? '<p class="empty">At least one setting has fewer than 3 groups, so treat this as a first impression. Five or more per setting is more reliable.</p>' : '';
  var avg = '<p>Average group ' + ax.dim + ' is <b class="num">' + fmt(w.st.mean) + ' ' + u + '</b> for ' + esc(nameOf(w)) + ', against ' +
    a.ranked.slice(1).map(function (r) { return '<b class="num">' + fmt(r.st.mean) + ' ' + u + '</b> for ' + esc(nameOf(r)); }).join(', ') + '.</p>';
  if (an.p < 0.05) {
    var beats = a.pairs.filter(function (x) { return x.padj !== null && x.padj < 0.05; }).map(function (x) { return esc(nameOf(x.r)); });
    var close = a.pairs.filter(function (x) { return !(x.padj !== null && x.padj < 0.05); }).map(function (x) { return esc(nameOf(x.r)); });
    var cmp = '';
    if (beats.length) cmp += '<p class="sigtext">Clearly tighter than: ' + beats.join(', ') + '.</p>';
    if (close.length) cmp += '<p class="muted">Not clearly different from: ' + close.join(', ') + '. Shoot more groups to separate them.</p>';
    el.innerHTML = eyebrow + '<p class="headline">' + esc(nameOf(w)) + ' groups tightest ' + ax.adv + '</p>' + avg +
      '<span class="chip ' + c.cls + '">' + c.text + '</span>' + cmp + small;
  } else {
    el.innerHTML = eyebrow + '<p class="headline">No clear difference between the settings yet</p>' + avg +
      '<span class="chip ' + c.cls + '">' + c.text + '</span>' +
      '<p>' + esc(nameOf(w)) + ' is ahead, but the gaps are within what chance alone could produce. Shoot more groups on each setting before moving the rest.</p>' + small;
  }
}

function renderAnova(a) {
  var el = document.getElementById('anova'), an = a.anova, u = state.unit;
  if (!an) {
    el.innerHTML = '<p class="empty">ANOVA appears once at least two settings have groups and one of them has two or more.</p>';
    return;
  }
  var pcls = an.p < 0.05 ? ' class="sig"' : '';
  var html = '<div class="scroll"><table><thead><tr><th class="l">Source</th><th>Sum of squares</th><th>df</th><th>Mean square</th><th>F</th><th>p</th></tr></thead><tbody>' +
    '<tr><td class="l">Between settings</td><td>' + fmt(an.ssb, 1) + '</td><td>' + an.dfb + '</td><td>' + fmt(an.msb, 1) + '</td><td' + pcls + '>' + (isFinite(an.F) ? fmt(an.F, 2) : '∞') + '</td><td' + pcls + '>' + fmtP(an.p) + '</td></tr>' +
    '<tr><td class="l">Within settings</td><td>' + fmt(an.ssw, 1) + '</td><td>' + an.dfw + '</td><td>' + fmt(an.msw, 1) + '</td><td></td><td></td></tr>' +
    '<tr><td class="l">Total</td><td>' + fmt(an.sst, 1) + '</td><td>' + an.dft + '</td><td></td><td></td><td></td></tr></tbody></table></div>' +
    '<p class="hint' + (an.p < 0.05 ? ' sigtext' : '') + '">' + (an.p < 0.05
      ? 'The rest setting changes group size: it accounts for ' + fmt(an.eta2 * 100, 0) + '% of the variation between groups (η² = ' + fmt(an.eta2, 2) + ').'
      : 'The differences between settings are no larger than the shot-to-shot variation within a setting. The settings explain ' + fmt(an.eta2 * 100, 0) + '% of the variation (η² = ' + fmt(an.eta2, 2) + ').') + '</p>';
  if (a.pairs.length) {
    var w = a.ranked[0];
    html += '<h3>' + esc(nameOf(w)) + ' compared with each other setting</h3><div class="scroll"><table><thead><tr><th class="l">Setting</th><th>Mean larger by (' + u + ')</th><th>Welch p</th><th>Holm-adjusted p</th></tr></thead><tbody>' +
      a.pairs.map(function (x) {
        var sig = x.padj !== null && x.padj < 0.05;
        return '<tr><td class="l"><span class="swatch">' + markSvg(x.r.idx) + '</span>' + esc(nameOf(x.r)) + '</td><td>' + fmt(x.diff) + '</td><td' + (x.p !== null && x.p < 0.05 ? ' class="sig"' : '') + '>' + fmtP(x.p) + '</td><td' + (sig ? ' class="sig"' : '') + '>' + fmtP(x.padj) + '</td></tr>';
      }).join('') + '</tbody></table></div>' +
      '<p class="hint">Adjusted p-values account for comparing several settings at once. Green means a clear difference at the 0.05 level. These comparisons are most meaningful when the ANOVA above is clear.</p>';
  }
  el.innerHTML = html;
}

function renderTable(a) {
  var el = document.getElementById('table'), u = state.unit;
  if (!a.live.length) { el.innerHTML = '<p class="empty">Statistics appear here once you enter a group.</p>'; return; }
  var rankMap = {};
  a.ranked.forEach(function (r, i) { rankMap[r.idx] = i + 1; });
  function minOf(stat) {
    var vals = a.live.map(function (r) { return r.st[stat]; }).filter(function (v) { return v !== null; });
    return vals.length > 1 ? Math.min.apply(null, vals) : null;
  }
  var bestMean = minOf('mean'), bestSd = minOf('sd');
  var body = a.res.map(function (r) {
    var name = '<span class="swatch">' + markSvg(r.idx) + '</span>' + esc(nameOf(r));
    if (r.n === 0) return '<tr><td class="rank l">–</td><td class="l">' + name + '</td><td>0</td><td colspan="5" class="l" style="color:var(--muted)">No groups yet</td></tr>';
    var rank = rankMap[r.idx], st = r.st;
    return '<tr' + (rank === 1 && a.ranked.length > 1 ? ' class="win"' : '') + '>' +
      '<td class="rank l">#' + rank + '</td><td class="l">' + name + '</td><td>' + r.n + '</td>' +
      '<td' + (bestMean !== null && st.mean === bestMean ? ' class="best"' : '') + '>' + fmt(st.mean) + '</td>' +
      '<td>' + fmt(st.variance) + '</td>' +
      '<td' + (bestSd !== null && st.sd === bestSd ? ' class="best"' : '') + '>' + fmt(st.sd) + '</td>' +
      '<td>' + fmt(st.min) + '</td><td>' + fmt(st.max) + '</td></tr>';
  }).join('');
  el.innerHTML = '<table><thead><tr><th class="l">Rank</th><th class="l">Setting</th><th>Groups</th>' +
    '<th>Mean (' + u + ')</th><th>Variance (' + u + '²)</th><th>SD (' + u + ')</th><th>Min</th><th>Max</th></tr></thead><tbody>' + body + '</tbody></table>';
}

function niceStep(range) {
  var raw = range / 5;
  if (!(raw > 0)) return 1;
  var mag = Math.pow(10, Math.floor(Math.log(raw) / Math.LN10)), norm = raw / mag;
  return (norm <= 1 ? 1 : norm <= 2 ? 2 : norm <= 5 ? 5 : 10) * mag;
}

function renderChart(a) {
  var el = document.getElementById('chart'), lg = document.getElementById('legend'), hint = document.getElementById('chart-hint');
  var ax = AX[state.axis], u = state.unit;
  document.getElementById('chart-title').textContent = 'Distribution of group ' + ax.dim + 's';
  if (!a.live.length) {
    el.innerHTML = '<p class="empty">Each setting appears as a bell curve once it has at least two groups.</p>';
    lg.innerHTML = ''; hint.textContent = ''; return;
  }
  var lo = Infinity, hi = -Infinity, pmax = 0;
  a.live.forEach(function (r) {
    r.vals.forEach(function (v) { lo = Math.min(lo, v); hi = Math.max(hi, v); });
    if (r.st.sd > 0) {
      lo = Math.min(lo, r.st.mean - 3.2 * r.st.sd); hi = Math.max(hi, r.st.mean + 3.2 * r.st.sd);
      pmax = Math.max(pmax, normPdf(r.st.mean, r.st.mean, r.st.sd));
    }
  });
  if (!(hi - lo > 0)) { lo = Math.max(0, lo - 1); hi = hi + 1; }
  lo = Math.max(0, lo);
  var step = niceStep(hi - lo), t0 = Math.floor(lo / step) * step, t1 = Math.ceil(hi / step) * step;
  if (pmax === 0) pmax = 1;

  var W = 560, H = 300, ml = 20, mr = 16, mt = 14, mb = 50;
  var pw = W - ml - mr, ph = H - mt - mb, base = H - mb;
  function X(v) { return ml + (v - t0) / (t1 - t0) * pw; }
  function Y(d) { return base - d / pmax * ph * 0.92; }

  var out = '<svg viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="Normal distribution curves of group ' + ax.dim + ' for each setting">';
  for (var t = t0; t <= t1 + step / 2; t += step) {
    var lab = parseFloat(t.toFixed(6));
    out += '<line class="grid" x1="' + X(t) + '" x2="' + X(t) + '" y1="' + mt + '" y2="' + base + '"/>';
    out += '<text x="' + X(t) + '" y="' + (base + 18) + '" text-anchor="middle">' + lab + '</text>';
  }
  out += '<line class="axis" x1="' + ml + '" x2="' + (W - mr) + '" y1="' + base + '" y2="' + base + '"/>';
  out += '<text x="' + (ml + pw / 2) + '" y="' + (H - 8) + '" text-anchor="middle">Group ' + ax.dim + ' (' + u + ')</text>';

  a.live.forEach(function (r) {
    if (!(r.n >= 2 && r.st.sd > 0)) return;
    var m = r.st.mean, s = r.st.sd, col = colorVar(r.idx);
    var xa = Math.max(t0, m - 4 * s), xb = Math.min(t1, m + 4 * s), N = 160, pts = [];
    for (var i = 0; i <= N; i++) { var x = xa + (xb - xa) * i / N; pts.push([X(x), Y(normPdf(x, m, s))]); }
    var line = pts.map(function (p, i) { return (i ? 'L' : 'M') + p[0].toFixed(1) + ' ' + p[1].toFixed(1); }).join(' ');
    out += '<path d="' + line + ' L' + pts[N][0].toFixed(1) + ' ' + base + ' L' + pts[0][0].toFixed(1) + ' ' + base + ' Z" fill="' + col + '" fill-opacity="0.16"/>';
    out += '<path d="' + line + '" fill="none" stroke="' + col + '" stroke-width="2.2"/>';
    out += '<line x1="' + X(m) + '" x2="' + X(m) + '" y1="' + base + '" y2="' + Y(normPdf(m, m, s)) + '" stroke="' + col + '" stroke-width="1.5" stroke-dasharray="4 4" opacity="0.8"/>';
  });
  a.live.forEach(function (r) {
    r.vals.forEach(function (v) {
      out += shapeSvg(r.idx, X(v), base, 4.5, 'fill="' + colorVar(r.idx) + '" stroke="var(--surface)" stroke-width="1.5"');
    });
  });
  out += '</svg>';
  el.innerHTML = out;

  lg.innerHTML = a.live.map(function (r) {
    var note = r.n < 2 ? ' <span class="muted">(1 group, no curve yet)</span>' : (r.st.sd === 0 ? ' <span class="muted">(identical groups, no curve)</span>' : '');
    return '<span>' + markSvg(r.idx) + esc(nameOf(r)) + note + '</span>';
  }).join('');
  hint.textContent = 'Dots are your measured groups. Dashed lines mark each setting’s mean. A curve further left and narrower means smaller, more consistent groups.';
}

function renderPlan(a) {
  var el = document.getElementById('plan-out'), ax = AX[state.axis], u = state.unit, pl = state.plan[state.axis];
  var typedS = parseFloat(String(pl.sigma).replace(',', '.'));
  var dataS = (a.anova && a.anova.msw > 0) ? Math.sqrt(a.anova.msw) : null;
  var fromData = !(isFinite(typedS) && typedS > 0);
  var sigma = fromData ? dataS : typedS;
  var delta = parseFloat(String(pl.delta).replace(',', '.'));
  var kTyped = parseInt(pl.k, 10), kDef = Math.max(2, a.res.length);
  var k = (kTyped >= 2 && kTyped <= 20) ? kTyped : Math.min(20, kDef);
  var target = parseFloat(pl.power) || 0.8;
  document.getElementById('plan-sigma').placeholder = dataS !== null ? fmt(dataS, 1) + ' (data)' : 'e.g. 5';
  document.getElementById('plan-k').placeholder = String(Math.min(20, kDef));
  if (!(sigma > 0)) {
    el.innerHTML = '<p class="empty">Enter the scatter of your group sizes, or enter groups for at least two ' + ax.name.toLowerCase() + ' settings, with two or more groups in one of them, and it is taken from your data.</p>';
    return;
  }
  if (!(delta > 0)) {
    el.innerHTML = '<p class="empty">Enter the smallest difference in group ' + ax.dim + ' that would be worth acting on, for example 5 ' + u + '.</p>';
    return;
  }
  var f = effectF(delta, sigma, k);
  var need = neededN(f, k, target, ALPHA);
  var needShown = need === null ? null : Math.max(3, need);
  var pct = Math.round(target * 100);
  var html = '<div class="eyebrow">Groups needed · ' + ax.name.toLowerCase() + '</div>';
  if (needShown === null) {
    html += '<p class="headline">More than 4000 groups per setting</p><p class="empty">That difference is too small to detect with this amount of scatter. Aim for a larger difference, or reduce the scatter first, for example by measuring individual arrows instead of group widths.</p>';
    el.innerHTML = html; return;
  }
  html += '<p class="headline">About ' + needShown + ' groups per setting</p>' +
    '<p>' + (needShown * k) + ' groups in total across ' + k + ' settings, to have a ' + pct + '% chance of catching a ' + fmt(delta, 1) + ' ' + u + ' difference in group ' + ax.dim + '.</p>';
  if (need < 3) html += '<p class="muted">Two groups would be enough on paper, but shoot at least 3 per setting so the scatter can be estimated.</p>';

  var curN = a.live.length ? Math.min.apply(null, a.live.map(function (r) { return r.n; })) : 0;
  if (curN >= 2) {
    var pNow = powerAnova(f, k, curN, ALPHA);
    html += '<span class="chip ' + (pNow >= target ? 'good' : 'warn') + '">With your current ' + curN + ' groups per setting the chance of catching it is ' + Math.round(pNow * 100) + '%</span>';
  }
  html += '<p class="muted">Based on a scatter (SD) of ' + fmt(sigma, 1) + ' ' + u + (fromData ? ' from your data' : ' as entered') + ', significance level 0.05.</p>';
  if (fromData && a.anova && a.anova.N < 12) html += '<p class="muted">The scatter is estimated from only ' + a.anova.N + ' groups, so treat the number as a rough guide and add a margin.</p>';

  // power curve
  var nmax = Math.min(300, Math.max(10, Math.ceil(needShown * 1.5))), pts = [], n;
  for (n = 2; n <= nmax; n++) pts.push([n, powerAnova(f, k, n, ALPHA)]);
  var W = 560, H = 260, ml = 44, mr = 16, mt = 14, mb = 44, pw = W - ml - mr, ph = H - mt - mb, base = H - mb;
  function X(v) { return ml + (v - 2) / (nmax - 2) * pw; }
  function Y(v) { return base - v * ph; }
  var svg = '<svg viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="Power against number of groups per setting">';
  for (var t = 0; t <= 1.0001; t += 0.2) {
    svg += '<line class="grid" x1="' + ml + '" x2="' + (W - mr) + '" y1="' + Y(t) + '" y2="' + Y(t) + '"/><text x="' + (ml - 8) + '" y="' + (Y(t) + 4) + '" text-anchor="end">' + Math.round(t * 100) + '%</text>';
  }
  var step = niceStep(nmax - 2);
  for (var xt = Math.ceil(2 / step) * step; xt <= nmax + 1e-9; xt += step) {
    svg += '<line class="grid" x1="' + X(xt) + '" x2="' + X(xt) + '" y1="' + mt + '" y2="' + base + '"/><text x="' + X(xt) + '" y="' + (base + 18) + '" text-anchor="middle">' + xt + '</text>';
  }
  svg += '<line class="axis" x1="' + ml + '" x2="' + (W - mr) + '" y1="' + base + '" y2="' + base + '"/>';
  svg += '<text x="' + (ml + pw / 2) + '" y="' + (H - 6) + '" text-anchor="middle">Groups per setting</text>';
  svg += '<line x1="' + ml + '" x2="' + (W - mr) + '" y1="' + Y(target) + '" y2="' + Y(target) + '" stroke="var(--red)" stroke-width="1.5" stroke-dasharray="5 4"/>';
  svg += '<path d="' + pts.map(function (q, i) { return (i ? 'L' : 'M') + X(q[0]).toFixed(1) + ' ' + Y(q[1]).toFixed(1); }).join(' ') + '" fill="none" stroke="var(--accent)" stroke-width="2.4"/>';
  var nx = Math.min(needShown, nmax);
  svg += '<line x1="' + X(nx) + '" x2="' + X(nx) + '" y1="' + Y(target) + '" y2="' + base + '" stroke="var(--red)" stroke-width="1.5" stroke-dasharray="2 3"/>';
  svg += '<circle cx="' + X(nx) + '" cy="' + Y(powerAnova(f, k, nx, ALPHA)) + '" r="5.5" fill="var(--accent)" stroke="var(--surface)" stroke-width="2"/>';
  if (curN >= 2 && curN <= nmax) svg += '<circle cx="' + X(curN) + '" cy="' + Y(powerAnova(f, k, curN, ALPHA)) + '" r="5" fill="var(--surface)" stroke="var(--accent)" stroke-width="2"/>';
  svg += '</svg>';
  html += '<div class="chart">' + svg + '</div><p class="hint">Blue curve: chance of catching the difference. Dashed red line: your ' + pct + '% target.' + (curN >= 2 && curN <= nmax ? ' Hollow dot: where you are now.' : '') + '</p>';

  // table of alternative differences
  var rows = [0.5, 0.75, 1, 1.5, 2].map(function (m) {
    var d = delta * m, nn = neededN(effectF(d, sigma, k), k, target, ALPHA), shown = nn === null ? '> 4000' : String(Math.max(3, nn));
    return '<tr' + (m === 1 ? ' class="win"' : '') + '><td class="l">' + fmt(d, 1) + ' ' + u + (m === 1 ? ' (your choice)' : '') + '</td><td>' + shown + '</td></tr>';
  }).join('');
  html += '<h3 style="margin:6px 0 0;font-size:0.8rem;text-transform:uppercase;letter-spacing:0.06em;color:var(--muted)">Other differences</h3><div class="scroll"><table><thead><tr><th class="l">Smallest difference</th><th>Groups per setting</th></tr></thead><tbody>' + rows + '</tbody></table></div>';
  el.innerHTML = html;
}

function syncPlanInputs() {
  var pl = state.plan[state.axis], ax = AX[state.axis], u = state.unit;
  document.getElementById('plan-sigma').value = pl.sigma;
  document.getElementById('plan-delta').value = pl.delta;
  document.getElementById('plan-k').value = pl.k;
  document.getElementById('plan-power').value = pl.power;
  document.getElementById('plan-sigma-l').textContent = 'Scatter of group ' + ax.dim + 's, SD (' + u + ')';
  document.getElementById('plan-delta-l').textContent = 'Smallest difference to detect (' + u + ')';
  document.getElementById('plan-title').textContent = 'Plan how many groups to shoot · ' + ax.name.toLowerCase();
}

function renderResults() {
  var a = analyze(state.axis);
  renderSummary();
  renderVerdict(a);
  renderChart(a);
  renderAnova(a);
  renderTable(a);
  renderPlan(a);
}
function renderAll() { renderEditor(); syncPlanInputs(); renderResults(); }

/* ---------- Undo / redo ---------- */
// HISTORY-START
var undoStack = [], redoStack = [], lastKey = null, lastTime = 0;
function snap() { return { data: JSON.stringify({ unit: state.unit, example: state.example, axes: state.axes }), axis: state.axis }; }
function restoreSnap(e) {
  var d = JSON.parse(e.data);
  state.unit = d.unit; state.example = d.example; state.axes = d.axes; state.axis = e.axis;
}
function record(key) {
  var now = Date.now();
  if (key && key === lastKey && now - lastTime < 1500) { lastTime = now; return; }
  undoStack.push(snap());
  if (undoStack.length > 100) undoStack.shift();
  redoStack = [];
  lastKey = key || null; lastTime = now;
  updateHistoryButtons();
}
function undo() {
  if (!undoStack.length) return;
  var e = undoStack.pop();
  redoStack.push({ data: snap().data, axis: e.axis });
  restoreSnap(e);
  lastKey = null; save(); renderAll(); updateHistoryButtons();
}
function redo() {
  if (!redoStack.length) return;
  var e = redoStack.pop();
  undoStack.push({ data: snap().data, axis: e.axis });
  restoreSnap(e);
  lastKey = null; save(); renderAll(); updateHistoryButtons();
}
// HISTORY-END
function updateHistoryButtons() {
  document.getElementById('undo').disabled = !undoStack.length;
  document.getElementById('redo').disabled = !redoStack.length;
}
document.getElementById('undo').addEventListener('click', undo);
document.getElementById('redo').addEventListener('click', redo);
document.addEventListener('keydown', function (e) {
  if (!(e.ctrlKey || e.metaKey) || e.altKey) return;
  var tag = e.target && e.target.tagName;
  if (tag === 'INPUT' || tag === 'TEXTAREA' || tag === 'SELECT') return;
  var k = (e.key || '').toLowerCase();
  if (k === 'z' && !e.shiftKey) { e.preventDefault(); undo(); }
  else if ((k === 'z' && e.shiftKey) || k === 'y') { e.preventDefault(); redo(); }
});

/* ---------- Events ---------- */
function findSetup(id) {
  var list = cur().setups;
  for (var i = 0; i < list.length; i++) if (String(list[i].id) === String(id)) return list[i];
  return null;
}
function touched() {
  state.example = false;
  document.getElementById('example-note').hidden = true;
  save();
}

document.getElementById('editor').addEventListener('input', function (e) {
  var t = e.target, s = findSetup(t.dataset.setup);
  if (!s || !t.dataset.field) return;
  var f = t.dataset.field;
  if (f !== 'amt' && f !== 'val') return;
  record(state.axis + ':' + s.id + ':' + f + ':' + (t.dataset.group || ''));
  if (f === 'amt') { s.amt = t.value; updateTitle(s); }
  else s.groups[+t.dataset.group] = t.value;
  touched();
  renderResults();
});

document.getElementById('editor').addEventListener('change', function (e) {
  var t = e.target;
  if (t.dataset.field !== 'dir') return;
  var s = findSetup(t.dataset.setup);
  if (!s) return;
  record(null);
  s.dir = t.value;
  updateTitle(s);
  touched();
  renderResults();
});

document.getElementById('editor').addEventListener('click', function (e) {
  var b = e.target.closest('button[data-action]');
  if (!b) return;
  var s = findSetup(b.dataset.setup);
  if (!s) return;
  var a = b.dataset.action;
  record(null);
  if (a === 'add-group') s.groups.push('');
  else if (a === 'del-group') s.groups.splice(+b.dataset.group, 1);
  else if (a === 'del-setup') cur().setups = cur().setups.filter(function (x) { return x !== s; });
  else if (a === 'set-amt') s.amt = b.dataset.val;
  touched();
  renderAll();
  if (a === 'add-group') {
    var last = document.getElementById(state.axis + s.id + '-g' + (s.groups.length - 1));
    if (last) last.focus();
  }
});

document.getElementById('add-setup').addEventListener('click', function () {
  record(null);
  var cu = cur(), id = cu.nextId++;
  cu.setups.push({ id: id, amt: '1/4', dir: AX[state.axis].dirs[0], groups: ['', '', ''] });
  touched();
  renderAll();
  var n = document.getElementById(state.axis + '-amt-' + id);
  if (n) n.focus();
});

var clearArmed = false, clearTimer = null;
function disarmClear() {
  clearTimeout(clearTimer);
  clearArmed = false;
  document.getElementById('clear-all').textContent = 'Clear ' + AX[state.axis].name.toLowerCase();
}
document.getElementById('clear-all').addEventListener('click', function (e) {
  var btn = e.currentTarget;
  if (!clearArmed) {
    clearArmed = true;
    btn.textContent = 'Click again to clear';
    clearTimer = setTimeout(disarmClear, 3000);
    return;
  }
  disarmClear();
  record(null);
  cur().setups = [];
  touched();
  renderAll();
});

document.querySelectorAll('.tab').forEach(function (b) {
  b.addEventListener('click', function () {
    state.axis = b.dataset.axis;
    disarmClear();
    save();
    renderAll();
  });
});

document.getElementById('plan-panel').addEventListener('input', function (e) {
  var f = e.target.dataset && e.target.dataset.field;
  if (!f) return;
  state.plan[state.axis][f] = e.target.value;
  save();
  renderPlan(analyze(state.axis));
});

document.getElementById('unit').addEventListener('change', function (e) { record(null); state.unit = e.target.value; save(); renderAll(); });

renderAll();

if ('serviceWorker' in navigator && location.protocol !== 'file:') {
  window.addEventListener('load', function () { navigator.serviceWorker.register('sw.js').catch(function () {}); });
}
</script>
</body>
</html>

{
  "id": "./",
  "name": "Arrow Rest Tuner",
  "short_name": "Rest Tuner",
  "description": "Tune a compound bow arrow rest one axis at a time and see which setting groups tightest.",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#FFFFFF",
  "theme_color": "#1F5FD1",
  "lang": "en",
  "icons": [
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-maskable-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ]
}
# Arrow Rest Tuner (installable web app)

Everything is in this folder. There is nothing to build and no external requests: the fonts are included, so it works offline after the first visit.

## Put it online (pick one, all free)

**Netlify Drop (easiest, about 1 minute)**
1. Open https://app.netlify.com/drop
2. Drag this whole folder (the unzipped `arrow-rest-tuner-app` folder) onto the page.
3. Netlify gives you an https link. Open it on your phone.

**GitHub Pages**
1. Create a repository and upload all files in this folder, keeping the `fonts` and `icons` folders.
2. Settings, Pages, deploy from the `main` branch, root folder.
3. Open `https://<your-name>.github.io/<repository>/` on your phone.

**Cloudflare Pages** works the same way: create a project and upload this folder.

It must be served over https (all three do this). Opening `index.html` straight from your computer works as a normal page but cannot be installed.

## Install on the phone

- **iPhone (Safari):** open the link, tap Share, then "Add to Home Screen".
- **Android (Chrome):** open the link, tap the menu (three dots), then "Install app" or "Add to Home screen".

It then opens full screen with its own icon, with no browser bar.

## Good to know

- Entries are saved on the device you enter them on. Phone and computer do not sync, and clearing the browser's site data erases them.
- To publish an update, replace the changed files on your host and raise `VERSION` in `sw.js` (for example `v1` to `v2`). Phones pick up the new version the next time the app is opened after it has been online.
- Fonts: Inter (SIL Open Font License, see `fonts/Inter-LICENSE.txt`).

// Arrow Rest Tuner service worker: caches the app so it opens offline.
// When you change any file, increase VERSION so phones fetch the new copy.
const VERSION = 'v1';
const CACHE = 'arrow-rest-tuner-' + VERSION;
const FILES = [
  './', './index.html', './manifest.webmanifest',
  './icons/icon.svg', './icons/icon-192.png', './icons/icon-512.png',
  './icons/icon-maskable-512.png', './icons/apple-touch-icon.png',
  './fonts/Inter-Regular.woff', './fonts/Inter-Medium.woff', './fonts/Inter-SemiBold.woff',
  './fonts/Inter-Bold.woff', './fonts/InterDisplay-SemiBold.woff', './fonts/InterDisplay-Bold.woff'
];

self.addEventListener('install', (e) => {
  e.waitUntil(caches.open(CACHE).then((c) => c.addAll(FILES)).then(() => self.skipWaiting()));
});

self.addEventListener('activate', (e) => {
  e.waitUntil(
    caches.keys()
      .then((keys) => Promise.all(keys.filter((k) => k !== CACHE).map((k) => caches.delete(k))))
      .then(() => self.clients.claim())
  );
});

// Open instantly from the cache, refresh the cache in the background.
self.addEventListener('fetch', (e) => {
  const req = e.request;
  if (req.method !== 'GET') return;
  const url = new URL(req.url);
  if (url.origin !== location.origin) return;
  e.respondWith((async () => {
    const cache = await caches.open(CACHE);
    const cached = await cache.match(req, { ignoreSearch: true });
    const network = fetch(req).then((res) => {
      if (res && res.ok) cache.put(req, res.clone());
      return res;
    }).catch(() => null);
    if (cached) { e.waitUntil(network); return cached; }
    return (await network) || (await cache.match('./index.html')) || Response.error();
  })());
});
