# Client-Onboarding-Report
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Classview.ai — Client Onboarding Tracker</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600;700&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --bg:#0F171F;
    --bg-dot: rgba(242,239,228,0.035);
    --surface:#19232D;
    --surface-2:#1F2A35;
    --border:#2B3844;
    --border-soft:#243039;
    --ink:#F2EFE4;
    --ink-dim:#96A6B2;
    --ink-faint:#5C6C78;
    --teal:#5FE0C4;
    --teal-dim: rgba(95,224,196,0.14);
    --green:#5FC98A;
    --green-dim: rgba(95,201,138,0.14);
    --amber:#E8B84B;
    --amber-dim: rgba(232,184,75,0.14);
    --red:#E3766F;
    --red-dim: rgba(227,118,111,0.14);
    --blue:#6AA3E8;
    --blue-dim: rgba(106,163,232,0.14);
    --grey:#8FA0AC;
    --grey-dim: rgba(143,160,172,0.14);
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:
      radial-gradient(circle at 1px 1px, var(--bg-dot) 1px, transparent 1.6px) 0 0/22px 22px,
      var(--bg);
    color:var(--ink);
    font-family:'Inter',sans-serif;
    -webkit-font-smoothing:antialiased;
    min-height:100vh;
  }
  .mono{font-family:'IBM Plex Mono',monospace;}
  .display{font-family:'Space Grotesk',sans-serif;}

  .wrap{max-width:1280px;margin:0 auto;padding:32px 28px 80px;}

  /* ---------- Header ---------- */
  .topbar{
    display:flex;justify-content:space-between;align-items:flex-end;
    padding-bottom:20px;margin-bottom:28px;
    border-bottom:1px dashed var(--border);
    gap:20px;flex-wrap:wrap;
  }
  .brand-eyebrow{
    font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:.14em;
    text-transform:uppercase;color:var(--teal);margin:0 0 8px;
  }
  .brand-title{
    font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:30px;
    margin:0;letter-spacing:-0.01em;
  }
  .brand-sub{color:var(--ink-dim);font-size:13.5px;margin:6px 0 0;max-width:520px;line-height:1.5;}
  .topbar-right{text-align:right;font-family:'IBM Plex Mono',monospace;font-size:11.5px;color:var(--ink-faint);}
  .topbar-right .updated-dot{display:inline-block;width:6px;height:6px;border-radius:50%;background:var(--green);margin-right:6px;box-shadow:0 0 0 3px var(--green-dim);}

  /* ---------- KPI hero ---------- */
  .kpi-row{
    display:grid;grid-template-columns:repeat(6,1fr);gap:12px;margin-bottom:28px;
  }
  .kpi-card{
    background:var(--surface);border:1px solid var(--border-soft);border-radius:10px;
    padding:16px 16px 14px;position:relative;overflow:hidden;
  }
  .kpi-card .bar{position:absolute;left:0;top:0;bottom:0;width:3px;}
  .kpi-label{font-size:10.5px;text-transform:uppercase;letter-spacing:.08em;color:var(--ink-faint);margin:0 0 10px;font-family:'IBM Plex Mono',monospace;}
  .kpi-value{font-family:'Space Grotesk',sans-serif;font-weight:700;font-size:30px;line-height:1;margin:0;}
  .kpi-foot{font-size:11.5px;color:var(--ink-dim);margin-top:8px;}

  /* ---------- Section shell ---------- */
  .panel{
    background:var(--surface);border:1px solid var(--border-soft);border-radius:12px;
    padding:20px 22px 22px;
  }
  .panel-title{
    font-family:'Space Grotesk',sans-serif;font-weight:600;font-size:15px;margin:0 0 3px;
    display:flex;align-items:center;gap:8px;
  }
  .panel-sub{font-size:12px;color:var(--ink-faint);margin:0 0 18px;}

  .row-3{display:grid;grid-template-columns:1.1fr 1.1fr 1.4fr;gap:14px;margin-bottom:14px;align-items:stretch;}

  /* status/agreement bars */
  .stat-list{display:flex;flex-direction:column;gap:12px;}
  .stat-item{display:flex;flex-direction:column;gap:5px;}
  .stat-item-top{display:flex;justify-content:space-between;font-size:12.5px;}
  .stat-item-name{display:flex;align-items:center;gap:7px;color:var(--ink);}
  .swatch{width:8px;height:8px;border-radius:2px;display:inline-block;}
  .stat-item-count{font-family:'IBM Plex Mono',monospace;color:var(--ink-dim);}
  .track{height:7px;border-radius:4px;background:var(--surface-2);overflow:hidden;}
  .fill{height:100%;border-radius:4px;}

  /* region tally */
  .region-list{display:flex;flex-direction:column;gap:9px;}
  .region-row{display:grid;grid-template-columns:120px 1fr 30px;align-items:center;gap:10px;}
  .region-name{font-size:12.5px;color:var(--ink-dim);}
  .region-track{height:14px;background:var(--surface-2);border-radius:3px;overflow:hidden;position:relative;}
  .region-fill{height:100%;background:repeating-linear-gradient(90deg, var(--teal) 0 3px, transparent 3px 6px);opacity:.85;border-radius:3px;}
  .region-count{font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--ink);text-align:right;}

  /* ---------- attention row ---------- */
  .attention-row{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px;}
  .flag-list{list-style:none;margin:0;padding:0;display:flex;flex-direction:column;gap:10px;max-height:270px;overflow-y:auto;}
  .flag-item{
    display:flex;justify-content:space-between;gap:12px;padding:10px 12px;border-radius:8px;
    background:var(--surface-2);border:1px solid var(--border-soft);
  }
  .flag-item .fname{font-size:13px;font-weight:600;color:var(--ink);}
  .flag-item .fcity{font-size:11px;color:var(--ink-faint);margin-top:2px;}
  .flag-item .fnote{font-size:11.5px;color:var(--ink-dim);margin-top:4px;max-width:340px;}
  .flag-tag{
    font-family:'IBM Plex Mono',monospace;font-size:10px;letter-spacing:.04em;
    padding:3px 8px;border-radius:20px;height:fit-content;white-space:nowrap;
  }

  /* ---------- table ---------- */
  .table-section{margin-top:14px;}
  .table-controls{display:flex;gap:10px;margin-bottom:16px;flex-wrap:wrap;align-items:center;}
  .search-input{
    background:var(--surface-2);border:1px solid var(--border);color:var(--ink);
    padding:9px 12px;border-radius:8px;font-size:13px;font-family:'Inter',sans-serif;
    flex:1;min-width:200px;outline:none;
  }
  .search-input::placeholder{color:var(--ink-faint);}
  .search-input:focus{border-color:var(--teal);}
  .filter-chip{
    background:var(--surface-2);border:1px solid var(--border);color:var(--ink-dim);
    padding:8px 13px;border-radius:20px;font-size:12px;cursor:pointer;user-select:none;
    font-family:'IBM Plex Mono',monospace;transition:all .12s ease;white-space:nowrap;
  }
  .filter-chip:hover{border-color:var(--teal);color:var(--ink);}
  .filter-chip.active{background:var(--teal-dim);border-color:var(--teal);color:var(--teal);}
  .table-count{font-family:'IBM Plex Mono',monospace;font-size:11.5px;color:var(--ink-faint);margin-left:auto;}

  table{width:100%;border-collapse:collapse;font-size:12.5px;}
  thead th{
    text-align:left;font-family:'IBM Plex Mono',monospace;font-size:10.5px;text-transform:uppercase;
    letter-spacing:.06em;color:var(--ink-faint);padding:9px 10px;border-bottom:1px solid var(--border);
    cursor:pointer;user-select:none;white-space:nowrap;
  }
  thead th:hover{color:var(--teal);}
  tbody td{padding:11px 10px;border-bottom:1px solid var(--border-soft);vertical-align:top;}
  tbody tr:hover{background:var(--surface-2);}
  .school-name{font-weight:600;color:var(--ink);}
  .school-city{color:var(--ink-faint);font-size:11.5px;margin-top:2px;}
  .badge{
    display:inline-block;font-family:'IBM Plex Mono',monospace;font-size:10.5px;
    padding:3px 9px;border-radius:20px;white-space:nowrap;
  }
  .class-cell{font-family:'IBM Plex Mono',monospace;color:var(--ink-dim);}
  .class-cell b{color:var(--ink);}
  .poc-name{color:var(--ink-dim);}
  .poc-contact{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--ink-faint);margin-top:2px;}
  .remark-cell{color:var(--ink-dim);font-size:11.5px;max-width:230px;}
  .call-flag{color:var(--amber);font-size:10.5px;font-family:'IBM Plex Mono',monospace;margin-top:3px;}

  footer{margin-top:34px;padding-top:16px;border-top:1px dashed var(--border);
    display:flex;justify-content:space-between;color:var(--ink-faint);font-size:11px;font-family:'IBM Plex Mono',monospace;flex-wrap:wrap;gap:8px;}

  @media (max-width: 980px){
    .kpi-row{grid-template-columns:repeat(3,1fr);}
    .row-3{grid-template-columns:1fr;}
    .attention-row{grid-template-columns:1fr;}
  }
  @media (max-width: 560px){
    .kpi-row{grid-template-columns:repeat(2,1fr);}
    .wrap{padding:20px 14px 60px;}
  }
  ::-webkit-scrollbar{width:8px;height:8px;}
  ::-webkit-scrollbar-thumb{background:var(--border);border-radius:4px;}
</style>
</head>
<body>
<div class="wrap">

  <div class="topbar">
    <div>
      <p class="brand-eyebrow">Classview.ai · Client Success</p>
      <h1 class="brand-title">Client Onboarding Tracker</h1>
      <p class="brand-sub">Live status of every school in the onboarding pipeline — agreements, classroom hardware installs, and open follow-ups, in one view for stakeholders.</p>
    </div>
    <div class="topbar-right">
      <div><span class="updated-dot"></span>Source: Client Dashboard Classview.ai</div>
      <div style="margin-top:4px;">39 schools tracked</div>
    </div>
  </div>

  <div class="kpi-row" id="kpiRow"></div>

  <div class="row-3">
    <div class="panel">
      <p class="panel-title">Account status</p>
      <p class="panel-sub">Where each client sits today</p>
      <div class="stat-list" id="statusStats"></div>
    </div>
    <div class="panel">
      <p class="panel-title">Agreement type</p>
      <p class="panel-sub">Commercial stage per client</p>
      <div class="stat-list" id="agreementStats"></div>
    </div>
    <div class="panel">
      <p class="panel-title">Schools by state</p>
      <p class="panel-sub">Geographic footprint</p>
      <div class="region-list" id="regionStats"></div>
    </div>
  </div>

  <div class="attention-row">
    <div class="panel">
      <p class="panel-title">📞 Needs a follow-up call</p>
      <p class="panel-sub">Flagged by Prashant Sir — awaiting outreach or agreement close</p>
      <ul class="flag-list" id="followUpList"></ul>
    </div>
    <div class="panel">
      <p class="panel-title">⚠️ Hardware &amp; account flags</p>
      <p class="panel-sub">Faults, removals, and at-risk installs to action</p>
      <ul class="flag-list" id="issueList"></ul>
    </div>
  </div>

  <div class="panel table-section">
    <p class="panel-title">All clients</p>
    <p class="panel-sub">Search or filter the full onboarding list</p>
    <div class="table-controls">
      <input type="text" class="search-input" id="searchInput" placeholder="Search school, city, or POC…">
      <div class="filter-chip active" data-filter="all">All</div>
      <div class="filter-chip" data-filter="Active">Active</div>
      <div class="filter-chip" data-filter="Hardware Installation">Installing</div>
      <div class="filter-chip" data-filter="In-Active">In-active</div>
      <div class="filter-chip" data-filter="Drop-Out">Drop-out</div>
      <div class="filter-chip" data-filter="In Discussion">In discussion</div>
      <span class="table-count" id="tableCount"></span>
    </div>
    <div style="overflow-x:auto;">
      <table>
        <thead>
          <tr>
            <th data-key="name">School</th>
            <th data-key="state">State</th>
            <th data-key="agreement">Agreement</th>
            <th data-key="status">Status</th>
            <th data-key="ground">Classrooms</th>
            <th data-key="hardware">Hardware</th>
            <th data-key="poc">POC</th>
            <th data-key="remark">Remark</th>
          </tr>
        </thead>
        <tbody id="tableBody"></tbody>
      </table>
    </div>
  </div>

  <footer>
    <span>Classview.ai internal dashboard — for stakeholder review</span>
    <span id="genDate"></span>
  </footer>

</div>

<script>
// ---------------------------------------------------------------
// Data — transcribed from "Client Dashboard Classview.ai" sheet
// ---------------------------------------------------------------
const clients = [
 {no:1,name:"The Sirsa School",city:"Sirsa",state:"Haryana",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Jashan",contact:"9812584024",agreed:13,ground:17,hardware:"Installed by School",issue:"",remark:""},
 {no:2,name:"Khaitan Public School",city:"Ghaziabad",state:"Uttar Pradesh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Mr Sandeep Sir",contact:"9045355139",agreed:16,ground:31,hardware:"Installed by School",issue:"",remark:""},
 {no:3,name:"Khaitan World School",city:"Ghaziabad",state:"Uttar Pradesh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Mr Jitendra Sir",contact:"8920220659",agreed:8,ground:9,hardware:"Installed by School",issue:"",remark:""},
 {no:4,name:"Karnal International School",city:"Karnal",state:"Haryana",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Ankit",contact:"9499108880",agreed:4,ground:4,hardware:"Installed",issue:"",remark:""},
 {no:5,name:"The Genesis School",city:"Noida",state:"Uttar Pradesh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Ayush",contact:"7905270187",agreed:6,ground:6,hardware:"Installed",issue:"",remark:""},
 {no:6,name:"Genesis International School",city:"Noida",state:"Uttar Pradesh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Mohit",contact:"8950045461",agreed:4,ground:4,hardware:"Installed",issue:"",remark:""},
 {no:7,name:"Genesis Classes - Karnal",city:"Karnal",state:"Haryana",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"",contact:"",agreed:6,ground:6,hardware:"Installed",issue:"",remark:""},
 {no:8,name:"Genesis Kurukshetra",city:"Kurukshetra",state:"Haryana",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"",contact:"",agreed:4,ground:4,hardware:"Installed",issue:"",remark:""},
 {no:9,name:"Genesis Panipath",city:"Panipat",state:"Haryana",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"",contact:"",agreed:4,ground:4,hardware:"Issue",issue:"3 out of 4 cameras are not working — visit requested by Pardeep Sir.",remark:""},
 {no:10,name:"Genesis Kaithal",city:"Kaithal",state:"Haryana",followUp:true,agreement:"Unsigned Agreement",status:"Active",poc:"",contact:"",agreed:4,ground:4,hardware:"Installed",issue:"",remark:"Agreement signing discussion"},
 {no:11,name:"Genesis Shamli",city:"Shamli",state:"Uttar Pradesh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"",contact:"",agreed:2,ground:2,hardware:"Installed",issue:"",remark:""},
 {no:12,name:"BIT Global",city:"Meerut",state:"Uttar Pradesh",followUp:true,agreement:"Signed Agreement",status:"Active",poc:"Vipin Pal",contact:"8881113716",agreed:10,ground:10,hardware:"Installed",issue:"",remark:"This has to be closed"},
 {no:13,name:"DPS Rajnagar",city:"Ghaziabad",state:"Uttar Pradesh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Deepanshu Sir",contact:"8750042888",agreed:1,ground:1,hardware:"Installed",issue:"",remark:""},
 {no:14,name:"KPS Kamal Vihar, Dunda, Raipur",city:"Raipur",state:"Chhattisgarh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"R Dixit",contact:"88390 48169",agreed:7,ground:7,hardware:"Installed",issue:"",remark:""},
 {no:15,name:"Jindal World School (Raipur)",city:"Raipur",state:"Chhattisgarh",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Roshan",contact:"8839200216",agreed:2,ground:2,hardware:"Installed",issue:"",remark:""},
 {no:16,name:"Aakash Institute",city:"Delhi",state:"Delhi",followUp:true,agreement:"Paid pilot",status:"Active",poc:"",contact:"",agreed:null,ground:null,hardware:"Only SaaS",issue:"",remark:"Agreement signing discussion"},
 {no:17,name:"DAV - Chennai Gopalpuram",city:"Gopalapuram, Chennai",state:"Tamil Nadu",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Ravidran",contact:"8667528424",agreed:1,ground:1,hardware:"Installed",issue:"",remark:""},
 {no:18,name:"DAV - Chennai Mogappair",city:"Mogappair, Chennai",state:"Tamil Nadu",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Ravidran",contact:"8667528424",agreed:1,ground:1,hardware:"Installed",issue:"",remark:""},
 {no:19,name:"DAV - Chennai Pallikaranai",city:"Pallikaranai, Chennai",state:"Tamil Nadu",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"Ravidran",contact:"8667528424",agreed:1,ground:1,hardware:"Installed",issue:"",remark:""},
 {no:20,name:"Phoenix - Vadodara",city:"Vadodara",state:"Gujarat",followUp:true,agreement:"Unsigned Agreement",status:"Active",poc:"Ruchiraj",contact:"9913646494",agreed:9,ground:10,hardware:"Installed",issue:"",remark:"Agreement signing discussion"},
 {no:21,name:"Prakriti School (IB Board)",city:"Noida",state:"Uttar Pradesh",followUp:false,agreement:"Free pilot",status:"Active",poc:"Krishna",contact:"7567312880",agreed:2,ground:2,hardware:"Installed",issue:"",remark:""},
 {no:22,name:"Holy Child Public School (Rewari)",city:"Rewari",state:"Haryana",followUp:false,agreement:"Free pilot",status:"Active",poc:"",contact:"",agreed:1,ground:1,hardware:"Installed",issue:"",remark:"Agreement signing discussion"},
 {no:23,name:"Jesus' Sacred Heart (Ludhiana)",city:"Ludhiana",state:"Punjab",followUp:true,agreement:"Paid pilot",status:"Active",poc:"",contact:"",agreed:1,ground:1,hardware:"Installed",issue:"",remark:"Agreement signing discussion"},
 {no:24,name:"Seekers - Trichy",city:"Tiruchirappalli",state:"Tamil Nadu",followUp:true,agreement:"Paid pilot",status:"Active",poc:"Gowtham",contact:"8754586268",agreed:1,ground:1,hardware:"Installed",issue:"",remark:"Pilot completed / agreement signing discussion"},
 {no:25,name:"Shri Kanwartara Public HSS - Mandaleshwar",city:"Mandleshwar",state:"Madhya Pradesh",followUp:false,agreement:"Free pilot",status:"In-Active",poc:"Yajvendra",contact:"9753330433",agreed:3,ground:null,hardware:"Installed",issue:"Internet issue — hardware to be removed if not fixed.",remark:""},
 {no:26,name:"Sitare University",city:"Sarhol",state:"Haryana",followUp:false,agreement:"Signed Agreement",status:"Active",poc:"",contact:"",agreed:5,ground:5,hardware:"Installed",issue:"",remark:""},
 {no:27,name:"Ekoching",city:"Ahmedabad",state:"Gujarat",followUp:true,agreement:"Paid pilot",status:"Drop-Out",poc:"",contact:"",agreed:1,ground:1,hardware:"Installed",issue:"Hardware to be removed.",remark:""},
 {no:28,name:"Agresen Vidya Mandir",city:"Chhatrapati Sambhajinagar",state:"Maharashtra",followUp:true,agreement:"Paid pilot",status:"Active",poc:"",contact:"",agreed:1,ground:1,hardware:"Installed",issue:"",remark:"Agreement signing discussion"},
 {no:29,name:"Vedam World School",city:"Lucknow",state:"Uttar Pradesh",followUp:false,agreement:"Free pilot",status:"Active",poc:"",contact:"",agreed:1,ground:1,hardware:"Installed",issue:"",remark:""},
 {no:30,name:"Shraddha Children Academy",city:"Chennai (Padur, Kottivakkam, Thoraipakkam)",state:"Tamil Nadu",followUp:false,agreement:"—",status:"Hardware Installation",poc:"Manimarank",contact:"7299561367",agreed:null,ground:null,hardware:"In-Progress",issue:"",remark:""},
 {no:31,name:"Akal Academy",city:"21 schools across HP / Punjab / Haryana",state:"Multi-state",followUp:false,agreement:"—",status:"Hardware Installation",poc:"",contact:"",agreed:null,ground:null,hardware:"In-Progress",issue:"",remark:""},
 {no:32,name:"Nath Valley",city:"Chhatrapati Sambhajinagar",state:"Maharashtra",followUp:false,agreement:"—",status:"Hardware Installation",poc:"",contact:"",agreed:null,ground:null,hardware:"In-Progress",issue:"",remark:""},
 {no:33,name:"Ankur International (Ahmedabad)",city:"Ahmedabad",state:"Gujarat",followUp:false,agreement:"Free pilot",status:"Drop-Out",poc:"",contact:"",agreed:null,ground:null,hardware:"Uninstalled",issue:"Hardware uninstall / pickup pending.",remark:""},
 {no:34,name:"Sankalp International (Ahmedabad)",city:"Ahmedabad",state:"Gujarat",followUp:false,agreement:"—",status:"Hardware Installation",poc:"Yash Jani",contact:"6359059003",agreed:null,ground:null,hardware:"In-Progress",issue:"",remark:""},
 {no:35,name:"Gian Jyoti (Mohali)",city:"Mohali",state:"Punjab",followUp:false,agreement:"—",status:"Hardware Installation",poc:"Meharbir",contact:"8284989698",agreed:null,ground:null,hardware:"In-Progress",issue:"",remark:""},
 {no:36,name:"Lawrence Public School (Jammu)",city:"Sidhra, Jammu",state:"Jammu & Kashmir",followUp:true,agreement:"—",status:"Hardware Installation",poc:"",contact:"",agreed:null,ground:null,hardware:"In-Progress",issue:"",remark:"Camera installation discussion with owner"},
 {no:37,name:"DPS Dehradun",city:"Dehradun",state:"Uttarakhand",followUp:false,agreement:"—",status:"Hardware Installation",poc:"",contact:"",agreed:null,ground:null,hardware:"In-Progress",issue:"",remark:""},
 {no:38,name:"Geeks for Geeks",city:"Noida",state:"Uttar Pradesh",followUp:true,agreement:"—",status:"In Discussion",poc:"",contact:"",agreed:null,ground:null,hardware:"—",issue:"",remark:"Agreement signing discussion"},
 {no:39,name:"RSV Bikaner",city:"Bikaner",state:"Rajasthan",followUp:true,agreement:"—",status:"In Discussion",poc:"",contact:"",agreed:null,ground:null,hardware:"—",issue:"",remark:"Agreement signing discussion"},
];

const STATUS_COLOR = {
  "Active":"var(--green)", "In-Active":"var(--amber)", "Drop-Out":"var(--red)",
  "Hardware Installation":"var(--blue)", "In Discussion":"var(--grey)"
};
const STATUS_DIM = {
  "Active":"var(--green-dim)", "In-Active":"var(--amber-dim)", "Drop-Out":"var(--red-dim)",
  "Hardware Installation":"var(--blue-dim)", "In Discussion":"var(--grey-dim)"
};
const AGR_COLOR = {
  "Signed Agreement":"var(--green)", "Unsigned Agreement":"var(--amber)",
  "Paid pilot":"var(--teal)", "Free pilot":"var(--blue)", "—":"var(--grey)"
};
const AGR_DIM = {
  "Signed Agreement":"var(--green-dim)", "Unsigned Agreement":"var(--amber-dim)",
  "Paid pilot":"var(--teal-dim)", "Free pilot":"var(--blue-dim)", "—":"var(--grey-dim)"
};

// ---------------------------------------------------------------
// KPI computation
// ---------------------------------------------------------------
const total = clients.length;
const activeCount = clients.filter(c=>c.status==="Active").length;
const pipelineCount = clients.filter(c=>c.status==="Hardware Installation").length;
const dropoutCount = clients.filter(c=>c.status==="Drop-Out").length;
const followUpCount = clients.filter(c=>c.followUp).length;
const issueCount = clients.filter(c=>c.issue).length;
const classroomsGround = clients.reduce((s,c)=>s+(c.ground||0),0);
const classroomsAgreed = clients.reduce((s,c)=>s+(c.agreed||0),0);

const kpis = [
  {label:"Total schools", value:total, foot:"in the tracker", color:"var(--teal)"},
  {label:"Active accounts", value:activeCount, foot:`${Math.round(activeCount/total*100)}% of pipeline`, color:"var(--green)"},
  {label:"Installing hardware", value:pipelineCount, foot:"pre-launch install stage", color:"var(--blue)"},
  {label:"Classrooms live", value:classroomsGround, foot:`vs ${classroomsAgreed} contracted`, color:"var(--teal)"},
  {label:"Calls needed", value:followUpCount, foot:"flagged by Prashant Sir", color:"var(--amber)"},
  {label:"Open flags", value:issueCount+dropoutCount, foot:`${issueCount} hardware · ${dropoutCount} drop-out`, color:"var(--red)"},
];
document.getElementById('kpiRow').innerHTML = kpis.map(k=>`
  <div class="kpi-card">
    <div class="bar" style="background:${k.color}"></div>
    <p class="kpi-label">${k.label}</p>
    <p class="kpi-value">${k.value}</p>
    <p class="kpi-foot">${k.foot}</p>
  </div>
`).join('');

// ---------------------------------------------------------------
// Status breakdown
// ---------------------------------------------------------------
function buildStatList(counts, colorMap, dimMap, containerId){
  const max = Math.max(...Object.values(counts));
  const html = Object.entries(counts).map(([k,v])=>`
    <div class="stat-item">
      <div class="stat-item-top">
        <span class="stat-item-name"><span class="swatch" style="background:${colorMap[k]}"></span>${k}</span>
        <span class="stat-item-count">${v}</span>
      </div>
      <div class="track"><div class="fill" style="width:${(v/max*100)}%;background:${colorMap[k]}"></div></div>
    </div>
  `).join('');
  document.getElementById(containerId).innerHTML = html;
}

const statusCounts = {};
clients.forEach(c=>statusCounts[c.status]=(statusCounts[c.status]||0)+1);
buildStatList(statusCounts, STATUS_COLOR, STATUS_DIM, 'statusStats');

const agreementCounts = {};
clients.forEach(c=>agreementCounts[c.agreement]=(agreementCounts[c.agreement]||0)+1);
buildStatList(agreementCounts, AGR_COLOR, AGR_DIM, 'agreementStats');

// ---------------------------------------------------------------
// Region tally
// ---------------------------------------------------------------
const stateCounts = {};
clients.forEach(c=>stateCounts[c.state]=(stateCounts[c.state]||0)+1);
const sortedStates = Object.entries(stateCounts).sort((a,b)=>b[1]-a[1]);
const maxState = sortedStates[0][1];
document.getElementById('regionStats').innerHTML = sortedStates.map(([state,count])=>`
  <div class="region-row">
    <span class="region-name">${state}</span>
    <div class="region-track"><div class="region-fill" style="width:${(count/maxState*100)}%"></div></div>
    <span class="region-count">${count}</span>
  </div>
`).join('');

// ---------------------------------------------------------------
// Follow-up + issue lists
// ---------------------------------------------------------------
document.getElementById('followUpList').innerHTML = clients.filter(c=>c.followUp).map(c=>`
  <li class="flag-item">
    <div>
      <div class="fname">${c.name}</div>
      <div class="fcity">${c.city}, ${c.state}</div>
      ${c.remark?`<div class="fnote">${c.remark}</div>`:''}
    </div>
    <span class="flag-tag" style="background:${STATUS_DIM[c.status]};color:${STATUS_COLOR[c.status]}">${c.status}</span>
  </li>
`).join('') || '<li class="flag-item">No open follow-ups 🎉</li>';

document.getElementById('issueList').innerHTML = clients.filter(c=>c.issue).map(c=>`
  <li class="flag-item">
    <div>
      <div class="fname">${c.name}</div>
      <div class="fcity">${c.city}, ${c.state}</div>
      <div class="fnote">${c.issue}</div>
    </div>
    <span class="flag-tag" style="background:${STATUS_DIM[c.status]};color:${STATUS_COLOR[c.status]}">${c.status}</span>
  </li>
`).join('') || '<li class="flag-item">No open hardware flags 🎉</li>';

// ---------------------------------------------------------------
// Table
// ---------------------------------------------------------------
let activeFilter = 'all';
let sortKey = null, sortDir = 1;

function classroomLabel(c){
  if(c.agreed==null && c.ground==null) return '—';
  return `<span class="class-cell"><b>${c.ground ?? '–'}</b> / ${c.agreed ?? '–'}</span>`;
}

function renderTable(){
  const q = document.getElementById('searchInput').value.trim().toLowerCase();
  let rows = clients.filter(c=>{
    const matchesFilter = activeFilter==='all' || c.status===activeFilter;
    const hay = `${c.name} ${c.city} ${c.state} ${c.poc}`.toLowerCase();
    return matchesFilter && hay.includes(q);
  });

  if(sortKey){
    rows = [...rows].sort((a,b)=>{
      let va = sortKey==='ground' ? (a.ground??-1) : (a[sortKey]||'');
      let vb = sortKey==='ground' ? (b.ground??-1) : (b[sortKey]||'');
      if(typeof va === 'string') va = va.toLowerCase();
      if(typeof vb === 'string') vb = vb.toLowerCase();
      if(va<vb) return -1*sortDir;
      if(va>vb) return 1*sortDir;
      return 0;
    });
  }

  document.getElementById('tableCount').textContent = `${rows.length} of ${total} schools`;

  document.getElementById('tableBody').innerHTML = rows.map(c=>`
    <tr>
      <td>
        <div class="school-name">${c.name}</div>
        <div class="school-city">${c.city}</div>
      </td>
      <td>${c.state}</td>
      <td><span class="badge" style="background:${AGR_DIM[c.agreement]};color:${AGR_COLOR[c.agreement]}">${c.agreement}</span></td>
      <td><span class="badge" style="background:${STATUS_DIM[c.status]};color:${STATUS_COLOR[c.status]}">${c.status}</span></td>
      <td>${classroomLabel(c)}</td>
      <td>${c.hardware}</td>
      <td>
        ${c.poc?`<div class="poc-name">${c.poc}</div>`:'<div class="poc-name">—</div>'}
        ${c.contact?`<div class="poc-contact">${c.contact}</div>`:''}
      </td>
      <td class="remark-cell">
        ${c.remark || (c.issue?'':'—')}
        ${c.followUp?'<div class="call-flag">☎ call needed</div>':''}
      </td>
    </tr>
  `).join('');
}

document.getElementById('searchInput').addEventListener('input', renderTable);
document.querySelectorAll('.filter-chip').forEach(chip=>{
  chip.addEventListener('click', ()=>{
    document.querySelectorAll('.filter-chip').forEach(c=>c.classList.remove('active'));
    chip.classList.add('active');
    activeFilter = chip.dataset.filter;
    renderTable();
  });
});
document.querySelectorAll('thead th').forEach(th=>{
  th.addEventListener('click', ()=>{
    const key = th.dataset.key;
    if(sortKey===key) sortDir *= -1; else { sortKey=key; sortDir=1; }
    renderTable();
  });
});

renderTable();
document.getElementById('genDate').textContent = 'Generated ' + new Date().toLocaleDateString('en-IN', {day:'numeric', month:'short', year:'numeric'});
</script>
</body>
</html>
