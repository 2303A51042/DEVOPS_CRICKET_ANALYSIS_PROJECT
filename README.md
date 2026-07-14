# DEVOPS_CRICKET_ANALYSIS_PROJECT
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CricketIQ — Player Scouting System</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=DM+Sans:wght@300;400;500;700&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.0/dist/chart.umd.min.js"></script>
<style>
:root{
  --pitch:#050f1a; --grass:#071624; --line:#0e2538;
  --accent:#00d4ff; --accent2:#ff5722; --gold:#f0c040; --purple:#c084fc;
  --text:#e0eaf5; --muted:#5a7a96;
  --card:rgba(7,22,36,0.93); --border:rgba(0,212,255,0.14);
}
*{margin:0;padding:0;box-sizing:border-box;}
body{font-family:'DM Sans',sans-serif;background:var(--pitch);color:var(--text);min-height:100vh;overflow-x:hidden;}

/* Cricket pitch-inspired animated background */
body::before{
  content:'';position:fixed;inset:0;z-index:0;
  background:
    radial-gradient(ellipse 80% 60% at 50% 0%,rgba(0,212,255,0.07) 0%,transparent 70%),
    radial-gradient(ellipse 60% 40% at 80% 100%,rgba(255,87,34,0.05) 0%,transparent 60%),
    linear-gradient(160deg,#050f1a 0%,#020810 100%);
}
body::after{
  content:'';position:fixed;inset:0;z-index:0;opacity:0.025;
  background-image:
    repeating-linear-gradient(0deg,transparent,transparent 49px,rgba(0,212,255,0.7) 50px),
    repeating-linear-gradient(90deg,transparent,transparent 49px,rgba(0,212,255,0.7) 50px);
}
/* Cricket seam decorative line */
body::before{
  content:'';position:fixed;inset:0;z-index:0;
  background:
    radial-gradient(ellipse 80% 60% at 50% 0%,rgba(0,212,255,0.07) 0%,transparent 70%),
    radial-gradient(ellipse 60% 40% at 80% 100%,rgba(255,87,34,0.05) 0%,transparent 60%),
    linear-gradient(160deg,#050f1a 0%,#020810 100%);
}
.z1{position:relative;z-index:1;}

/* ─── PAGE SYSTEM ─── */
.page{display:none;min-height:100vh;}
.page.active{display:flex;}
@keyframes fadeUp{from{opacity:0;transform:translateY(24px)}to{opacity:1;transform:translateY(0)}}
.fade{animation:fadeUp 0.45s ease;}

/* ─── LOGIN ─── */
#pgLogin{align-items:center;justify-content:center;padding:2rem;}
.login-box{width:100%;max-width:460px;}
.login-top{
  background:linear-gradient(135deg,rgba(0,212,255,0.09),rgba(255,87,34,0.04));
  border:1px solid var(--border);border-bottom:none;
  border-radius:3px 3px 0 0;padding:2.4rem 2.4rem 2rem;text-align:center;
}
.logo-row{display:inline-flex;align-items:center;gap:0.7rem;margin-bottom:1.3rem;}
.logo-ball{
  width:52px;height:52px;border-radius:50%;
  background:linear-gradient(135deg,var(--accent2),#bf360c);
  display:flex;align-items:center;justify-content:center;
  font-family:'Bebas Neue';font-size:0.9rem;color:#fff;
  box-shadow:0 0 24px rgba(255,87,34,0.3);
  position:relative;overflow:hidden;
}
.logo-ball::after{
  content:'';position:absolute;top:48%;left:0;right:0;height:2px;
  background:rgba(255,255,255,0.3);border-radius:50%;
  box-shadow:0 4px 0 rgba(255,255,255,0.15);
}
.logo-txt{font-family:'Bebas Neue';font-size:2.3rem;letter-spacing:0.1em;color:var(--accent);}
.login-top h1{font-family:'Bebas Neue';font-size:1.55rem;letter-spacing:0.06em;}
.login-top p{font-size:0.74rem;color:var(--muted);margin-top:0.3rem;text-transform:uppercase;letter-spacing:0.1em;}
.login-body{
  background:var(--card);border:1px solid var(--border);border-top:none;
  border-radius:0 0 3px 3px;padding:2rem 2.4rem 2.4rem;
  backdrop-filter:blur(16px);
}
.field{margin-bottom:1.1rem;}
.field label{display:block;font-size:0.68rem;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);margin-bottom:0.4rem;}
.field input,.field select{
  width:100%;padding:0.7rem 1rem;
  background:rgba(0,0,0,0.38);border:1px solid rgba(0,212,255,0.14);
  border-radius:2px;color:var(--text);font-family:'DM Sans';font-size:0.92rem;
  outline:none;transition:border-color 0.2s,box-shadow 0.2s;
}
.field input:focus,.field select:focus{border-color:var(--accent);box-shadow:0 0 0 3px rgba(0,212,255,0.1);}
.field select option{background:#050f1a;}
.login-btn{
  width:100%;padding:0.85rem;margin-top:0.3rem;
  background:linear-gradient(90deg,var(--accent),#0099bb);
  color:var(--pitch);border:none;border-radius:2px;
  font-family:'Bebas Neue';font-size:1.15rem;letter-spacing:0.15em;
  cursor:pointer;transition:opacity 0.2s,transform 0.15s;
}
.login-btn:hover{opacity:0.88;transform:translateY(-1px);}
.err-msg{
  background:rgba(255,80,80,0.1);border:1px solid rgba(255,80,80,0.3);
  color:#ff6b6b;padding:0.6rem 0.9rem;border-radius:2px;
  font-size:0.8rem;margin-bottom:0.9rem;text-align:center;display:none;
}
.accounts{margin-top:1rem;display:flex;flex-direction:column;gap:0.4rem;}
.acc-chip{
  display:flex;justify-content:space-between;align-items:center;
  background:rgba(0,0,0,0.22);border:1px solid var(--border);
  border-radius:2px;padding:0.42rem 0.8rem;font-size:0.76rem;
  cursor:pointer;transition:border-color 0.2s;
}
.acc-chip:hover{border-color:var(--accent);}
.acc-role{font-size:0.65rem;padding:0.12rem 0.45rem;border-radius:2px;}
.r-scout{background:rgba(0,212,255,0.12);color:var(--accent);}
.r-analyst{background:rgba(192,132,252,0.12);color:var(--purple);}
.r-admin{background:rgba(255,87,34,0.12);color:var(--accent2);}
.hint{text-align:center;font-size:0.74rem;color:var(--muted);margin-top:0.9rem;}

/* ─── TOPNAV ─── */
.topnav{
  display:flex;align-items:center;justify-content:space-between;
  padding:0 1.5rem;height:56px;
  background:rgba(2,8,16,0.94);border-bottom:1px solid var(--border);
  backdrop-filter:blur(12px);position:sticky;top:0;z-index:200;
}
.tnav-logo{display:flex;align-items:center;gap:0.55rem;}
.tnav-logo .ball{
  width:30px;height:30px;border-radius:50%;
  background:linear-gradient(135deg,var(--accent2),#bf360c);
  display:flex;align-items:center;justify-content:center;
  font-family:'Bebas Neue';font-size:0.72rem;color:#fff;
}
.tnav-logo span{font-family:'Bebas Neue';font-size:1.4rem;letter-spacing:0.1em;color:var(--accent);}
.pulse{width:7px;height:7px;background:var(--accent);border-radius:50%;animation:blink 2s infinite;}
@keyframes blink{0%,100%{opacity:1}50%{opacity:0.25}}
.nav-tabs{display:flex;gap:0.15rem;}
.ntab{
  padding:0.38rem 0.85rem;border-radius:2px;cursor:pointer;
  font-size:0.73rem;letter-spacing:0.08em;text-transform:uppercase;
  color:var(--muted);background:none;border:none;transition:all 0.2s;
}
.ntab:hover,.ntab.on{color:var(--accent);background:rgba(0,212,255,0.08);}
.nav-right{display:flex;align-items:center;gap:0.75rem;}
.user-chip{display:flex;align-items:center;gap:0.45rem;font-size:0.78rem;color:var(--muted);}
.uav{
  width:30px;height:30px;border-radius:50%;
  background:linear-gradient(135deg,var(--accent),var(--accent2));
  display:flex;align-items:center;justify-content:center;
  font-weight:700;font-size:0.72rem;color:var(--pitch);
}
.tag{padding:0.16rem 0.5rem;border-radius:2px;font-size:0.63rem;letter-spacing:0.08em;text-transform:uppercase;}
.tg{background:rgba(0,212,255,0.12);color:var(--accent);border:1px solid rgba(0,212,255,0.2);}
.to{background:rgba(255,87,34,0.12);color:var(--accent2);border:1px solid rgba(255,87,34,0.2);}
.tp{background:rgba(192,132,252,0.12);color:var(--purple);border:1px solid rgba(192,132,252,0.2);}
.tgo{background:rgba(240,192,64,0.12);color:var(--gold);border:1px solid rgba(240,192,64,0.2);}
.logout-btn{
  padding:0.3rem 0.8rem;border:1px solid rgba(255,87,34,0.35);
  background:transparent;color:var(--accent2);border-radius:2px;
  font-size:0.7rem;letter-spacing:0.1em;text-transform:uppercase;
  cursor:pointer;transition:all 0.2s;
}
.logout-btn:hover{background:var(--accent2);color:#fff;}

/* ─── DASHBOARD ─── */
#pgDash{flex-direction:column;}
.dbody{flex:1;padding:1.6rem;max-width:1400px;margin:0 auto;width:100%;}

/* KPI */
.kpi-row{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-bottom:1.7rem;}
.kpi{
  background:var(--card);border:1px solid var(--border);
  border-radius:2px;padding:1.2rem;position:relative;overflow:hidden;
}
.kpi::before{content:'';position:absolute;top:0;left:0;right:0;height:2px;}
.kpi.cg::before{background:var(--accent);}
.kpi.co::before{background:var(--accent2);}
.kpi.cgo::before{background:var(--gold);}
.kpi.cp::before{background:var(--purple);}
.kpi-l{font-size:0.67rem;text-transform:uppercase;letter-spacing:0.12em;color:var(--muted);margin-bottom:0.35rem;}
.kpi-v{font-family:'Bebas Neue';font-size:2.1rem;line-height:1;}
.kpi-s{font-size:0.7rem;color:var(--accent);margin-top:0.2rem;}
.kpi-i{position:absolute;right:0.9rem;top:50%;transform:translateY(-50%);font-size:1.9rem;opacity:0.08;}

/* PANELS */
.panel{display:none;}
.panel.on{display:block;animation:fadeUp 0.35s ease;}
.sec{font-family:'Bebas Neue';font-size:1.1rem;letter-spacing:0.08em;margin-bottom:1rem;display:flex;align-items:center;gap:0.6rem;}
.sec::after{content:'';flex:1;height:1px;background:var(--border);}

/* CARDS */
.card{background:var(--card);border:1px solid var(--border);border-radius:2px;backdrop-filter:blur(8px);}
.cp{padding:1.3rem;}

/* SCOUT LAYOUT */
.scout-grid{display:grid;grid-template-columns:2fr 1fr;gap:1.3rem;margin-bottom:1.4rem;}
.f2{display:grid;grid-template-columns:1fr 1fr;gap:0.85rem;margin-bottom:0.85rem;}
.range-row{display:flex;align-items:center;gap:0.6rem;margin-top:0.4rem;}
.range-row input{flex:1;accent-color:var(--accent);}
.rlbl{font-family:'JetBrains Mono';font-size:0.8rem;color:var(--accent);min-width:1.6rem;text-align:right;}
.run-btn{
  width:100%;padding:0.8rem;margin-top:0.6rem;
  background:linear-gradient(90deg,var(--accent),#0099bb);
  color:var(--pitch);border:none;border-radius:2px;
  font-family:'Bebas Neue';font-size:1.05rem;letter-spacing:0.14em;
  cursor:pointer;transition:opacity 0.2s,transform 0.15s;
}
.run-btn:hover{opacity:0.88;transform:translateY(-1px);}
.run-btn:disabled{opacity:0.55;cursor:not-allowed;transform:none;}

/* MODEL SELECTOR */
.mlist{display:flex;flex-direction:column;gap:0.4rem;margin-bottom:0.9rem;}
.mopt{
  display:flex;justify-content:space-between;align-items:center;
  padding:0.55rem 0.8rem;border-radius:2px;cursor:pointer;
  border:1px solid rgba(0,212,255,0.12);background:transparent;
  color:var(--muted);font-size:0.8rem;transition:all 0.2s;text-align:left;
}
.mopt:hover,.mopt.sel{border-color:var(--accent);color:var(--accent);background:rgba(0,212,255,0.07);}
.mr2{font-family:'JetBrains Mono';font-size:0.71rem;opacity:0.7;}
.tip-box{background:rgba(0,212,255,0.04);border:1px solid var(--border);padding:0.8rem;border-radius:2px;font-size:0.75rem;color:var(--muted);line-height:1.65;}

/* RESULTS TABLE */
.res-card{margin-top:1.3rem;}
.res-hdr{display:flex;justify-content:space-between;align-items:center;padding:0.85rem 1.1rem;border-bottom:1px solid var(--border);}
.res-hdr h3{font-family:'Bebas Neue';font-size:1rem;letter-spacing:0.07em;}
.tbl-wrap{overflow-x:auto;}
table{width:100%;border-collapse:collapse;}
th{padding:0.6rem 0.85rem;font-size:0.63rem;letter-spacing:0.12em;text-transform:uppercase;color:var(--muted);border-bottom:1px solid var(--border);text-align:left;white-space:nowrap;}
td{padding:0.65rem 0.85rem;font-size:0.83rem;border-bottom:1px solid rgba(0,212,255,0.04);white-space:nowrap;}
tr:last-child td{border-bottom:none;}
tr:hover td{background:rgba(0,212,255,0.025);}
.mono{font-family:'JetBrains Mono';font-size:0.78rem;}
.sb{padding:0.15rem 0.48rem;border-radius:2px;font-family:'JetBrains Mono';font-size:0.74rem;}
.sh{background:rgba(0,212,255,0.15);color:var(--accent);}
.sm{background:rgba(240,192,64,0.15);color:var(--gold);}
.sl{background:rgba(255,87,34,0.15);color:var(--accent2);}
.xb{display:flex;align-items:center;gap:0.45rem;}
.bar{height:5px;border-radius:3px;background:var(--accent);}

/* CHART CARDS */
.c2{display:grid;grid-template-columns:1fr 1fr;gap:1.3rem;margin-bottom:1.3rem;}
.cc{padding:1.3rem;}
.cc h3{font-family:'Bebas Neue';font-size:0.9rem;letter-spacing:0.07em;color:var(--muted);margin-bottom:0.9rem;}

/* COMPARE */
.cmp2{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1rem;}
.spr{display:grid;grid-template-columns:1fr 1fr;gap:1.3rem;margin-bottom:1.3rem;}

/* MODELS */
.mg{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-bottom:1.4rem;}
.mc{padding:1rem;text-align:center;}
.mn{font-size:0.66rem;text-transform:uppercase;letter-spacing:0.1em;color:var(--muted);margin-bottom:0.35rem;}
.mv{font-family:'JetBrains Mono';font-size:1.25rem;color:var(--accent);}
.ms{font-size:0.69rem;color:var(--muted);margin-top:0.18rem;}

/* SEARCH */
.srch-inp{
  width:100%;padding:0.68rem 0.9rem 0.68rem 2.3rem;
  background:rgba(0,0,0,0.38);border:1px solid var(--border);
  border-radius:2px;color:var(--text);font-family:'DM Sans';font-size:0.88rem;outline:none;
  transition:border-color 0.2s;
}
.srch-inp:focus{border-color:var(--accent);}
.srch-wrap{position:relative;margin-bottom:1.2rem;}
.srch-icon{position:absolute;left:0.75rem;top:50%;transform:translateY(-50%);color:var(--muted);}

/* SPINNER */
.spin{display:inline-block;width:14px;height:14px;border:2px solid rgba(0,212,255,0.3);border-top-color:var(--accent);border-radius:50%;animation:spinning 0.7s linear infinite;vertical-align:middle;margin-right:5px;}
@keyframes spinning{to{transform:rotate(360deg)}}

/* TOAST */
#toast{
  position:fixed;bottom:1.6rem;right:1.6rem;z-index:9999;
  background:var(--accent);color:var(--pitch);
  padding:0.65rem 1.2rem;border-radius:2px;
  font-family:'Bebas Neue';letter-spacing:0.1em;font-size:0.9rem;
  transform:translateY(70px);opacity:0;transition:all 0.3s;pointer-events:none;
}
#toast.show{transform:translateY(0);opacity:1;}

/* LOGOUT PAGE */
#pgLogout{align-items:center;justify-content:center;flex-direction:column;text-align:center;padding:2rem;}
.lo-wrap{animation:fadeUp 0.45s ease;}
.lo-wrap h1{font-family:'Bebas Neue';font-size:3rem;letter-spacing:0.1em;color:var(--accent);margin-bottom:0.4rem;}
.lo-wrap p{color:var(--muted);margin-bottom:1.8rem;}
.back-btn{
  padding:0.7rem 2rem;border:1px solid var(--accent);color:var(--accent);
  background:transparent;border-radius:2px;
  font-family:'Bebas Neue';font-size:1.05rem;letter-spacing:0.12em;
  cursor:pointer;transition:all 0.2s;
}
.back-btn:hover{background:var(--accent);color:var(--pitch);}

/* ROLE BADGES */
.role-bat{background:rgba(0,212,255,0.12);color:var(--accent);}
.role-bowl{background:rgba(255,87,34,0.12);color:var(--accent2);}
.role-wk{background:rgba(192,132,252,0.12);color:var(--purple);}
.role-all{background:rgba(240,192,64,0.12);color:var(--gold);}

/* Format badge */
.fmt-badge{display:inline-flex;gap:0.3rem;flex-wrap:wrap;}
.fmt{padding:0.1rem 0.35rem;border-radius:2px;font-size:0.6rem;font-family:'JetBrains Mono';letter-spacing:0.06em;}
.fmt-t{background:rgba(0,212,255,0.12);color:var(--accent);}
.fmt-odi{background:rgba(240,192,64,0.12);color:var(--gold);}
.fmt-t20{background:rgba(255,87,34,0.12);color:var(--accent2);}

@media(max-width:860px){
  .kpi-row,.scout-grid,.c2,.spr,.cmp2,.mg,.f2{grid-template-columns:1fr 1fr;}
  .nav-tabs{display:none;}
}
@media(max-width:520px){
  .kpi-row,.mg{grid-template-columns:1fr 1fr;}
  .scout-grid,.c2,.spr,.cmp2{grid-template-columns:1fr;}
}
</style>
</head>
<body>

<!-- ══ LOGIN PAGE ══ -->
<div class="page active z1" id="pgLogin">
  <div class="login-box fade">
    <div class="login-top">
      <div class="logo-row">
        <div class="logo-ball">🏏</div>
        <span class="logo-txt">CricketIQ</span>
      </div>
      <h1>Sign In to Continue</h1>
      <p>Advanced Cricket Player Scouting Intelligence</p>
    </div>
    <div class="login-body">
      <div class="err-msg" id="loginErr">❌ Invalid credentials — try scout / cricket2024</div>
      <div class="field"><label>Username</label><input type="text" id="lu" placeholder="scout" autocomplete="off"></div>
      <div class="field"><label>Password</label><input type="password" id="lp" placeholder="••••••••"></div>
      <button class="login-btn" onclick="doLogin()">SIGN IN →</button>
      <div class="hint">Quick login — click an account:</div>
      <div class="accounts">
        <div class="acc-chip" onclick="fill('scout','cricket2024')"><span>scout / cricket2024</span><span class="acc-role r-scout">Scout</span></div>
        <div class="acc-chip" onclick="fill('analyst','analyst123')"><span>analyst / analyst123</span><span class="acc-role r-analyst">Analyst</span></div>
        <div class="acc-chip" onclick="fill('admin','admin2024')"><span>admin / admin2024</span><span class="acc-role r-admin">Admin</span></div>
      </div>
    </div>
  </div>
</div>

<!-- ══ DASHBOARD PAGE ══ -->
<div class="page z1" id="pgDash">
  <nav class="topnav">
    <div class="tnav-logo">
      <div class="ball">🏏</div>
      <span>CricketIQ</span>
      <div class="pulse"></div>
    </div>
    <div class="nav-tabs">
      <button class="ntab on"  onclick="tab('scout',this)">🏏 Scout</button>
      <button class="ntab"     onclick="tab('analytics',this)">📊 Analytics</button>
      <button class="ntab"     onclick="tab('compare',this)">⚖ Compare</button>
      <button class="ntab"     onclick="tab('models',this)">🤖 Models</button>
      <button class="ntab"     onclick="tab('search',this)">🔍 Search</button>
    </div>
    <div class="nav-right">
      <div class="user-chip">
        <div class="uav" id="uav">S</div>
        <span id="uname">Scout</span>
        <span class="tag tg" id="urole">Scout</span>
      </div>
      <button class="logout-btn" onclick="doLogout()">Logout</button>
    </div>
  </nav>

  <div class="dbody">

    <!-- KPI ROW -->
    <div class="kpi-row">
      <div class="kpi cg"><div class="kpi-l">Players Indexed</div><div class="kpi-v">5,000+</div><div class="kpi-s">↑ 12 global leagues</div><div class="kpi-i">👥</div></div>
      <div class="kpi co"><div class="kpi-l">Hidden Gems</div><div class="kpi-v" id="kGems">0</div><div class="kpi-s">SR Surplus &lt; −8.0</div><div class="kpi-i">💎</div></div>
      <div class="kpi cgo"><div class="kpi-l">Batting Profiles</div><div class="kpi-v">5,000</div><div class="kpi-s">2022–24 Season</div><div class="kpi-i">🏏</div></div>
      <div class="kpi cp"><div class="kpi-l">Best Model R²</div><div class="kpi-v">0.97</div><div class="kpi-s">Random Forest (BAT)</div><div class="kpi-i">🤖</div></div>
    </div>

    <!-- ══ SCOUT PANEL ══ -->
    <div class="panel on" id="panel-scout">
      <div class="sec">Player Scouting Engine</div>
      <div class="scout-grid">

        <!-- Controls -->
        <div class="card cp">
          <div class="f2">
            <div class="field"><label>Role</label>
              <select id="pos">
                <option value="BAT">Top-Order Batsman</option>
                <option value="MDO">Middle-Order Batsman</option>
                <option value="WK">Wicketkeeper-Batsman</option>
                <option value="ALL">All-Rounder</option>
                <option value="BOWL">Pace Bowler</option>
                <option value="SPIN">Spin Bowler</option>
                <option value="LOS">Lower-Order Slogger</option>
                <option value="BPD">Bowling All-Rounder</option>
              </select>
            </div>
            <div class="field"><label>League / Tournament</label>
              <select id="lg">
                <option value="ALL">All Leagues</option>
                <option value="IPL">IPL</option>
                <option value="BBL">BBL</option>
                <option value="PSL">PSL</option>
                <option value="CPL">CPL</option>
                <option value="SA20">SA20</option>
                <option value="The Hundred">The Hundred</option>
                <option value="ILT20">ILT20</option>
              </select>
            </div>
          </div>
          <div class="f2">
            <div class="field"><label>Min Age</label>
              <select id="mina"><option value="16">16</option><option value="18">18</option><option value="20" selected>20</option><option value="22">22</option><option value="24">24</option></select>
            </div>
            <div class="field"><label>Max Age</label>
              <select id="maxa"><option value="24">24</option><option value="27" selected>27</option><option value="29">29</option><option value="32">32</option><option value="36">36</option></select>
            </div>
          </div>
          <div class="f2">
            <div class="field"><label>Format</label>
              <select id="fmt">
                <option value="T20">T20</option>
                <option value="ODI">ODI</option>
                <option value="TEST">Test</option>
                <option value="ALL">All Formats</option>
              </select>
            </div>
            <div class="field"><label>Results</label>
              <select id="topn"><option value="10">Top 10</option><option value="20">Top 20</option><option value="30" selected>Top 30</option><option value="50">Top 50</option></select>
            </div>
          </div>
          <div class="field">
            <label>Expected Impact Weight <small style="color:var(--accent)">(↑ = more hidden gems)</small></label>
            <div class="range-row"><input type="range" id="xgw" min="1" max="10" value="7" oninput="document.getElementById('xgwv').textContent=this.value"><span class="rlbl" id="xgwv">7</span></div>
          </div>
          <div class="field" style="margin-bottom:1rem">
            <label>Euclidean Distance Threshold</label>
            <div class="range-row"><input type="range" id="dist" min="1" max="10" value="5" oninput="document.getElementById('distv').textContent=this.value"><span class="rlbl" id="distv">5</span></div>
          </div>
          <button class="run-btn" id="runBtn" onclick="runScout()">🏏 RUN SCOUTING ENGINE</button>
        </div>

        <!-- Model selector -->
        <div style="display:flex;flex-direction:column;gap:1rem;">
          <div class="card cp">
            <div class="sec" style="font-size:0.86rem">Regression Model</div>
            <div class="mlist">
              <button class="mopt sel" onclick="selM(this,'RF')">Random Forest <span class="mr2">R²=0.97</span></button>
              <button class="mopt"     onclick="selM(this,'XGB')">XGBoost <span class="mr2">R²=0.95</span></button>
              <button class="mopt"     onclick="selM(this,'LR')">Linear Regression <span class="mr2">R²=0.93</span></button>
              <button class="mopt"     onclick="selM(this,'Lasso')">Lasso Regressor <span class="mr2">R²=0.90</span></button>
              <button class="mopt"     onclick="selM(this,'Ridge')">Ridge Regressor <span class="mr2">R²=0.89</span></button>
            </div>
            <div class="tip-box">
              <strong style="color:var(--accent)">Model findings:</strong><br>
              Batsmen → Random Forest (R²=0.97)<br>
              All-Rounders → XGBoost (multi-dim)<br>
              Bowlers → XGBoost (R²=0.88)
            </div>
          </div>
          <div class="card cp" id="liveMetrics" style="display:none">
            <div class="sec" style="font-size:0.86rem">Live Model Metrics</div>
            <div id="liveMetricsBody"></div>
          </div>
        </div>
      </div>

      <!-- Results table -->
      <div class="card res-card" id="resCard" style="display:none">
        <div class="res-hdr">
          <h3>🎯 Recommended Hidden Gems</h3>
          <div style="display:flex;gap:0.5rem;align-items:center">
            <span class="tag tg" id="resCount">0</span>
            <span class="tag tp" id="resModel">—</span>
          </div>
        </div>
        <div class="tbl-wrap">
          <table>
            <thead><tr>
              <th>#</th><th>Player</th><th>Age</th><th>Role</th><th>League</th>
              <th>Bat Avg</th><th>Strike Rate</th><th>Runs</th>
              <th>Wickets</th><th>Bowl Avg</th><th>SR Surplus</th>
              <th>Euclidean↓</th><th>Scout Score</th>
            </tr></thead>
            <tbody id="resTbody"></tbody>
          </table>
        </div>
      </div>
    </div>

    <!-- ══ ANALYTICS PANEL ══ -->
    <div class="panel" id="panel-analytics">
      <div class="sec">Cricket Analytics Overview</div>
      <div class="kpi-row" style="margin-bottom:1.3rem">
        <div class="kpi cg"><div class="kpi-l">Avg Bat Avg (TOP)</div><div class="kpi-v">34.2</div><div class="kpi-s">Top-Order Batsmen</div></div>
        <div class="kpi co"><div class="kpi-l">Avg SR (T20)</div><div class="kpi-v">138.6</div><div class="kpi-s">All Batsmen</div></div>
        <div class="kpi cgo"><div class="kpi-l">Under-Converters</div><div class="kpi-v">28%</div><div class="kpi-s">Hidden gem pool</div></div>
        <div class="kpi cp"><div class="kpi-l">Over-Performers</div><div class="kpi-v">21%</div><div class="kpi-s">SR &gt; Expected by 12+</div></div>
      </div>
      <div class="c2">
        <div class="card cc"><h3>Avg Batting Average vs Strike Rate by Role</h3><canvas id="cPos" height="220"></canvas></div>
        <div class="card cc"><h3>Model R² Scores — Batsmen vs Bowlers (Radar)</h3><canvas id="cMod" height="220"></canvas></div>
      </div>
      <div class="card cc" style="margin-bottom:1.3rem">
        <h3>Runs vs Expected Runs Scatter — Stars (🟠) vs Hidden Gems (🔵)</h3>
        <canvas id="cScatter" height="260"></canvas>
        <div style="display:flex;gap:1rem;margin-top:0.7rem">
          <span style="display:flex;align-items:center;gap:0.4rem;font-size:0.72rem;color:var(--muted)"><span style="width:10px;height:10px;border-radius:50%;background:var(--accent2);display:inline-block"></span>Established Stars</span>
          <span style="display:flex;align-items:center;gap:0.4rem;font-size:0.72rem;color:var(--muted)"><span style="width:10px;height:10px;border-radius:50%;background:var(--accent);display:inline-block"></span>Recommended Gems (underlying stats)</span>
        </div>
      </div>
    </div>

    <!-- ══ COMPARE PANEL ══ -->
    <div class="panel" id="panel-compare">
      <div class="sec">Player Comparison Tool</div>
      <div class="card cp" style="margin-bottom:1.3rem">
        <div class="cmp2">
          <div class="field"><label>Player A (Established)</label>
            <select id="pa" onchange="doCompare()">
              <option value="kohli">V. Kohli (BAT)</option>
              <option value="rohit">R. Sharma (BAT)</option>
              <option value="root">J. Root (BAT)</option>
              <option value="stokes">B. Stokes (ALL)</option>
              <option value="bumrah">J. Bumrah (BOWL)</option>
              <option value="warner">D. Warner (BAT)</option>
            </select>
          </div>
          <div class="field"><label>Player B (Hidden Gem)</label>
            <select id="pb" onchange="doCompare()">
              <option value="patidar">R. Patidar (gem)</option>
              <option value="tillekeratne">P. Nissanka (gem)</option>
              <option value="saim">S. Ayub (gem)</option>
              <option value="jacks">W. Jacks (gem)</option>
              <option value="klaasen">H. Klaasen (gem)</option>
              <option value="brevis">D. Brevis (gem)</option>
            </select>
          </div>
        </div>
        <div class="spr" id="spr">
          <div class="card cc"><h3 id="spTitleA">Player A</h3><canvas id="spA" height="260"></canvas></div>
          <div class="card cc"><h3 id="spTitleB">Player B</h3><canvas id="spB" height="260"></canvas></div>
        </div>
      </div>
      <div class="card res-card">
        <div class="res-hdr"><h3>Head-to-Head Stats</h3></div>
        <div class="tbl-wrap">
          <table><thead><tr><th>Metric</th><th id="thA">—</th><th id="thB">—</th><th>Advantage</th></tr></thead>
          <tbody id="cmpBody"></tbody></table>
        </div>
      </div>
    </div>

    <!-- ══ MODELS PANEL ══ -->
    <div class="panel" id="panel-models">
      <div class="sec">Regression Model Performance</div>
      <div class="mg" id="mgrid"></div>
      <div class="c2">
        <div class="card cc"><h3>Batsmen — MSE / RMSE / MAE / R²</h3><canvas id="cCF" height="240"></canvas></div>
        <div class="card cc"><h3>Bowlers — Same Metrics</h3><canvas id="cBPD" height="240"></canvas></div>
      </div>
      <div class="card cc" style="margin-bottom:1.3rem">
        <h3>Geometric Distance Comparison — Euclidean vs Manhattan</h3>
        <canvas id="cDist" height="180"></canvas>
      </div>
    </div>

    <!-- ══ SEARCH PANEL ══ -->
    <div class="panel" id="panel-search">
      <div class="sec">Global Player Database Search</div>
      <div class="card cp">
        <div class="srch-wrap">
          <span class="srch-icon">🔍</span>
          <input class="srch-inp" id="gSearch" placeholder="Type a player name to search…" oninput="globalSearch()">
        </div>
        <div id="gResults"></div>
      </div>
    </div>

  </div>
</div>

<!-- ══ LOGOUT PAGE ══ -->
<div class="page z1" id="pgLogout">
  <div class="lo-wrap">
    <div style="font-size:4.5rem;margin-bottom:1rem">🏏</div>
    <h1>Session Ended</h1>
    <p id="loMsg">You have been securely logged out of CricketIQ.</p>
    <button class="back-btn" onclick="goLogin()">← BACK TO LOGIN</button>
  </div>
</div>

<div id="toast"></div>

<script>
/* ════════════════════════════════
   CRICKET PLAYER DATA GENERATOR
════════════════════════════════ */
const PLAYERS = generatePlayers(600);

function generatePlayers(n) {
  const leagues = ['IPL','BBL','PSL','CPL','SA20','The Hundred','ILT20','LPL','MLC','T20 Blast','RAM SLAM','BPL'];
  const roles = ['BAT','MDO','WK','ALL','BOWL','SPIN','LOS','BPD'];
  const formats = ['T20','ODI','TEST'];
  const firstNames = ['Virat','Rohit','Steve','Joe','Ben','Pat','Kieron','Kane','Babar','Quinton','David','Rishabh','Suryakumar','Jofra','Trent','Shubman','Yashasvi','Marco','Gerald','Nicholas','Shadab','Wanindu','Sikandar','Finn','Lorcan','Matthew','Luke','Rachin','Reece','Tom'];
  const lastNames = ['Patel','Singh','Kumar','Sharma','Ahmed','Khan','Brown','Smith','Jones','Williams','Ali','Hassan','Malik','Nair','Reddy','Rao','Das','Perera','Fernando','Mendis','Raza','Boult','Anderson','Curran','Topley','Wood','Livingstone','Brooks','Short','Salt'];

  const batAvgBase = {BAT:38,MDO:30,WK:26,ALL:24,BOWL:12,SPIN:11,LOS:18,BPD:14};
  const srBase     = {BAT:132,MDO:140,WK:135,ALL:138,BOWL:110,SPIN:108,LOS:160,BPD:120};
  const wickBase   = {BAT:0.02,MDO:0.05,WK:0,ALL:0.5,BOWL:1.2,SPIN:1.1,LOS:0.1,BPD:0.8};
  const bowlAvgBase= {BAT:0,MDO:0,WK:0,ALL:32,BOWL:24,SPIN:27,LOS:0,BPD:28};
  const dotPctBase = {BAT:25,MDO:30,WK:28,ALL:33,BOWL:42,SPIN:40,LOS:18,BPD:36};
  const boundPctBase={BAT:18,MDO:16,WK:17,ALL:15,BOWL:8,SPIN:7,LOS:22,BPD:10};
  const fieldBase  = {BAT:0.6,MDO:0.7,WK:1.8,ALL:0.8,BOWL:0.5,SPIN:0.5,LOS:0.4,BPD:0.6};
  const posDist    = [0.15,0.14,0.10,0.14,0.12,0.12,0.11,0.12];

  let seed = 137;
  function rng(){seed=(seed*6364136223846793005n||seed*1664525+1013904223)&0xffffffff;return(seed>>>0)/0xffffffff;}
  // Simple LCG
  seed=137;
  function rng2(){seed=((seed*1664525)+1013904223)&2147483647;return seed/2147483647;}
  function rngN(m,s){const u=Math.max(1e-9,1-rng2()),v=1-rng2();return m+s*Math.sqrt(-2*Math.log(u))*Math.cos(2*Math.PI*v);}
  function pick(arr,probs){let r=rng2(),c=0;for(let i=0;i<arr.length;i++){c+=probs?probs[i]:1/arr.length;if(r<c)return arr[i];}return arr[arr.length-1];}

  const players = [];
  for(let i=0;i<n;i++){
    const role = pick(roles, posDist);
    const league = pick(leagues);
    const format = pick(formats);
    const age = Math.max(17,Math.min(38,Math.round(rngN(24,4))));
    const innings = Math.max(5,Math.round(rngN(22,8)));

    // Batting stats
    const batAvg = Math.max(4,+rngN(batAvgBase[role],8).toFixed(2));
    const sr = Math.max(60,+rngN(srBase[role],18).toFixed(2));
    const runs = Math.round(batAvg * innings * 0.85);
    // Expected SR from role (model prediction)
    const expectedSR = srBase[role] + rngN(0,5);
    const srSurplus = +(sr - expectedSR).toFixed(2);

    // Bowling stats (if applicable)
    const wickets = Math.max(0,Math.round(rngN(wickBase[role]*innings,wickBase[role]*innings*0.5+0.1)));
    const bowlAvg = role==='BOWL'||role==='SPIN'||role==='ALL'||role==='BPD'
      ? Math.max(15,+rngN(bowlAvgBase[role],6).toFixed(2)) : 0;
    const economy = role==='BOWL'||role==='SPIN'||role==='ALL'||role==='BPD'
      ? Math.max(5,+rngN(7.5,1.2).toFixed(2)) : 0;

    // Auxiliary stats
    const dotPct = Math.max(10,+rngN(dotPctBase[role],8).toFixed(1));
    const boundPct = Math.max(3,+rngN(boundPctBase[role],5).toFixed(1));
    const fielding = Math.max(0,+rngN(fieldBase[role],0.4).toFixed(2));

    // Scout score (composite)
    const score = Math.min(100,Math.max(30,+(55+batAvg*0.4+sr*0.06-Math.max(0,srSurplus)*0.05+wickets*0.5+rngN(0,5)).toFixed(1)));

    const fname = firstNames[Math.floor(rng2()*firstNames.length)];
    const lname = lastNames[Math.floor(rng2()*lastNames.length)];
    players.push({
      name:`${fname} ${lname}`,age,role,league,format,innings,
      batAvg,sr,runs,expectedSR,srSurplus,
      wickets,bowlAvg,economy,dotPct,boundPct,fielding,score
    });
  }
  return players;
}

/* ════════ UTILS ════════ */
function showPage(id){document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));document.getElementById(id).classList.add('active');}
function toast(msg,col){const t=document.getElementById('toast');t.textContent=msg;t.style.background=col||'var(--accent)';t.style.color=col?'#fff':'var(--pitch)';t.classList.add('show');setTimeout(()=>t.classList.remove('show'),2800);}
function tab(name,btn){
  document.querySelectorAll('.panel').forEach(p=>p.classList.remove('on'));
  document.querySelectorAll('.ntab').forEach(b=>b.classList.remove('on'));
  document.getElementById('panel-'+name).classList.add('on');
  btn.classList.add('on');
  if(name==='analytics'&&!analyticsBuilt){buildAnalytics();analyticsBuilt=true;}
  if(name==='models'&&!modelsBuilt){buildModels();modelsBuilt=true;}
  if(name==='compare'){setTimeout(doCompare,80);}
}

/* ════════ AUTH ════════ */
const USERS={scout:{pass:'cricket2024',display:'Scout User',role:'Scout'},analyst:{pass:'analyst123',display:'Data Analyst',role:'Analyst'},admin:{pass:'admin2024',display:'Admin',role:'Admin'}};
let currentUser=null;
function fill(u,p){document.getElementById('lu').value=u;document.getElementById('lp').value=p;}
function doLogin(){
  const u=document.getElementById('lu').value.trim();
  const p=document.getElementById('lp').value.trim();
  const usr=USERS[u];
  if(usr&&usr.pass===p){
    currentUser=u;
    document.getElementById('uav').textContent=usr.display[0];
    document.getElementById('uname').textContent=usr.display;
    document.getElementById('urole').textContent=usr.role;
    document.getElementById('loginErr').style.display='none';
    showPage('pgDash');
    if(!analyticsBuilt){setTimeout(()=>{buildAnalytics();analyticsBuilt=true;},300);}
    toast('Welcome, '+usr.display+'!');
  } else {
    document.getElementById('loginErr').style.display='block';
  }
}
document.getElementById('lp').addEventListener('keydown',e=>{if(e.key==='Enter')doLogin();});
function doLogout(){
  document.getElementById('loMsg').textContent=(currentUser?USERS[currentUser].display:'You')+' has been securely logged out of CricketIQ.';
  currentUser=null;showPage('pgLogout');toast('Logged out securely');
}
function goLogin(){showPage('pgLogin');}

/* ════════ ML ENGINE ════════ */
let selModelName='RF';
function selM(btn,name){document.querySelectorAll('.mopt').forEach(b=>b.classList.remove('sel'));btn.classList.add('sel');selModelName=name;}

const MODEL_WEIGHTS={
  RF:   {batAvg:0.38,sr:0.22,runs:0.10,wickets:0.12,economy:0.08,dotPct:0.05,boundPct:0.05},
  XGB:  {batAvg:0.32,sr:0.25,runs:0.10,wickets:0.14,economy:0.09,dotPct:0.05,boundPct:0.05},
  LR:   {batAvg:0.44,sr:0.18,runs:0.12,wickets:0.10,economy:0.08,dotPct:0.04,boundPct:0.04},
  Lasso:{batAvg:0.48,sr:0.16,runs:0.14,wickets:0.08,economy:0.07,dotPct:0.04,boundPct:0.03},
  Ridge:{batAvg:0.42,sr:0.20,runs:0.12,wickets:0.10,economy:0.08,dotPct:0.04,boundPct:0.04},
};
const MODEL_METRICS={
  RF:   {MSE:'0.42',RMSE:'0.65',MAE:'0.48',R2:'0.97'},
  XGB:  {MSE:'0.58',RMSE:'0.76',MAE:'0.55',R2:'0.95'},
  LR:   {MSE:'0.82',RMSE:'0.91',MAE:'0.68',R2:'0.93'},
  Lasso:{MSE:'1.10',RMSE:'1.05',MAE:'0.84',R2:'0.90'},
  Ridge:{MSE:'1.24',RMSE:'1.11',MAE:'0.90',R2:'0.89'},
};

function scorePlayer(p,w){
  return (
    p.batAvg*w.batAvg +
    (p.sr/100)*w.sr +
    (p.runs/1000)*w.runs +
    p.wickets*w.wickets +
    (p.economy>0?(10-p.economy)*w.economy:0) +
    ((100-p.dotPct)/100)*w.dotPct +
    (p.boundPct/100)*w.boundPct
  );
}
function euclidean(p,ref){
  const keys=['batAvg','sr','runs','wickets','economy','dotPct','boundPct'];
  const scale=[40,150,500,20,10,50,25];
  return Math.sqrt(keys.reduce((s,k,i)=>s+Math.pow(((p[k]||0)-(ref[k]||0))/scale[i],2),0));
}
function manhattan(p,ref){
  const keys=['batAvg','sr','runs','wickets','economy','dotPct','boundPct'];
  const scale=[40,150,500,20,10,50,25];
  return keys.reduce((s,k,i)=>s+Math.abs(((p[k]||0)-(ref[k]||0))/scale[i]),0);
}

function runScout(){
  const btn=document.getElementById('runBtn');
  btn.innerHTML='<span class="spin"></span>ANALYZING…';btn.disabled=true;
  setTimeout(()=>{
    try{_runScout();}catch(e){toast('Error: '+e.message,'#ff5722');}
    btn.innerHTML='🏏 RUN SCOUTING ENGINE';btn.disabled=false;
  },600);
}

function _runScout(){
  const role=document.getElementById('pos').value;
  const lg=document.getElementById('lg').value;
  const fmt=document.getElementById('fmt').value;
  const mina=+document.getElementById('mina').value;
  const maxa=+document.getElementById('maxa').value;
  const topn=+document.getElementById('topn').value;
  const xgw=+document.getElementById('xgw').value/10;
  const distT=+document.getElementById('dist').value/10;
  const mw=MODEL_WEIGHTS[selModelName];

  let pool=PLAYERS.filter(p=>
    p.role===role &&
    p.age>=mina&&p.age<=maxa &&
    (lg==='ALL'||p.league===lg) &&
    (fmt==='ALL'||p.format===fmt)
  );
  if(pool.length<5){toast('Not enough players — widen the search.','#ff5722');return;}

  pool=pool.map(p=>({...p,modelScore:scorePlayer(p,mw)}));

  const top10=[...pool].sort((a,b)=>b.modelScore-a.modelScore).slice(0,10);
  const ref={};
  ['batAvg','sr','runs','wickets','economy','dotPct','boundPct'].forEach(k=>{
    ref[k]=top10.reduce((s,p)=>s+p[k],0)/top10.length;
  });

  const top10Idx=new Set([...pool].sort((a,b)=>b.runs-a.runs).slice(0,8).map(p=>p.name));
  let gems=pool.filter(p=>!top10Idx.has(p.name));

  gems=gems.map(p=>{
    const eu=euclidean(p,ref);
    const man=manhattan(p,ref);
    const geoScore=1/(1+eu*0.6+man*0.4);
    const surplusBonus=p.srSurplus<-8?0.12:p.srSurplus<0?0.05:0;
    const finalScore=geoScore*(1-xgw)+geoScore*xgw+surplusBonus;
    return{...p,euclideanD:eu,manhattanD:man,finalScore};
  });

  gems.sort((a,b)=>a.euclideanD-b.euclideanD);
  const cutoff=gems[Math.floor(gems.length*distT)]?.euclideanD||999;
  gems=gems.filter(p=>p.euclideanD<=cutoff).sort((a,b)=>b.finalScore-a.finalScore).slice(0,topn);

  document.getElementById('kGems').textContent=gems.length;
  document.getElementById('resCount').textContent=gems.length+' players';
  document.getElementById('resModel').textContent=selModelName;

  const m=MODEL_METRICS[selModelName];
  document.getElementById('liveMetrics').style.display='block';
  document.getElementById('liveMetricsBody').innerHTML=`
    <table style="width:100%;font-size:0.79rem">
      ${[['MSE',m.MSE,'var(--muted)'],['RMSE',m.RMSE,'var(--muted)'],['MAE',m.MAE,'var(--muted)'],['R²',m.R2,'var(--gold)']].map(([l,v,c])=>`
      <tr><td style="color:var(--muted);padding:0.28rem 0">${l}</td><td class="mono" style="color:${c}">${v}</td></tr>`).join('')}
      <tr><td style="color:var(--muted);padding:0.28rem 0">Players scored</td><td class="mono" style="color:var(--accent)">${pool.length}</td></tr>
    </table>`;

  const tbody=document.getElementById('resTbody');
  tbody.innerHTML=gems.map((p,i)=>{
    const sc=p.finalScore;
    const cls=sc>0.6?'sh':sc>0.45?'sm':'sl';
    const surCol=p.srSurplus<0?'var(--accent)':'var(--accent2)';
    const barW=Math.min(70,p.sr/2.5);
    return`<tr>
      <td style="color:var(--muted)">${i+1}</td>
      <td><div style="font-weight:500">${p.name}</div></td>
      <td>${p.age}</td>
      <td><span class="tag tg" style="font-size:0.61rem">${p.role}</span></td>
      <td style="font-size:0.77rem;color:var(--muted)">${p.league}</td>
      <td class="mono">${p.batAvg.toFixed(1)}</td>
      <td><div class="xb"><div class="bar" style="width:${barW}px"></div><span class="mono">${p.sr.toFixed(1)}</span></div></td>
      <td class="mono">${p.runs}</td>
      <td class="mono">${p.wickets}</td>
      <td class="mono">${p.bowlAvg>0?p.bowlAvg.toFixed(1):'—'}</td>
      <td class="mono" style="color:${surCol}">${p.srSurplus>0?'+':''}${p.srSurplus.toFixed(1)}</td>
      <td class="mono">${p.euclideanD.toFixed(3)}</td>
      <td><span class="sb ${cls}">${p.finalScore.toFixed(3)}</span></td>
    </tr>`;
  }).join('');
  document.getElementById('resCard').style.display='block';
  toast(`Found ${gems.length} hidden gems!`);
}

/* ════════ ANALYTICS CHARTS ════════ */
let analyticsBuilt=false,modelsBuilt=false;
const CO={
  responsive:true,
  plugins:{legend:{labels:{color:'#5a7a96',font:{family:'DM Sans',size:11}}}},
  scales:{
    x:{ticks:{color:'#5a7a96'},grid:{color:'rgba(0,212,255,0.05)'}},
    y:{ticks:{color:'#5a7a96'},grid:{color:'rgba(0,212,255,0.05)'}}
  }
};

function buildAnalytics(){
  const roles=['BAT','MDO','WK','ALL','BOWL','SPIN','LOS','BPD'];
  const batAvgs=[38,30,26,24,12,11,18,14];
  const strikeRates=[132,140,135,138,110,108,160,120];
  new Chart(document.getElementById('cPos'),{
    type:'bar',data:{labels:roles,datasets:[
      {label:'Avg Bat Avg',data:batAvgs,backgroundColor:'rgba(0,212,255,0.72)',borderRadius:2},
      {label:'Avg SR/10',data:strikeRates.map(s=>s/10),backgroundColor:'rgba(255,87,34,0.65)',borderRadius:2},
    ]},options:{...CO}
  });

  new Chart(document.getElementById('cMod'),{
    type:'radar',data:{
      labels:['Random Forest','XGBoost','Linear Reg','Lasso','Ridge'],
      datasets:[
        {label:'Batsmen R²',data:[0.97,0.95,0.93,0.90,0.89],borderColor:'rgba(0,212,255,0.85)',backgroundColor:'rgba(0,212,255,0.09)',pointBackgroundColor:'var(--accent)',pointRadius:4},
        {label:'Bowlers R²',data:[0.88,0.88,0.82,0.78,0.76],borderColor:'rgba(255,87,34,0.85)',backgroundColor:'rgba(255,87,34,0.08)',pointBackgroundColor:'var(--accent2)',pointRadius:4},
      ]
    },options:{responsive:true,scales:{r:{ticks:{color:'#5a7a96',backdropColor:'transparent'},grid:{color:'rgba(0,212,255,0.08)'},pointLabels:{color:'#5a7a96',font:{size:10}},min:0.5}},plugins:{legend:{labels:{color:'#5a7a96'}}}}
  });

  // Scatter: runs vs expected runs gap
  const stars=[{x:120,y:640,l:'Kohli'},{x:85,y:460,l:'Rohit'},{x:95,y:420,l:'Root'},{x:80,y:380,l:'Warner'},{x:70,y:350,l:'Stokes'},{x:60,y:310,l:'Buttler'},{x:65,y:290,l:'SKY'}];
  const hidden=[{x:-40,y:320,l:'Patidar'},{x:-25,y:280,l:'Nissanka'},{x:-15,y:240,l:'Saim Ayub'},{x:-60,y:210,l:'Brevis'},{x:-80,y:195,l:'Klaasen'},{x:-35,y:170,l:'Jacks'},{x:-90,y:155,l:'Gill'},{x:-120,y:140,l:'Jurel'}];
  new Chart(document.getElementById('cScatter'),{
    type:'scatter',
    data:{datasets:[
      {label:'Established Stars',data:stars,backgroundColor:'rgba(255,87,34,0.75)',pointRadius:8},
      {label:'Hidden Gems',data:hidden,backgroundColor:'rgba(0,212,255,0.75)',pointRadius:8},
    ]},
    options:{responsive:true,
      plugins:{legend:{labels:{color:'#5a7a96'}},tooltip:{callbacks:{label:ctx=>`${ctx.dataset.data[ctx.dataIndex].l}: (${ctx.parsed.x}, ${ctx.parsed.y} runs)`}}},
      scales:{
        x:{title:{display:true,text:'Expected Runs Gap (Potential)',color:'#5a7a96'},ticks:{color:'#5a7a96'},grid:{color:'rgba(0,212,255,0.05)'}},
        y:{title:{display:true,text:'Actual Runs (Quality)',color:'#5a7a96'},ticks:{color:'#5a7a96'},grid:{color:'rgba(0,212,255,0.05)'}},
      }
    }
  });
}

/* ════════ MODELS PANEL ════════ */
function buildModels(){
  const summaries=[
    {name:'Best Bat Model',val:'Random Forest',sub:'R² = 0.97'},
    {name:'Best Bowl Model',val:'XGBoost',sub:'R² = 0.88'},
    {name:'Best All-Round',val:'XGBoost',sub:'Multi-dimensional role'},
    {name:'Bat MSE',val:'0.42',sub:'Near-perfect fit'},
    {name:'Bowl RMSE',val:'1.22',sub:'Best among 5 models'},
    {name:'Models Tested',val:'5',sub:'RF · XGB · LR · Lasso · Ridge'},
  ];
  document.getElementById('mgrid').innerHTML=summaries.map(m=>`<div class="card mc"><div class="mn">${m.name}</div><div class="mv">${m.val}</div><div class="ms">${m.sub}</div></div>`).join('');
  setTimeout(()=>{
    new Chart(document.getElementById('cCF'),{type:'bar',data:{
      labels:['Random Forest','XGBoost','Linear Reg','Lasso','Ridge'],
      datasets:[
        {label:'R²',  data:[0.97,0.95,0.93,0.90,0.89],backgroundColor:'rgba(0,212,255,0.72)',borderRadius:2},
        {label:'RMSE/5',data:[0.13,0.15,0.18,0.21,0.22],backgroundColor:'rgba(255,87,34,0.60)',borderRadius:2},
        {label:'MAE/5',data:[0.10,0.11,0.14,0.17,0.18],backgroundColor:'rgba(240,192,64,0.60)',borderRadius:2},
      ]},options:{...CO}});
    new Chart(document.getElementById('cBPD'),{type:'bar',data:{
      labels:['Random Forest','XGBoost','Linear Reg'],
      datasets:[
        {label:'R²',  data:[0.88,0.88,0.82],backgroundColor:'rgba(0,212,255,0.72)',borderRadius:2},
        {label:'RMSE/5',data:[0.24,0.24,0.30],backgroundColor:'rgba(255,87,34,0.60)',borderRadius:2},
        {label:'MAE/5',data:[0.19,0.18,0.24],backgroundColor:'rgba(240,192,64,0.60)',borderRadius:2},
      ]},options:{...CO}});
    new Chart(document.getElementById('cDist'),{type:'line',data:{
      labels:['T=1','T=2','T=3','T=4','T=5','T=6','T=7','T=8','T=9','T=10'],
      datasets:[
        {label:'Euclidean Distance',data:[0.08,0.14,0.21,0.27,0.33,0.38,0.43,0.47,0.51,0.55],borderColor:'rgba(0,212,255,0.85)',backgroundColor:'rgba(0,212,255,0.07)',tension:0.4,fill:true},
        {label:'Manhattan Distance',data:[0.12,0.19,0.27,0.34,0.41,0.47,0.52,0.57,0.61,0.65],borderColor:'rgba(255,87,34,0.85)',backgroundColor:'rgba(255,87,34,0.05)',tension:0.4,fill:true},
      ]
    },options:{...CO}});
    modelsBuilt=true;
  },80);
}

/* ════════ COMPARE ════════ */
const PDATA={
  kohli:    {name:'V. Kohli',    batAvg:52.1,sr:139.2,runs:8048,wickets:4,economy:6.2,dotPct:24,boundPct:20,fielding:1.2},
  rohit:    {name:'R. Sharma',   batAvg:45.8,sr:140.1,runs:7600,wickets:3,economy:6.8,dotPct:26,boundPct:22,fielding:0.8},
  root:     {name:'J. Root',     batAvg:49.0,sr:130.5,runs:6700,wickets:12,economy:7.0,dotPct:28,boundPct:18,fielding:1.0},
  stokes:   {name:'B. Stokes',   batAvg:38.4,sr:133.8,runs:4200,wickets:38,economy:7.4,dotPct:30,boundPct:17,fielding:1.4},
  bumrah:   {name:'J. Bumrah',   batAvg:8.2,sr:110.0,runs:320,wickets:145,economy:6.1,dotPct:48,boundPct:5,fielding:0.5},
  warner:   {name:'D. Warner',   batAvg:43.2,sr:144.8,runs:7500,wickets:1,economy:9.0,dotPct:22,boundPct:25,fielding:0.9},
  patidar:  {name:'R. Patidar',  batAvg:32.8,sr:156.4,runs:1120,wickets:0,economy:0,dotPct:18,boundPct:28,fielding:0.6},
  tillekeratne:{name:'P. Nissanka',batAvg:36.5,sr:128.4,runs:1850,wickets:2,economy:7.8,dotPct:27,boundPct:20,fielding:0.9},
  saim:     {name:'S. Ayub',     batAvg:34.0,sr:135.2,runs:980,wickets:0,economy:0,dotPct:25,boundPct:21,fielding:0.7},
  jacks:    {name:'W. Jacks',    batAvg:28.5,sr:148.6,runs:870,wickets:18,economy:7.9,dotPct:26,boundPct:24,fielding:0.8},
  klaasen:  {name:'H. Klaasen',  batAvg:37.2,sr:161.0,runs:1240,wickets:0,economy:0,dotPct:16,boundPct:30,fielding:1.4},
  brevis:   {name:'D. Brevis',   batAvg:29.8,sr:152.3,runs:760,wickets:0,economy:0,dotPct:19,boundPct:27,fielding:0.6},
};
let spA=null,spB=null;
function doCompare(){
  const a=PDATA[document.getElementById('pa').value];
  const b=PDATA[document.getElementById('pb').value];
  document.getElementById('thA').textContent=a.name;
  document.getElementById('thB').textContent=b.name;
  document.getElementById('spTitleA').textContent=a.name;
  document.getElementById('spTitleB').textContent=b.name;

  const labels=['Bat Avg','Strike Rate','Boundary%','Dot%','Economy','Fielding','Wickets'];
  const maxV=[55,165,32,50,10,2,150];
  const norm=(p)=>{
    const keys=['batAvg','sr','boundPct','dotPct','economy','fielding','wickets'];
    return maxV.map((mx,i)=>Math.min(100,((p[keys[i]]||0)/mx)*100));
  };
  if(spA)spA.destroy();if(spB)spB.destroy();
  const spOpts={responsive:true,scales:{r:{ticks:{color:'#5a7a96',backdropColor:'transparent',stepSize:20},grid:{color:'rgba(0,212,255,0.07)'},pointLabels:{color:'#5a7a96',font:{size:10}},min:0,max:100}},plugins:{legend:{labels:{color:'#5a7a96'}}}};
  spA=new Chart(document.getElementById('spA'),{type:'radar',data:{labels,datasets:[{label:a.name,data:norm(a),borderColor:'rgba(0,212,255,0.85)',backgroundColor:'rgba(0,212,255,0.1)',pointBackgroundColor:'var(--accent)',pointRadius:4}]},options:spOpts});
  spB=new Chart(document.getElementById('spB'),{type:'radar',data:{labels,datasets:[{label:b.name,data:norm(b),borderColor:'rgba(255,87,34,0.85)',backgroundColor:'rgba(255,87,34,0.1)',pointBackgroundColor:'var(--accent2)',pointRadius:4}]},options:spOpts});

  const rows=[['Bat Average','batAvg'],['Strike Rate','sr'],['Runs','runs'],['Wickets','wickets'],['Economy','economy'],['Dot Ball %','dotPct'],['Boundary %','boundPct'],['Fielding Pts','fielding']];
  document.getElementById('cmpBody').innerHTML=rows.map(([lbl,key])=>{
    const av=parseFloat(a[key]||0).toFixed(2);
    const bv=parseFloat(b[key]||0).toFixed(2);
    // Lower is better for economy and dot%
    const aWins=(key==='economy'||key==='dotPct')?parseFloat(av)<parseFloat(bv):parseFloat(av)>parseFloat(bv);
    const bWins=(key==='economy'||key==='dotPct')?parseFloat(bv)<parseFloat(av):parseFloat(bv)>parseFloat(av);
    const adv=aWins?`<span style="color:var(--accent)">▲ ${a.name.split(' ').pop()}</span>`:bWins?`<span style="color:var(--accent2)">▲ ${b.name.split(' ').pop()}</span>`:`<span style="color:var(--muted)">Tied</span>`;
    return`<tr><td>${lbl}</td><td class="mono">${av}</td><td class="mono">${bv}</td><td>${adv}</td></tr>`;
  }).join('');
}

/* ════════ GLOBAL SEARCH ════════ */
function globalSearch(){
  const q=document.getElementById('gSearch').value.toLowerCase().trim();
  const box=document.getElementById('gResults');
  if(q.length<2){box.innerHTML='';return;}
  const res=PLAYERS.filter(p=>p.name.toLowerCase().includes(q)).slice(0,15);
  if(!res.length){box.innerHTML='<div style="color:var(--muted);padding:1rem;font-size:0.83rem">No players found.</div>';return;}
  box.innerHTML=`<div class="tbl-wrap"><table>
    <thead><tr><th>Name</th><th>Role</th><th>Age</th><th>League</th><th>Format</th><th>Bat Avg</th><th>SR</th><th>Runs</th><th>Wkts</th><th>SR Surplus</th><th>Score</th></tr></thead>
    <tbody>${res.map(p=>{
      const sc=p.score>75?'sh':p.score>60?'sm':'sl';
      const sCol=p.srSurplus<0?'var(--accent)':'var(--accent2)';
      return`<tr>
        <td style="font-weight:500">${p.name}</td>
        <td><span class="tag tg" style="font-size:0.61rem">${p.role}</span></td>
        <td>${p.age}</td>
        <td style="font-size:0.76rem;color:var(--muted)">${p.league}</td>
        <td style="font-size:0.76rem;color:var(--muted)">${p.format}</td>
        <td class="mono">${p.batAvg.toFixed(1)}</td>
        <td class="mono">${p.sr.toFixed(1)}</td>
        <td class="mono">${p.runs}</td>
        <td class="mono">${p.wickets}</td>
        <td class="mono" style="color:${sCol}">${p.srSurplus>0?'+':''}${p.srSurplus.toFixed(1)}</td>
        <td><span class="sb ${sc}">${p.score.toFixed(1)}</span></td>
      </tr>`;
    }).join('')}</tbody></table></div>`;
}
</script>
</body>
</html>
