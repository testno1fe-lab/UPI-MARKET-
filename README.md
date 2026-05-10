<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>UPI Market Share India 2026 — Sovereignty Report</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500;600&family=JetBrains+Mono:wght@400;600&family=Noto+Sans+Devanagari:wght@400;500;600;700&display=swap" rel="stylesheet"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
:root{--saffron:#FF6B00;--saffron-light:#FF9A45;--saffron-dim:rgba(255,107,0,0.12);--green:#138808;--green-light:#2DB52D;--green-dim:rgba(19,136,8,0.12);--bg:#080C14;--card:#111827;--border:rgba(255,255,255,0.07);--text:#E8ECF4;--muted:#8896B0;--white:#ffffff;}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{background:var(--bg);color:var(--text);font-family:'DM Sans',sans-serif;line-height:1.6;overflow-x:hidden;}

/* LANGUAGE SYSTEM */
.hi{display:none;}
body.lang-hi .en{display:none;}
body.lang-hi .hi{display:inline;}
body.lang-hi .hi-block{display:block!important;}
body.lang-hi .en-block{display:none!important;}
.hi-block{display:none;}
body.lang-hi{font-family:'Noto Sans Devanagari',sans-serif;}
body.lang-hi .section-title,body.lang-hi .hero h1,body.lang-hi .scenario-title,body.lang-hi .rec-title,body.lang-hi .own-pct{font-family:'Noto Sans Devanagari',sans-serif;}

/* LANG TOGGLE */
.lang-toggle{display:flex;background:rgba(255,255,255,0.05);border:1px solid var(--border);border-radius:100px;overflow:hidden;}
.lang-btn{padding:6px 18px;font-size:12px;font-weight:600;letter-spacing:0.5px;border:none;cursor:pointer;background:transparent;color:var(--muted);transition:all 0.2s;}
.lang-btn.active{background:var(--saffron);color:#fff;}

/* NOISE */
body::before{content:'';position:fixed;inset:0;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='4'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.025'/%3E%3C/svg%3E");pointer-events:none;z-index:0;opacity:0.5;}

/* NAV */
.nav{position:sticky;top:0;z-index:100;backdrop-filter:blur(24px);background:rgba(8,12,20,0.9);border-bottom:1px solid var(--border);padding:12px 40px;display:flex;justify-content:space-between;align-items:center;gap:16px;}
.nav-brand{font-family:'Playfair Display',serif;font-size:15px;font-weight:700;color:var(--white);display:flex;align-items:center;gap:9px;white-space:nowrap;}
body.lang-hi .nav-brand{font-family:'Noto Sans Devanagari',sans-serif;}
.nav-brand::before{content:'🇮🇳';font-size:17px;}
.nav-right{display:flex;align-items:center;gap:24px;}
.nav-links{display:flex;gap:22px;list-style:none;}
.nav-links a{color:var(--muted);text-decoration:none;font-size:13px;transition:color 0.2s;}
.nav-links a:hover{color:var(--saffron);}
@media(max-width:800px){.nav{padding:12px 18px;}.nav-links{display:none;}}

/* HERO */
.hero{position:relative;min-height:100vh;display:flex;flex-direction:column;justify-content:center;padding:80px 40px 60px;overflow:hidden;}
.hero-bg{position:absolute;inset:0;background:radial-gradient(ellipse 80% 60% at 20% 50%,rgba(255,107,0,0.08) 0%,transparent 60%),radial-gradient(ellipse 60% 80% at 80% 30%,rgba(0,0,128,0.15) 0%,transparent 60%),radial-gradient(ellipse 50% 50% at 60% 80%,rgba(19,136,8,0.06) 0%,transparent 60%);}
.flag-stripe{position:absolute;top:0;left:0;right:0;height:4px;background:linear-gradient(90deg,#FF6B00 33.3%,#fff 33.3% 66.6%,#138808 66.6%);}
.hero-badge{display:inline-flex;align-items:center;gap:8px;background:var(--saffron-dim);border:1px solid rgba(255,107,0,0.3);border-radius:100px;padding:6px 16px;font-size:12px;font-weight:600;color:var(--saffron-light);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:28px;width:fit-content;}
.hero-badge::before{content:'';width:8px;height:8px;background:var(--saffron);border-radius:50%;animation:pulse 2s infinite;}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1);}50%{opacity:0.5;transform:scale(0.8);}}
.hero h1{font-family:'Playfair Display',serif;font-size:clamp(30px,5.5vw,66px);font-weight:900;line-height:1.12;color:var(--white);max-width:820px;margin-bottom:24px;}
.accent-s{color:var(--saffron);}
.accent-g{color:var(--green-light);}
.hero-sub{font-size:15px;color:var(--muted);max-width:540px;margin-bottom:48px;line-height:1.9;}
.hero-stats{display:flex;gap:36px;flex-wrap:wrap;}
.hstat{display:flex;flex-direction:column;gap:4px;}
.hstat-val{font-family:'JetBrains Mono',monospace;font-size:25px;font-weight:600;color:var(--white);}
.hstat-label{font-size:10px;color:var(--muted);text-transform:uppercase;letter-spacing:1px;}
.scroll-hint{position:absolute;bottom:32px;left:50%;transform:translateX(-50%);color:var(--muted);font-size:10px;letter-spacing:2px;text-transform:uppercase;animation:bounce 2s infinite;text-align:center;}
.scroll-hint::after{content:'↓';display:block;font-size:18px;margin-top:4px;}
@keyframes bounce{0%,100%{transform:translateX(-50%) translateY(0);}50%{transform:translateX(-50%) translateY(8px);}}
@media(max-width:700px){.hero{padding:80px 18px 60px;}.hero-stats{gap:20px;}}

/* SECTIONS */
.section{padding:80px 40px;max-width:1280px;margin:0 auto;position:relative;}
.sec-num{font-family:'JetBrains Mono',monospace;font-size:80px;font-weight:700;color:rgba(255,255,255,0.03);position:absolute;top:60px;right:40px;line-height:1;user-select:none;}
.sec-label{font-family:'JetBrains Mono',monospace;font-size:11px;font-weight:600;letter-spacing:3px;text-transform:uppercase;color:var(--saffron);margin-bottom:12px;}
.section-title{font-family:'Playfair Display',serif;font-size:clamp(26px,4vw,46px);font-weight:700;color:var(--white);margin-bottom:16px;line-height:1.2;}
.sec-desc{color:var(--muted);font-size:15px;max-width:620px;margin-bottom:44px;line-height:1.9;}
@media(max-width:700px){.section{padding:60px 18px;}}

/* DIVIDERS */
.divider{height:1px;background:linear-gradient(90deg,transparent,var(--border) 20%,var(--border) 80%,transparent);margin:0 40px;}
.glow-line{height:1px;background:linear-gradient(90deg,transparent 0%,var(--saffron) 50%,transparent 100%);opacity:0.2;}

/* CARDS */
.card{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:28px;position:relative;overflow:hidden;transition:border-color 0.3s,transform 0.3s;}
.card:hover{border-color:rgba(255,107,0,0.3);transform:translateY(-2px);}
.card::before{content:'';position:absolute;inset:0;background:linear-gradient(135deg,rgba(255,255,255,0.02) 0%,transparent 60%);pointer-events:none;}
.chart-title{font-size:14px;font-weight:600;color:var(--text);margin-bottom:5px;}
.chart-sub{font-size:12px;color:var(--muted);margin-bottom:20px;}
.chart-wrap{position:relative;height:270px;}
.chart-wrap-lg{position:relative;height:370px;}

/* GRID */
.g2{display:grid;grid-template-columns:1fr 1fr;gap:24px;}
@media(max-width:900px){.g2{grid-template-columns:1fr;}}

/* BAR */
.bar-item{display:flex;flex-direction:column;gap:6px;margin-bottom:14px;}
.bar-head{display:flex;justify-content:space-between;align-items:center;}
.bar-name{font-size:13px;font-weight:500;color:var(--text);}
.bar-pct{font-family:'JetBrains Mono',monospace;font-size:13px;font-weight:600;}
.bar-track{height:7px;background:rgba(255,255,255,0.05);border-radius:100px;overflow:hidden;}
.bar-fill{height:100%;border-radius:100px;transition:width 1.5s cubic-bezier(0.4,0,0.2,1);}
.ftag{font-size:10px;color:#EF5350;margin-left:6px;}
.itag{font-size:10px;color:#66BB6A;margin-left:6px;}

/* TABLE */
.dtable{width:100%;border-collapse:collapse;font-size:13px;}
.dtable th{text-align:left;padding:11px 13px;font-size:10px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;color:var(--muted);border-bottom:1px solid var(--border);}
.dtable td{padding:12px 13px;border-bottom:1px solid rgba(255,255,255,0.04);color:var(--text);}
.dtable tr:last-child td{border-bottom:none;}
.dtable tr:hover td{background:rgba(255,255,255,0.02);}
.tag{display:inline-block;padding:3px 9px;border-radius:100px;font-size:10px;font-weight:600;}
.tf{background:rgba(239,83,80,0.12);color:#EF5350;border:1px solid rgba(239,83,80,0.25);}
.ti{background:rgba(102,187,106,0.12);color:#66BB6A;border:1px solid rgba(102,187,106,0.25);}
.mono{font-family:'JetBrains Mono',monospace;}

/* OWNERSHIP */
.own-banner{display:grid;grid-template-columns:1fr 1fr;gap:1px;background:var(--border);border-radius:20px;overflow:hidden;margin-bottom:24px;}
.own-side{padding:34px 30px;display:flex;flex-direction:column;gap:13px;}
.own-side.fo{background:linear-gradient(135deg,#1a0a0a,#110d0d);}
.own-side.in{background:linear-gradient(135deg,#0a1a0a,#0d1408);}
.own-type{font-size:10px;font-weight:600;letter-spacing:2px;text-transform:uppercase;}
.fo .own-type{color:#EF5350;}.in .own-type{color:#66BB6A;}
.own-pct{font-family:'Playfair Display',serif;font-size:58px;font-weight:900;line-height:1;}
.fo .own-pct{color:#EF5350;}.in .own-pct{color:#66BB6A;}
.own-desc{font-size:13px;color:#8896B0;line-height:1.65;}
.own-row{display:flex;align-items:center;justify-content:space-between;padding:9px 11px;border-radius:8px;font-size:12px;margin-top:5px;}
.fo .own-row{background:rgba(239,83,80,0.07);}.in .own-row{background:rgba(102,187,106,0.07);}
.own-name{font-weight:600;color:var(--text);}
.own-meta{font-size:10px;color:var(--muted);margin-top:1px;}
.own-share{font-family:'JetBrains Mono',monospace;font-size:13px;font-weight:600;flex-shrink:0;}
.fo .own-share{color:#EF5350;}.in .own-share{color:#66BB6A;}
@media(max-width:700px){.own-banner{grid-template-columns:1fr;}.own-pct{font-size:46px;}.own-side{padding:26px 20px;}}

/* ECON CARDS */
.econ-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-bottom:36px;}
@media(max-width:900px){.econ-grid{grid-template-columns:1fr 1fr;}}
@media(max-width:580px){.econ-grid{grid-template-columns:1fr;}}
.econ-card{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:22px;position:relative;overflow:hidden;transition:transform 0.3s;}
.econ-card:hover{transform:translateY(-3px);}
.econ-card .tline{position:absolute;top:0;left:0;right:0;height:3px;}
.econ-icon{font-size:26px;margin-bottom:11px;}
.econ-label{font-size:10px;font-weight:600;letter-spacing:1.5px;text-transform:uppercase;color:var(--muted);margin-bottom:7px;}
.econ-val{font-family:'Playfair Display',serif;font-size:24px;font-weight:700;color:var(--white);margin-bottom:6px;line-height:1.2;}
body.lang-hi .econ-val{font-family:'Noto Sans Devanagari',sans-serif;font-size:20px;}
.econ-desc{font-size:12px;color:var(--muted);line-height:1.65;}

/* SCENARIO */
.scenario-box{background:linear-gradient(135deg,rgba(19,136,8,0.08),rgba(19,136,8,0.03));border:1px solid rgba(19,136,8,0.2);border-radius:16px;padding:34px;margin-bottom:30px;}
.scenario-title{font-family:'Playfair Display',serif;font-size:22px;font-weight:700;color:var(--white);margin-bottom:13px;}
.scenario-desc{font-size:14px;color:var(--muted);line-height:1.9;margin-bottom:22px;max-width:700px;}
.impact-list{display:grid;grid-template-columns:repeat(2,1fr);gap:13px;}
@media(max-width:600px){.impact-list{grid-template-columns:1fr;}}
.impact-item{display:flex;align-items:flex-start;gap:11px;background:rgba(19,136,8,0.07);border-radius:10px;padding:13px;}
.impact-bullet{width:23px;height:23px;background:var(--green-light);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;color:#000;flex-shrink:0;margin-top:2px;}
.impact-text{font-size:13px;color:var(--text);line-height:1.65;}
.impact-text strong{color:var(--green-light);}

/* BENEFITS */
.benefit-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:18px;}
@media(max-width:700px){.benefit-grid{grid-template-columns:1fr;}}
.benefit-card{background:var(--card);border:1px solid var(--border);border-radius:14px;padding:24px;display:flex;gap:17px;transition:all 0.3s;}
.benefit-card:hover{border-color:rgba(19,136,8,0.35);background:rgba(19,136,8,0.04);}
.b-icon{width:48px;height:48px;border-radius:12px;background:var(--green-dim);display:flex;align-items:center;justify-content:center;font-size:22px;flex-shrink:0;}
.b-content{flex:1;}
.b-title{font-weight:600;font-size:14px;color:var(--white);margin-bottom:7px;}
.b-text{font-size:13px;color:var(--muted);line-height:1.75;}

/* REC BOX */
.rec-box{background:linear-gradient(135deg,rgba(255,107,0,0.08),rgba(255,107,0,0.03));border:1px solid rgba(255,107,0,0.2);border-radius:16px;padding:34px;margin-top:38px;}
.rec-title{font-family:'Playfair Display',serif;font-size:21px;color:var(--saffron-light);margin-bottom:15px;}
.rec-list{list-style:none;display:flex;flex-direction:column;gap:12px;}
.rec-list li{font-size:14px;color:var(--text);padding-left:20px;position:relative;line-height:1.75;}
.rec-list li::before{content:'→';position:absolute;left:0;color:var(--saffron);font-weight:700;}

/* FOOTER */
.footer{padding:44px 40px;border-top:1px solid var(--border);text-align:center;color:var(--muted);font-size:13px;line-height:2;}
.footer strong{color:var(--text);}

.watermark{position:fixed;bottom:16px;right:16px;font-size:10px;color:rgba(255,255,255,0.05);letter-spacing:1px;font-family:'JetBrains Mono',monospace;text-transform:uppercase;pointer-events:none;z-index:999;}
</style>
</head>
<body>
<div class="watermark">Sattvik · UPI 2026</div>

<!-- NAV -->
<nav class="nav">
  <div class="nav-brand">
    <span class="en">UPI Sovereignty Report 2026</span>
    <span class="hi">UPI संप्रभुता रिपोर्ट 2026</span>
  </div>
  <div class="nav-right">
    <ul class="nav-links">
      <li><a href="#s1"><span class="en">Market Share</span><span class="hi">बाज़ार हिस्सा</span></a></li>
      <li><a href="#s2"><span class="en">Ownership</span><span class="hi">स्वामित्व</span></a></li>
      <li><a href="#s3"><span class="en">Economic Impact</span><span class="hi">आर्थिक प्रभाव</span></a></li>
      <li><a href="#s4"><span class="en">Citizen Benefits</span><span class="hi">नागरिक लाभ</span></a></li>
    </ul>
    <div class="lang-toggle">
      <button class="lang-btn active" id="btn-en" onclick="setLang('en')">EN</button>
      <button class="lang-btn" id="btn-hi" onclick="setLang('hi')">हिं</button>
    </div>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-bg"></div><div class="flag-stripe"></div>
  <div class="hero-badge">
    <span class="en">Financial Sovereignty Analysis · May 2026</span>
    <span class="hi">वित्तीय संप्रभुता विश्लेषण · मई 2026</span>
  </div>
  <h1>
    <span class="en">India's UPI Market:<br/><span class="accent-s">Who Really</span> Controls<br/><span class="accent-g">₹299 Lakh Crore?</span></span>
    <span class="hi">भारत का UPI बाज़ार:<br/><span class="accent-s">₹299 लाख करोड़</span> पर<br/><span class="accent-g">असली नियंत्रण किसका?</span></span>
  </h1>
  <p class="hero-sub">
    <span class="en">A data-driven report on UPI app ownership, market concentration, and the economic case for shifting 30% market share from foreign to domestic Indian platforms — and what it means for every Indian.</span>
    <span class="hi">UPI ऐप स्वामित्व और बाज़ार एकाग्रता पर एक डेटा-आधारित रिपोर्ट — विदेशी से घरेलू भारतीय प्लेटफॉर्म की ओर 30% हिस्सेदारी स्थानांतरित करने का आर्थिक तर्क और इसका हर भारतीय के जीवन पर प्रभाव।</span>
  </p>
  <div class="hero-stats">
    <div class="hstat"><span class="hstat-val">₹299.7L Cr</span><span class="hstat-label"><span class="en">Annual UPI Value (2025)</span><span class="hi">वार्षिक UPI मूल्य</span></span></div>
    <div class="hstat"><span class="hstat-val">228.3B</span><span class="hstat-label"><span class="en">Annual Transactions</span><span class="hi">वार्षिक लेनदेन</span></span></div>
    <div class="hstat"><span class="hstat-val">83%</span><span class="hstat-label"><span class="en">Foreign App Control</span><span class="hi">विदेशी ऐप नियंत्रण</span></span></div>
    <div class="hstat"><span class="hstat-val">500M+</span><span class="hstat-label"><span class="en">UPI Users</span><span class="hi">UPI उपयोगकर्ता</span></span></div>
  </div>
  <div class="scroll-hint"><span class="en">Scroll</span><span class="hi">स्क्रॉल करें</span></div>
</section>

<div class="glow-line"></div>

<!-- SECTION 1 -->
<section class="section" id="s1">
  <div class="sec-num">01</div>
  <p class="sec-label"><span class="en">Section 01 — Market Analysis</span><span class="hi">खंड 01 — बाज़ार विश्लेषण</span></p>
  <h2 class="section-title"><span class="en">UPI App Market Share<br/>Landscape 2026</span><span class="hi">UPI ऐप बाज़ार हिस्सेदारी<br/>2026 का परिदृश्य</span></h2>
  <p class="sec-desc"><span class="en">Based on NPCI transaction data (FY2025–26), PhonePe and Google Pay together control over 83% of UPI volume — a duopoly raising critical questions about data sovereignty and profit repatriation.</span><span class="hi">NPCI लेनदेन डेटा (वित्त वर्ष 2025-26) के अनुसार, PhonePe और Google Pay मिलकर 83% से अधिक UPI वॉल्यूम नियंत्रित करते हैं — यह द्विपक्षीय एकाधिकार डेटा संप्रभुता पर गंभीर सवाल उठाता है।</span></p>

  <div class="g2" style="margin-bottom:22px;">
    <div class="card">
      <p class="chart-title"><span class="en">Market Share by Transaction Volume</span><span class="hi">लेनदेन वॉल्यूम द्वारा बाज़ार हिस्सेदारी</span></p>
      <p class="chart-sub"><span class="en">% of total UPI transactions (FY2025-26)</span><span class="hi">कुल UPI लेनदेन का % (वित्त वर्ष 2025-26)</span></p>
      <div class="chart-wrap"><canvas id="cVol"></canvas></div>
    </div>
    <div class="card">
      <p class="chart-title"><span class="en">Market Share by Transaction Value</span><span class="hi">लेनदेन मूल्य द्वारा बाज़ार हिस्सेदारी</span></p>
      <p class="chart-sub"><span class="en">% of ₹299.7 Lakh Crore total UPI value</span><span class="hi">₹299.7 लाख करोड़ कुल UPI मूल्य का %</span></p>
      <div class="chart-wrap"><canvas id="cVal"></canvas></div>
    </div>
  </div>

  <div class="card" style="margin-bottom:22px;">
    <p class="chart-title"><span class="en">App-by-App Breakdown — Volume Share</span><span class="hi">ऐप-दर-ऐप विवरण — वॉल्यूम हिस्सेदारी</span></p>
    <p class="chart-sub"><span class="en">Ranked by transaction volume contribution</span><span class="hi">लेनदेन वॉल्यूम के अनुसार रैंक</span></p>
    <div style="margin-top:8px;">
      <div class="bar-item"><div class="bar-head"><span class="bar-name">📱 PhonePe <span class="ftag"><span class="en">FOREIGN (Walmart ~84%)</span><span class="hi">विदेशी (Walmart ~84%)</span></span></span><span class="bar-pct" style="color:#EF5350;">48.3%</span></div><div class="bar-track"><div class="bar-fill" style="width:48.3%;background:linear-gradient(90deg,#E53935,#EF5350);"></div></div></div>
      <div class="bar-item"><div class="bar-head"><span class="bar-name">🔍 Google Pay <span class="ftag"><span class="en">FOREIGN (Alphabet)</span><span class="hi">विदेशी (Alphabet)</span></span></span><span class="bar-pct" style="color:#EF5350;">34.6%</span></div><div class="bar-track"><div class="bar-fill" style="width:34.6%;background:linear-gradient(90deg,#B71C1C,#E53935);"></div></div></div>
      <div class="bar-item"><div class="bar-head"><span class="bar-name">💙 Paytm <span class="itag"><span class="en">INDIAN MAJORITY</span><span class="hi">भारतीय बहुमत</span></span></span><span class="bar-pct" style="color:#66BB6A;">7.91%</span></div><div class="bar-track"><div class="bar-fill" style="width:7.91%;background:linear-gradient(90deg,#1B5E20,#66BB6A);"></div></div></div>
      <div class="bar-item"><div class="bar-head"><span class="bar-name">🏠 Navi <span class="itag"><span class="en">INDIAN MAJORITY</span><span class="hi">भारतीय बहुमत</span></span></span><span class="bar-pct" style="color:#66BB6A;">1.37%</span></div><div class="bar-track"><div class="bar-fill" style="width:1.37%;background:linear-gradient(90deg,#2E7D32,#4CAF50);"></div></div></div>
      <div class="bar-item"><div class="bar-head"><span class="bar-name">💎 CRED <span class="itag"><span class="en">INDIAN MAJORITY</span><span class="hi">भारतीय बहुमत</span></span></span><span class="bar-pct" style="color:#66BB6A;">0.75%</span></div><div class="bar-track"><div class="bar-fill" style="width:0.75%;background:linear-gradient(90deg,#33691E,#8BC34A);"></div></div></div>
      <div class="bar-item"><div class="bar-head"><span class="bar-name">🏛️ BHIM <span class="itag"><span class="en">GOVT OF INDIA</span><span class="hi">भारत सरकार</span></span></span><span class="bar-pct" style="color:#FBC02D;">0.52%</span></div><div class="bar-track"><div class="bar-fill" style="width:0.52%;background:linear-gradient(90deg,#F57F17,#FBC02D);"></div></div></div>
      <div class="bar-item"><div class="bar-head"><span class="bar-name">🦋 Tata Neu <span class="itag"><span class="en">INDIAN MAJORITY</span><span class="hi">भारतीय बहुमत</span></span></span><span class="bar-pct" style="color:#66BB6A;">0.41%</span></div><div class="bar-track"><div class="bar-fill" style="width:0.41%;background:linear-gradient(90deg,#01579B,#42A5F5);"></div></div></div>
      <div class="bar-item"><div class="bar-head"><span class="bar-name"><span class="en">📦 Others (Amazon Pay, Super.money…)</span><span class="hi">📦 अन्य (Amazon Pay, Super.money…)</span></span><span class="bar-pct" style="color:var(--muted);">6.14%</span></div><div class="bar-track"><div class="bar-fill" style="width:6.14%;background:rgba(255,255,255,0.18);"></div></div></div>
    </div>
  </div>

  <div class="card">
    <p class="chart-title" style="margin-bottom:14px;"><span class="en">Complete App Data Table — FY2025-26</span><span class="hi">सम्पूर्ण ऐप डेटा तालिका — वित्त वर्ष 2025-26</span></p>
    <div style="overflow-x:auto;">
      <table class="dtable">
        <thead><tr>
          <th><span class="en">App</span><span class="hi">ऐप</span></th>
          <th><span class="en">Owner / Country</span><span class="hi">मालिक / देश</span></th>
          <th><span class="en">Ownership</span><span class="hi">स्वामित्व</span></th>
          <th><span class="en">Vol. %</span><span class="hi">वॉल्यूम %</span></th>
          <th><span class="en">Value %</span><span class="hi">मूल्य %</span></th>
          <th><span class="en">Est. Annual Value</span><span class="hi">अनुमानित वार्षिक मूल्य</span></th>
        </tr></thead>
        <tbody>
          <tr><td><strong>PhonePe</strong></td><td><span class="en">Walmart (USA) ~84%</span><span class="hi">Walmart (अमेरिका) ~84%</span></td><td><span class="tag tf"><span class="en">Foreign</span><span class="hi">विदेशी</span></span></td><td class="mono" style="color:#EF5350;">48.3%</td><td class="mono" style="color:#EF5350;">48.6%</td><td class="mono">₹145.6 L Cr</td></tr>
          <tr><td><strong>Google Pay</strong></td><td><span class="en">Alphabet (USA) 100%</span><span class="hi">Alphabet (अमेरिका) 100%</span></td><td><span class="tag tf"><span class="en">Foreign</span><span class="hi">विदेशी</span></span></td><td class="mono" style="color:#EF5350;">34.6%</td><td class="mono" style="color:#EF5350;">35.5%</td><td class="mono">₹106.4 L Cr</td></tr>
          <tr><td><strong>Paytm</strong></td><td><span class="en">One97 Comm. (India)</span><span class="hi">One97 Comm. (भारत)</span></td><td><span class="tag ti"><span class="en">Indian</span><span class="hi">भारतीय</span></span></td><td class="mono" style="color:#66BB6A;">7.91%</td><td class="mono" style="color:#66BB6A;">6.58%</td><td class="mono">₹19.7 L Cr</td></tr>
          <tr><td><strong>Navi</strong></td><td><span class="en">Navi Tech. (India)</span><span class="hi">Navi Tech. (भारत)</span></td><td><span class="tag ti"><span class="en">Indian</span><span class="hi">भारतीय</span></span></td><td class="mono" style="color:#66BB6A;">1.37%</td><td class="mono" style="color:#66BB6A;">1.10%</td><td class="mono">₹3.3 L Cr</td></tr>
          <tr><td><strong>CRED</strong></td><td><span class="en">Dreamplug (India)</span><span class="hi">Dreamplug (भारत)</span></td><td><span class="tag ti"><span class="en">Indian</span><span class="hi">भारतीय</span></span></td><td class="mono" style="color:#66BB6A;">0.75%</td><td class="mono" style="color:#66BB6A;">2.13%</td><td class="mono">₹6.4 L Cr</td></tr>
          <tr><td><strong>BHIM</strong></td><td><span class="en">NPCI / Govt. of India</span><span class="hi">NPCI / भारत सरकार</span></td><td><span class="tag ti"><span class="en">Indian</span><span class="hi">भारतीय</span></span></td><td class="mono" style="color:#FBC02D;">0.52%</td><td class="mono" style="color:#FBC02D;">0.45%</td><td class="mono">₹1.3 L Cr</td></tr>
          <tr><td><strong>Tata Neu</strong></td><td><span class="en">Tata Digital (India)</span><span class="hi">Tata Digital (भारत)</span></td><td><span class="tag ti"><span class="en">Indian</span><span class="hi">भारतीय</span></span></td><td class="mono" style="color:#66BB6A;">0.41%</td><td class="mono" style="color:#66BB6A;">0.38%</td><td class="mono">₹1.1 L Cr</td></tr>
          <tr><td><strong><span class="en">Others</span><span class="hi">अन्य</span></strong></td><td><span class="en">Mixed</span><span class="hi">मिश्रित</span></td><td>—</td><td class="mono">6.14%</td><td class="mono">5.24%</td><td class="mono">₹15.7 L Cr</td></tr>
        </tbody>
      </table>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- SECTION 2 -->
<section class="section" id="s2">
  <div class="sec-num">02</div>
  <p class="sec-label"><span class="en">Section 02 — Ownership Analysis</span><span class="hi">खंड 02 — स्वामित्व विश्लेषण</span></p>
  <h2 class="section-title"><span class="en">Foreign vs. Indian Ownership:<br/>The Digital Divide</span><span class="hi">विदेशी बनाम भारतीय स्वामित्व:<br/>डिजिटल विभाजन</span></h2>
  <p class="sec-desc"><span class="en">Despite UPI being an <em>Indian government infrastructure</em>, 83% of transaction volume flows through apps ultimately controlled and profited by foreign corporations.</span><span class="hi">UPI एक <em>भारत सरकार का बुनियादी ढांचा</em> होने के बावजूद, 83% लेनदेन उन ऐप्स से गुज़रता है जिन पर विदेशी कंपनियों का नियंत्रण और लाभ है।</span></p>

  <div class="own-banner">
    <div class="own-side fo">
      <div style="font-size:30px;">🇺🇸</div>
      <div class="own-type"><span class="en">Foreign Majority Owned</span><span class="hi">विदेशी बहुमत स्वामित्व</span></div>
      <div class="own-pct">83%</div>
      <p class="own-desc"><span class="en">Primarily Walmart (USA) via PhonePe and Alphabet/Google (USA) via Google Pay. Profits and user data analytics serve foreign parent companies.</span><span class="hi">मुख्यतः Walmart (USA) PhonePe के ज़रिए और Alphabet (USA) Google Pay के ज़रिए। लाभ और डेटा विश्लेषण अंततः विदेशी कंपनियों की सेवा करते हैं।</span></p>
      <div>
        <div class="own-row"><div><div class="own-name">📱 PhonePe</div><div class="own-meta"><span class="en">Walmart Inc. ~84% · Flipkart origin</span><span class="hi">Walmart Inc. ~84% · Flipkart मूल</span></div></div><div class="own-share">48.3%</div></div>
        <div class="own-row"><div><div class="own-name">🔍 Google Pay</div><div class="own-meta"><span class="en">Alphabet Inc. 100% · Mountain View, CA</span><span class="hi">Alphabet Inc. 100% · कैलिफोर्निया, USA</span></div></div><div class="own-share">34.6%</div></div>
      </div>
    </div>
    <div class="own-side in">
      <div style="font-size:30px;">🇮🇳</div>
      <div class="own-type"><span class="en">Indian Majority Owned</span><span class="hi">भारतीय बहुमत स्वामित्व</span></div>
      <div class="own-pct">17%</div>
      <p class="own-desc"><span class="en">Indian companies on Indian infrastructure. Profits recirculate within India. Data governed by Indian law, serving Indian interests.</span><span class="hi">भारतीय बुनियादी ढांचे पर भारतीय कंपनियां। लाभ भारत में ही पुनः प्रसारित। डेटा भारतीय कानून द्वारा शासित।</span></p>
      <div>
        <div class="own-row"><div><div class="own-name">💙 Paytm</div><div class="own-meta"><span class="en">One97 Communications · Noida, UP</span><span class="hi">One97 Communications · नोएडा, UP</span></div></div><div class="own-share">7.91%</div></div>
        <div class="own-row"><div><div class="own-name">🏠 Navi</div><div class="own-meta"><span class="en">Navi Technologies · Bengaluru</span><span class="hi">Navi Technologies · बेंगलूरु</span></div></div><div class="own-share">1.37%</div></div>
        <div class="own-row"><div><div class="own-name">💎 CRED</div><div class="own-meta"><span class="en">Dreamplug Technologies · Bengaluru</span><span class="hi">Dreamplug Technologies · बेंगलूरु</span></div></div><div class="own-share">0.75%</div></div>
        <div class="own-row"><div><div class="own-name">🏛️ BHIM</div><div class="own-meta"><span class="en">NPCI / Government of India</span><span class="hi">NPCI / भारत सरकार</span></div></div><div class="own-share">0.52%</div></div>
        <div class="own-row"><div><div class="own-name">🦋 Tata Neu</div><div class="own-meta"><span class="en">Tata Digital Ltd. · Mumbai</span><span class="hi">Tata Digital Ltd. · मुंबई</span></div></div><div class="own-share">0.41%</div></div>
      </div>
    </div>
  </div>

  <div class="g2">
    <div class="card"><p class="chart-title"><span class="en">Foreign vs Indian — Volume Control</span><span class="hi">विदेशी बनाम भारतीय — वॉल्यूम नियंत्रण</span></p><p class="chart-sub"><span class="en">Current UPI ownership by transaction count</span><span class="hi">लेनदेन संख्या के अनुसार वर्तमान UPI स्वामित्व</span></p><div class="chart-wrap"><canvas id="cOwn"></canvas></div></div>
    <div class="card"><p class="chart-title"><span class="en">What 30% Shift Would Look Like</span><span class="hi">30% बदलाव का परिदृश्य</span></p><p class="chart-sub"><span class="en">Target: Indian apps capturing 47% of volume</span><span class="hi">लक्ष्य: भारतीय ऐप्स 47% वॉल्यूम हासिल करें</span></p><div class="chart-wrap"><canvas id="cShift"></canvas></div></div>
  </div>
</section>

<div class="divider"></div>

<!-- SECTION 3 -->
<section class="section" id="s3">
  <div class="sec-num">03</div>
  <p class="sec-label"><span class="en">Section 03 — Economic Impact</span><span class="hi">खंड 03 — आर्थिक प्रभाव</span></p>
  <h2 class="section-title"><span class="en">The Economic Case for a<br/>30% Domestic Shift</span><span class="hi">30% घरेलू बदलाव का<br/>आर्थिक तर्क</span></h2>
  <p class="sec-desc"><span class="en">If Indian-majority UPI apps gain 30% more share from foreign players, the macroeconomic impact would be transformative across multiple dimensions.</span><span class="hi">यदि भारतीय बहुमत UPI ऐप्स 30% अधिक हिस्सेदारी हासिल करें, तो व्यापक आर्थिक प्रभाव कई आयामों में परिवर्तनकारी होगा।</span></p>

  <div class="scenario-box">
    <h3 class="scenario-title"><span class="en">📊 The 30% Shift Scenario</span><span class="hi">📊 30% बदलाव का परिदृश्य</span></h3>
    <p class="scenario-desc">
      <span class="en"><strong style="color:var(--white);">Current:</strong> Foreign apps control 83% of UPI volume (≈ ₹248.7 L Cr annual value)<br/><strong style="color:var(--green-light);">Target:</strong> Indian apps gain 30 points → Foreign drops to 53%, Indian rises to 47%<br/><strong style="color:var(--saffron);">Value Redirected:</strong> ₹89.9 L Cr (~$1.08 Trillion) shifts to domestic platforms</span>
      <span class="hi"><strong style="color:var(--white);">वर्तमान:</strong> विदेशी ऐप्स UPI वॉल्यूम का 83% नियंत्रित करते हैं (≈ ₹248.7 लाख करोड़)<br/><strong style="color:var(--green-light);">लक्ष्य:</strong> भारतीय ऐप्स 30 अंक हासिल करें → विदेशी 53%, भारतीय 47% तक बढ़े<br/><strong style="color:var(--saffron);">पुनर्निर्देशित मूल्य:</strong> ₹89.9 लाख करोड़ (~$1.08 ट्रिलियन) घरेलू प्लेटफॉर्म को</span>
    </p>
    <div class="impact-list">
      <div class="impact-item"><div class="impact-bullet">₹</div><div class="impact-text"><span class="en"><strong>~₹89.9 L Crore</strong> in annual transaction value flows through Indian platforms — generating Indian tax, jobs, and data governance.</span><span class="hi"><strong>~₹89.9 लाख करोड़</strong> वार्षिक लेनदेन भारतीय प्लेटफॉर्म से गुज़रेगा — भारतीय कर, नौकरियां और डेटा नियंत्रण।</span></div></div>
      <div class="impact-item"><div class="impact-bullet">🏦</div><div class="impact-text"><span class="en"><strong>Platform revenue retained:</strong> At 0.1% monetization, ₹8,990 Crore in Indian company revenue — creating thousands of high-skill jobs.</span><span class="hi"><strong>प्लेटफॉर्म राजस्व प्रतिधारण:</strong> 0.1% मुद्रीकरण पर ₹8,990 करोड़ भारतीय कंपनी आय — हज़ारों उच्च-कौशल नौकरियां।</span></div></div>
      <div class="impact-item"><div class="impact-bullet">📡</div><div class="impact-text"><span class="en"><strong>Data sovereignty:</strong> 500M+ user financial profiles governed by Indian law, not US CLOUD Act or foreign jurisdiction.</span><span class="hi"><strong>डेटा संप्रभुता:</strong> 50 करोड़+ उपयोगकर्ताओं के वित्तीय प्रोफाइल भारतीय कानून से शासित, अमेरिकी CLOUD Act से नहीं।</span></div></div>
      <div class="impact-item"><div class="impact-bullet">🌱</div><div class="impact-text"><span class="en"><strong>Startup ecosystem boost:</strong> Revenue staying in India funds R&D, product development, and local fintech innovation.</span><span class="hi"><strong>स्टार्टअप पारिस्थितिकी:</strong> भारत में रहने वाला राजस्व R&D, उत्पाद विकास और स्थानीय फिनटेक नवाचार को वित्त देता है।</span></div></div>
      <div class="impact-item"><div class="impact-bullet">💼</div><div class="impact-text"><span class="en"><strong>30,000–50,000 direct tech jobs</strong> as Indian fintech companies scale engineering, product, and ops teams.</span><span class="hi"><strong>30,000–50,000 प्रत्यक्ष तकनीकी नौकरियां</strong> जब भारतीय फिनटेक कंपनियां टीमें बढ़ाएंगी।</span></div></div>
      <div class="impact-item"><div class="impact-bullet">🏛️</div><div class="impact-text"><span class="en"><strong>Tax revenue gains:</strong> ₹2,500–4,000 Crore additional annual GST + corporate tax as Indian profits stay onshore.</span><span class="hi"><strong>कर राजस्व लाभ:</strong> भारतीय लाभ देश में रहने से ₹2,500–4,000 करोड़ अतिरिक्त वार्षिक GST + कॉर्पोरेट कर।</span></div></div>
    </div>
  </div>

  <div class="econ-grid">
    <div class="econ-card"><div class="tline" style="background:linear-gradient(90deg,#FF6B00,#FF9A45);"></div><div class="econ-icon">💰</div><div class="econ-label"><span class="en">Profit Retention</span><span class="hi">लाभ प्रतिधारण</span></div><div class="econ-val">₹8,990 Cr</div><div class="econ-desc"><span class="en">Annual platform revenue retained within India instead of being repatriated to US parent companies.</span><span class="hi">वार्षिक प्लेटफॉर्म राजस्व अमेरिकी मूल कंपनियों को भेजने की बजाय भारत में रहेगा।</span></div></div>
    <div class="econ-card"><div class="tline" style="background:linear-gradient(90deg,#138808,#2DB52D);"></div><div class="econ-icon">🔐</div><div class="econ-label"><span class="en">Data Sovereignty</span><span class="hi">डेटा संप्रभुता</span></div><div class="econ-val"><span class="en">500M Users</span><span class="hi">50 करोड़ यूज़र</span></div><div class="econ-desc"><span class="en">Financial behavioral data governed by India's DPDP Act — not US CLOUD Act or foreign jurisdiction.</span><span class="hi">वित्तीय डेटा भारत के DPDP अधिनियम से शासित — अमेरिकी CLOUD Act नहीं।</span></div></div>
    <div class="econ-card"><div class="tline" style="background:linear-gradient(90deg,#F4C430,#FFD700);"></div><div class="econ-icon">👨‍💻</div><div class="econ-label"><span class="en">Job Creation</span><span class="hi">रोजगार सृजन</span></div><div class="econ-val">50,000+</div><div class="econ-desc"><span class="en">High-skill tech, product, and engineering jobs as Indian fintech scales to serve the user base.</span><span class="hi">उच्च-कौशल तकनीकी, उत्पाद और इंजीनियरिंग नौकरियां भारतीय फिनटेक के विस्तार से।</span></div></div>
    <div class="econ-card"><div class="tline" style="background:linear-gradient(90deg,#00D4FF,#0099CC);"></div><div class="econ-icon">🏛️</div><div class="econ-label"><span class="en">Tax Revenue Gain</span><span class="hi">कर राजस्व लाभ</span></div><div class="econ-val">₹3,500 Cr</div><div class="econ-desc"><span class="en">Additional annual corporate tax + GST revenue to Government of India from growing domestic companies.</span><span class="hi">बढ़ती घरेलू कंपनियों से सरकार को अतिरिक्त वार्षिक कॉर्पोरेट कर + GST।</span></div></div>
    <div class="econ-card"><div class="tline" style="background:linear-gradient(90deg,#9C27B0,#CE93D8);"></div><div class="econ-icon">🚀</div><div class="econ-label"><span class="en">R&D Investment</span><span class="hi">अनुसंधान एवं विकास</span></div><div class="econ-val"><span class="en">3–5x Growth</span><span class="hi">3–5 गुना वृद्धि</span></div><div class="econ-desc"><span class="en">Fintech R&D multiplies as companies reinvest profits — building AI/ML, cybersecurity, and payment innovation hubs.</span><span class="hi">फिनटेक R&D कई गुना बढ़ेगा — AI/ML, साइबर सुरक्षा और नवाचार केंद्र बनेंगे।</span></div></div>
    <div class="econ-card"><div class="tline" style="background:linear-gradient(90deg,#FF5722,#FF8A65);"></div><div class="econ-icon">🌍</div><div class="econ-label"><span class="en">Global Fintech Power</span><span class="hi">वैश्विक फिनटेक शक्ति</span></div><div class="econ-val"><span class="en">Export Ready</span><span class="hi">निर्यात-तैयार</span></div><div class="econ-desc"><span class="en">Stronger Indian brands can export UPI-based infrastructure to 27+ countries where UPI is already accepted.</span><span class="hi">मज़बूत भारतीय ब्रांड 27+ देशों में UPI-आधारित ढांचा निर्यात कर सकते हैं।</span></div></div>
  </div>

  <div class="card">
    <p class="chart-title"><span class="en">Before vs After: 30% Market Share Shift</span><span class="hi">पहले बनाम बाद: 30% बाज़ार हिस्सेदारी बदलाव</span></p>
    <p class="chart-sub"><span class="en">Comparative UPI volume distribution — Current vs. Target Domestic Scenario</span><span class="hi">तुलनात्मक UPI वॉल्यूम वितरण — वर्तमान बनाम घरेलू लक्ष्य परिदृश्य</span></p>
    <div class="chart-wrap-lg"><canvas id="cComp"></canvas></div>
  </div>
</section>

<div class="divider"></div>

<!-- SECTION 4 -->
<section class="section" id="s4">
  <div class="sec-num">04</div>
  <p class="sec-label"><span class="en">Section 04 — Citizen Benefits</span><span class="hi">खंड 04 — नागरिक लाभ</span></p>
  <h2 class="section-title"><span class="en">What Every Indian Gains<br/>from Digital Sovereignty</span><span class="hi">डिजिटल संप्रभुता से<br/>हर भारतीय को क्या मिलेगा</span></h2>
  <p class="sec-desc"><span class="en">The shift to Indian-majority UPI apps isn't just economic theory — it translates into concrete improvements in the daily life of every Indian citizen.</span><span class="hi">भारतीय बहुमत UPI ऐप्स की ओर बदलाव सिर्फ आर्थिक सिद्धांत नहीं है — यह हर भारतीय के दैनिक जीवन में ठोस सुधारों में तब्दील होता है।</span></p>

  <div class="benefit-grid">
    <div class="benefit-card"><div class="b-icon">🔐</div><div class="b-content"><div class="b-title"><span class="en">Your Financial Data Stays in India</span><span class="hi">आपका वित्तीय डेटा भारत में रहेगा</span></div><div class="b-text"><span class="en">Currently 83% of UPI transaction data flows through US-headquartered companies, potentially accessible to foreign governments under US law (CLOUD Act). With Indian apps, your data is governed by India's DPDP Act — Indian courts, Indian rules, Indian protection.</span><span class="hi">वर्तमान में 83% UPI डेटा अमेरिकी कंपनियों से गुज़रता है, जो US CLOUD Act के तहत विदेशी सरकारों को उपलब्ध हो सकता है। भारतीय ऐप्स से आपका डेटा भारत के DPDP अधिनियम से पूर्णतः शासित होगा।</span></div></div></div>
    <div class="benefit-card"><div class="b-icon">💼</div><div class="b-content"><div class="b-title"><span class="en">More Jobs for Indian Youth</span><span class="hi">भारतीय युवाओं के लिए अधिक रोज़गार</span></div><div class="b-text"><span class="en">Every rupee staying with an Indian fintech company funds hiring of Indian engineers, designers, and data scientists. Growing domestic platforms create 50,000+ high-paying tech jobs in Bengaluru, Hyderabad, Mumbai, and Pune directly benefiting India's youth.</span><span class="hi">हर रुपया जो भारतीय फिनटेक के पास रहता है, वह भारतीय इंजीनियरों और डेटा वैज्ञानिकों को नौकरी देता है। बेंगलूरु, हैदराबाद, मुंबई और पुणे में 50,000+ उच्च-वेतन तकनीकी नौकरियां बनेंगी।</span></div></div></div>
    <div class="benefit-card"><div class="b-icon">🏥</div><div class="b-content"><div class="b-title"><span class="en">Better Public Services via Tax Revenue</span><span class="hi">कर राजस्व से बेहतर सार्वजनिक सेवाएं</span></div><div class="b-text"><span class="en">Indian companies pay GST and corporate tax within India. An estimated ₹3,500 Crore in additional annual tax from a 30% domestic shift can directly fund public hospitals, rural schools, and infrastructure. Foreign repatriated profits lose this tax capacity.</span><span class="hi">भारतीय कंपनियां भारत में GST और कॉर्पोरेट कर देती हैं। 30% घरेलू बदलाव से ₹3,500 करोड़ अतिरिक्त कर सीधे सरकारी अस्पतालों और ग्रामीण विद्यालयों को वित्त दे सकता है।</span></div></div></div>
    <div class="benefit-card"><div class="b-icon">📱</div><div class="b-content"><div class="b-title"><span class="en">India-Specific Features & Innovation</span><span class="hi">भारत-केंद्रित सुविधाएं और नवाचार</span></div><div class="b-text"><span class="en">Indian companies build for Indian users. Paytm's kirana QR model, Navi's embedded lending for the underbanked, CRED's credit bill payments, Tata Neu's loyalty integration — built by Indians who understand India. Foreign companies optimize globally, not locally.</span><span class="hi">भारतीय कंपनियां भारतीयों के लिए बनाती हैं। Paytm का किराना QR मॉडल, Navi का अनबैंक्ड के लिए ऋण, CRED के क्रेडिट बिल — ये सब उन भारतीयों ने बनाए जो भारत को समझते हैं।</span></div></div></div>
    <div class="benefit-card"><div class="b-icon">🌾</div><div class="b-content"><div class="b-title"><span class="en">Financial Inclusion for Rural India</span><span class="hi">ग्रामीण भारत का वित्तीय समावेशन</span></div><div class="b-text"><span class="en">Indian apps have stronger incentives to reach Tier 3, 4 and rural India — the next 300 million users. BHIM operates in 20 Indian languages. Paytm has 36M+ kirana partnerships. Domestic apps serve Bharat, not just metros.</span><span class="hi">भारतीय ऐप्स Tier 3, 4 और ग्रामीण भारत तक पहुंचने के लिए प्रेरित हैं — अगले 30 करोड़ उपयोगकर्ता वहीं हैं। BHIM 20 भारतीय भाषाओं में। Paytm के 3.6 करोड़+ किराना साझेदार। घरेलू ऐप्स भारत सेवा करते हैं।</span></div></div></div>
    <div class="benefit-card"><div class="b-icon">🛡️</div><div class="b-content"><div class="b-title"><span class="en">Reduced Geopolitical Risk</span><span class="hi">भू-राजनीतिक जोखिम में कमी</span></div><div class="b-text"><span class="en">Foreign-controlled payment infrastructure leaves India vulnerable to geopolitical pressure — sanctions or app bans by foreign governments could disrupt the payment system of 1.4 billion people. Indian ownership of UPI apps is a national security matter.</span><span class="hi">विदेशी-नियंत्रित भुगतान ढांचा भारत को भू-राजनीतिक दबाव के प्रति संवेदनशील बनाता है — विदेशी सरकारों के प्रतिबंध 1.4 अरब लोगों की भुगतान प्रणाली को बाधित कर सकते हैं।</span></div></div></div>
    <div class="benefit-card"><div class="b-icon">🏆</div><div class="b-content"><div class="b-title"><span class="en">Stronger Indian Brand on the World Stage</span><span class="hi">विश्व मंच पर मज़बूत भारतीय ब्रांड</span></div><div class="b-text"><span class="en">Strong Indian fintechs can export UPI solutions globally — as NPCI is doing in UAE, Singapore, France. A truly Indian fintech champion could become what Alipay is for China, serving the world with Indian values and technology.</span><span class="hi">मज़बूत भारतीय फिनटेक UPI समाधान विश्व स्तर पर निर्यात कर सकते हैं — जैसा NPCI UAE, सिंगापुर, फ्रांस में कर रहा है। एक सच्चा भारतीय फिनटेक चैंपियन Alipay जैसा बन सकता है।</span></div></div></div>
    <div class="benefit-card"><div class="b-icon">📊</div><div class="b-content"><div class="b-title"><span class="en">Fairer Credit Access for Common People</span><span class="hi">आम लोगों के लिए निष्पक्ष ऋण पहुंच</span></div><div class="b-text"><span class="en">Navi and Paytm use UPI transaction data to offer embedded micro-credit to first-time borrowers — building credit histories for the unbanked. When this financial intelligence stays Indian, lending decisions align with India's inclusion goals.</span><span class="hi">Navi और Paytm UPI डेटा से पहली बार उधार लेने वालों को माइक्रो-क्रेडिट देते हैं। यह वित्तीय बुद्धिमत्ता भारतीय रहने पर ऋण निर्णय भारत के समावेशन लक्ष्यों से जुड़े रहते हैं।</span></div></div></div>
  </div>

  <div class="rec-box">
    <h3 class="rec-title"><span class="en">⚡ Policy Recommendations to Accelerate the Shift</span><span class="hi">⚡ बदलाव को तेज़ करने के लिए नीति सिफारिशें</span></h3>
    <ul class="rec-list">
      <li><strong><span class="en">Enforce NPCI's 30% Market Cap:</span><span class="hi">NPCI की 30% बाज़ार सीमा लागू करें:</span></strong> <span class="en">The rule exists — firm enforcement would redistribute market share to Indian competitors within 18–24 months.</span><span class="hi">नियम पहले से मौजूद है — सख्त प्रवर्तन 18-24 महीनों में हिस्सेदारी भारतीय प्रतिस्पर्धियों को देगा।</span></li>
      <li><strong><span class="en">Government Salaries via BHIM:</span><span class="hi">BHIM के ज़रिए सरकारी वेतन:</span></strong> <span class="en">Mandate all central and state government salary payments via BHIM or Indian-majority UPI apps — instant 12–15% volume shift.</span><span class="hi">सभी केंद्र और राज्य सरकार वेतन BHIM या भारतीय UPI ऐप्स से अनिवार्य करें — तत्काल 12-15% वॉल्यूम बदलाव।</span></li>
      <li><strong><span class="en">Data Localization:</span><span class="hi">डेटा स्थानीयकरण:</span></strong> <span class="en">All UPI transaction data must be stored on servers physically in India — non-negotiable for a ₹299 lakh crore scale platform.</span><span class="hi">सभी UPI डेटा को भारत में स्थित सर्वर पर संग्रहीत करना अनिवार्य करें।</span></li>
      <li><strong><span class="en">Indian Fintech Fund (₹5,000 Crore):</span><span class="hi">भारतीय फिनटेक फंड (₹5,000 करोड़):</span></strong> <span class="en">Government-backed venture fund to build Indian UPI-native fintech platforms competitive with PhonePe and Google Pay.</span><span class="hi">PhonePe और Google Pay से प्रतिस्पर्धी भारतीय UPI-नेटिव प्लेटफॉर्म बनाने के लिए सरकारी उद्यम निधि।</span></li>
      <li><strong><span class="en">Merchant Incentives for Indian Apps:</span><span class="hi">भारतीय ऐप्स के लिए व्यापारी प्रोत्साहन:</span></strong> <span class="en">GST rebates or lower MDR rates for merchants using Indian-majority UPI apps — creating merchant-driven demand shift.</span><span class="hi">भारतीय UPI ऐप्स से भुगतान लेने वाले व्यापारियों को GST छूट या कम MDR — व्यापारी-प्रेरित मांग बदलाव।</span></li>
      <li><strong><span class="en">Digital Atmanirbharta Campaign:</span><span class="hi">डिजिटल आत्मनिर्भरता अभियान:</span></strong> <span class="en">"Use Indian apps" campaign linking to Atmanirbhar Bharat — just as "Make in India" shifted manufacturing sentiment, a digital equivalent can shift app adoption.</span><span class="hi">"भारतीय ऐप उपयोग करें" अभियान आत्मनिर्भर भारत से जोड़कर — जैसे "मेक इन इंडिया" ने विनिर्माण बदला, वैसे डिजिटल समकक्ष ऐप अपनाने को बदल सकता है।</span></li>
    </ul>
  </div>
</section>

<div class="glow-line"></div>

<!-- FOOTER -->
<footer class="footer">
  <p style="font-family:'Playfair Display',serif;font-size:19px;color:var(--white);margin-bottom:12px;">
    <span class="en">🇮🇳 Digital India, Owned by Indians</span>
    <span class="hi">🇮🇳 डिजिटल भारत, भारतीयों का</span>
  </p>
  <p><span class="en">Data: <strong>NPCI Reports FY2025-26</strong> · <strong>Visual Nerd UPI 2026</strong> · <strong>CoinLaw Statistics</strong> · <strong>OxygenWallet Jan 2026</strong></span><span class="hi">डेटा: <strong>NPCI रिपोर्ट FY2025-26</strong> · <strong>Visual Nerd UPI 2026</strong> · <strong>CoinLaw आंकड़े</strong> · <strong>OxygenWallet जनवरी 2026</strong></span></p>
  <p style="margin-top:8px;"><span class="en">Annual UPI Value: <strong>₹299.7 Lakh Crore</strong> · Transactions: <strong>228.3 Billion</strong> · Users: <strong>500M+</strong></span><span class="hi">वार्षिक UPI मूल्य: <strong>₹299.7 लाख करोड़</strong> · लेनदेन: <strong>228.3 अरब</strong> · उपयोगकर्ता: <strong>50 करोड़+</strong></span></p>
  <p style="margin-top:14px;font-size:11px;color:rgba(255,255,255,0.18);"><span class="en">Educational and analytical purposes only. Based on publicly available NPCI data and third-party analysis FY2025-26.</span><span class="hi">केवल शैक्षिक और विश्लेषणात्मक उद्देश्यों के लिए। सार्वजनिक NPCI डेटा पर आधारित।</span></p>
</footer>

<script>
/* ── LANGUAGE SYSTEM ── */
function setLang(lang){
  if(lang==='hi'){
    document.body.classList.add('lang-hi');
    document.documentElement.lang='hi';
    document.getElementById('btn-en').classList.remove('active');
    document.getElementById('btn-hi').classList.add('active');
  } else {
    document.body.classList.remove('lang-hi');
    document.documentElement.lang='en';
    document.getElementById('btn-en').classList.add('active');
    document.getElementById('btn-hi').classList.remove('active');
  }
  try{ localStorage.setItem('upi-lang', lang); }catch(e){}
  updateChartLabels(lang);
}
try{ const sl=localStorage.getItem('upi-lang'); if(sl==='hi') setLang('hi'); }catch(e){}

/* ── CHARTS ── */
Chart.defaults.color='#8896B0';
Chart.defaults.font.family="'DM Sans', sans-serif";

const CLRS=['#E53935','#B71C1C','#43A047','#2E7D32','#66BB6A','#FBC02D','#42A5F5','rgba(255,255,255,0.12)'];
const L={
  apps:{en:['PhonePe','Google Pay','Paytm','Navi','CRED','BHIM','Tata Neu','Others'],hi:['PhonePe','Google Pay','Paytm','Navi','CRED','BHIM','Tata Neu','अन्य']},
  own:{en:['Foreign Majority (PhonePe+GPay)','Indian Majority Apps'],hi:['विदेशी बहुमत (PhonePe+GPay)','भारतीय बहुमत ऐप्स']},
  tgt:{en:['Foreign Majority (Reduced)','Indian Majority (Target)'],hi:['विदेशी बहुमत (घटा)','भारतीय बहुमत (लक्ष्य)']},
  bar:{en:['Current Share (%)','Target after 30% Shift (%)'],hi:['वर्तमान हिस्सेदारी (%)','30% बदलाव के बाद लक्ष्य (%)']},
  bApps:{en:['PhonePe','Google Pay','Paytm','Navi','CRED','BHIM','Tata Neu','Ind. Others'],hi:['PhonePe','Google Pay','Paytm','Navi','CRED','BHIM','Tata Neu','भारतीय अन्य']}
};

const dOpts=(pos)=>({responsive:true,maintainAspectRatio:false,cutout:'64%',plugins:{legend:{position:pos,labels:{boxWidth:10,boxHeight:10,padding:10,font:{size:11}}},tooltip:{callbacks:{label:ctx=>` ${ctx.label}: ${ctx.parsed}%`}}}});

const cVol=new Chart(document.getElementById('cVol'),{type:'doughnut',data:{labels:L.apps.en,datasets:[{data:[48.3,34.6,7.91,1.37,0.75,0.52,0.41,6.14],backgroundColor:CLRS,borderWidth:2,borderColor:'#111827',hoverOffset:10}]},options:dOpts('right')});
const cVal=new Chart(document.getElementById('cVal'),{type:'doughnut',data:{labels:['PhonePe','Google Pay','Paytm','CRED','Navi','BHIM','Tata Neu','Others'],datasets:[{data:[48.6,35.5,6.58,2.13,1.1,0.45,0.38,5.26],backgroundColor:['#E53935','#B71C1C','#43A047','#66BB6A','#2E7D32','#FBC02D','#42A5F5','rgba(255,255,255,0.12)'],borderWidth:2,borderColor:'#111827',hoverOffset:10}]},options:dOpts('right')});
const cOwn=new Chart(document.getElementById('cOwn'),{type:'doughnut',data:{labels:L.own.en,datasets:[{data:[82.9,17.1],backgroundColor:['#E53935','#43A047'],borderWidth:3,borderColor:'#111827',hoverOffset:12}]},options:dOpts('bottom')});
const cShift=new Chart(document.getElementById('cShift'),{type:'doughnut',data:{labels:L.tgt.en,datasets:[{data:[52.9,47.1],backgroundColor:['#E53935','#43A047'],borderWidth:3,borderColor:'#111827',hoverOffset:12}]},options:dOpts('bottom')});

const cComp=new Chart(document.getElementById('cComp'),{type:'bar',data:{labels:L.bApps.en,datasets:[
  {label:L.bar.en[0],data:[48.3,34.6,7.91,1.37,0.75,0.52,0.41,6.14],backgroundColor:'rgba(229,57,53,0.75)',borderColor:'#E53935',borderWidth:1,borderRadius:4},
  {label:L.bar.en[1],data:[33.0,19.9,18.0,6.0,5.0,5.0,4.0,9.1],backgroundColor:'rgba(67,160,71,0.75)',borderColor:'#43A047',borderWidth:1,borderRadius:4}
]},options:{responsive:true,maintainAspectRatio:false,plugins:{legend:{position:'top',labels:{boxWidth:12,padding:18,font:{size:12}}},tooltip:{callbacks:{label:ctx=>` ${ctx.dataset.label}: ${ctx.parsed.y}%`}}},scales:{x:{grid:{color:'rgba(255,255,255,0.04)'},ticks:{font:{size:11}}},y:{grid:{color:'rgba(255,255,255,0.04)'},ticks:{font:{size:11},callback:v=>v+'%'},max:55}}}});

function updateChartLabels(lang){
  const l=lang==='hi'?'hi':'en';
  const f=lang==='hi'?"'Noto Sans Devanagari',sans-serif":"'DM Sans',sans-serif";
  Chart.defaults.font.family=f;
  cVol.data.labels=L.apps[l]; cVol.update();
  cOwn.data.labels=L.own[l]; cOwn.update();
  cShift.data.labels=L.tgt[l]; cShift.update();
  cComp.data.labels=L.bApps[l];
  cComp.data.datasets[0].label=L.bar[l][0];
  cComp.data.datasets[1].label=L.bar[l][1];
  cComp.update();
}

/* ── BAR ANIMATION ── */
document.querySelectorAll('.bar-fill').forEach(b=>{
  const t=b.style.width; b.style.width='0%';
  const obs=new IntersectionObserver(e=>{if(e[0].isIntersecting){setTimeout(()=>{b.style.width=t;},200);obs.disconnect();}},{threshold:0.3});
  obs.observe(b);
});
</script>
</body>
</html>
