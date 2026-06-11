<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>EP Track Curriculum | The Data Foundation Class</title>
<link href="https://fonts.googleapis.com/css2?family=Alfa+Slab+One&family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root {
    --gold: #f8d618;
    --navy: #111835;
    --white: #ffffff;
    --gold-light: #fef7c3;
    --gold-mid: #fde84a;
    --navy-light: #1e2d5a;
    --navy-mid: #1a2448;
    --text-muted: #6b7a99;
    --border: #e8ecf5;
    --excel-green: #217346;
    --pbi-yellow: #f2c811;
    --section-bg: #f5f7fc;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'Inter', sans-serif;
    background: var(--white);
    color: var(--navy);
    line-height: 1.6;
  }

  /* COVER */
  .cover {
    background: var(--navy);
    color: var(--white);
    padding: 64px 48px 56px;
    position: relative;
    overflow: hidden;
  }

  .cover::before {
    content: '';
    position: absolute;
    top: -60px;
    right: -60px;
    width: 340px;
    height: 340px;
    background: var(--gold);
    opacity: 0.08;
    border-radius: 50%;
  }

  .cover::after {
    content: '';
    position: absolute;
    bottom: -80px;
    left: 30%;
    width: 220px;
    height: 220px;
    background: var(--gold);
    opacity: 0.05;
    border-radius: 50%;
  }

  .cover-top {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 48px;
  }

  .brand-dot {
    width: 10px;
    height: 10px;
    background: var(--gold);
    border-radius: 50%;
  }

  .brand-name {
    font-family: 'Alfa Slab One', serif;
    font-size: 13px;
    letter-spacing: 2px;
    color: var(--gold);
    text-transform: uppercase;
  }

  .cover-badge {
    display: inline-block;
    background: var(--gold);
    color: var(--navy);
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    padding: 6px 16px;
    border-radius: 2px;
    margin-bottom: 24px;
  }

  .cover h1 {
    font-family: 'Alfa Slab One', serif;
    font-size: 52px;
    line-height: 1.05;
    color: var(--white);
    margin-bottom: 8px;
  }

  .cover h1 span {
    color: var(--gold);
  }

  .cover-subtitle {
    font-size: 16px;
    color: rgba(255,255,255,0.6);
    margin-bottom: 48px;
    font-weight: 400;
  }

  .cover-meta {
    display: flex;
    gap: 40px;
    flex-wrap: wrap;
    border-top: 1px solid rgba(255,255,255,0.1);
    padding-top: 32px;
    position: relative;
    z-index: 1;
  }

  .meta-item label {
    display: block;
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gold);
    font-weight: 600;
    margin-bottom: 4px;
  }

  .meta-item span {
    font-size: 14px;
    color: var(--white);
    font-weight: 500;
  }

  /* TRACK OVERVIEW */
  .track-overview {
    padding: 56px 48px;
    background: var(--gold);
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 48px;
    align-items: center;
  }

  .overview-left h2 {
    font-family: 'Alfa Slab One', serif;
    font-size: 32px;
    color: var(--navy);
    line-height: 1.15;
    margin-bottom: 16px;
  }

  .overview-left p {
    font-size: 15px;
    color: var(--navy);
    opacity: 0.8;
    line-height: 1.7;
  }

  .overview-right {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
  }

  .stat-card {
    background: var(--navy);
    color: var(--white);
    padding: 24px;
    border-radius: 4px;
  }

  .stat-card .number {
    font-family: 'Alfa Slab One', serif;
    font-size: 36px;
    color: var(--gold);
    line-height: 1;
    margin-bottom: 6px;
  }

  .stat-card .label {
    font-size: 12px;
    color: rgba(255,255,255,0.6);
    letter-spacing: 1px;
    text-transform: uppercase;
  }

  /* PHASE DIVIDER */
  .phase-divider {
    display: flex;
    align-items: center;
    gap: 0;
    padding: 0 48px;
    margin: 48px 0 0;
  }

  .phase-label {
    padding: 14px 32px;
    font-family: 'Alfa Slab One', serif;
    font-size: 15px;
    letter-spacing: 1px;
    text-transform: uppercase;
  }

  .phase-excel .phase-label {
    background: var(--excel-green);
    color: var(--white);
  }

  .phase-pbi .phase-label {
    background: var(--navy);
    color: var(--gold);
  }

  .phase-line {
    flex: 1;
    height: 3px;
  }

  .phase-excel .phase-line { background: var(--excel-green); }
  .phase-pbi .phase-line { background: var(--navy); }

  .phase-days {
    padding: 14px 24px;
    font-size: 13px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .phase-excel .phase-days {
    background: #1a5c38;
    color: rgba(255,255,255,0.7);
  }

  .phase-pbi .phase-days {
    background: var(--navy-light);
    color: var(--gold);
  }

  /* DAY CARDS GRID */
  .days-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    padding: 32px 48px 48px;
  }

  .day-card {
    border-radius: 4px;
    overflow: hidden;
    border: 1px solid var(--border);
    position: relative;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
  }

  .day-card:hover {
    transform: translateY(-3px);
    box-shadow: 0 12px 32px rgba(17, 24, 53, 0.12);
  }

  .day-card.excel-card {
    border-top: 4px solid var(--excel-green);
  }

  .day-card.pbi-card {
    border-top: 4px solid var(--gold);
  }

  .day-header {
    padding: 20px 24px 16px;
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 12px;
  }

  .day-number {
    font-family: 'Alfa Slab One', serif;
    font-size: 11px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--text-muted);
  }

  .day-tag {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    padding: 4px 10px;
    border-radius: 2px;
    white-space: nowrap;
  }

  .excel-tag {
    background: #e8f5ee;
    color: var(--excel-green);
  }

  .pbi-tag {
    background: #fef9e6;
    color: #a37e00;
  }

  .day-title {
    padding: 0 24px 12px;
    font-size: 16px;
    font-weight: 700;
    color: var(--navy);
    line-height: 1.35;
  }

  .day-divider {
    height: 1px;
    background: var(--border);
    margin: 0 24px;
  }

  .day-body {
    padding: 16px 24px 20px;
  }

  .section-title {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--text-muted);
    margin-bottom: 10px;
    margin-top: 14px;
  }

  .section-title:first-child {
    margin-top: 0;
  }

  .objectives-list {
    list-style: none;
    padding: 0;
  }

  .objectives-list li {
    font-size: 13px;
    color: var(--navy);
    padding: 5px 0 5px 16px;
    position: relative;
    line-height: 1.5;
  }

  .objectives-list li::before {
    content: '';
    position: absolute;
    left: 0;
    top: 11px;
    width: 6px;
    height: 6px;
    border-radius: 50%;
  }

  .excel-card .objectives-list li::before {
    background: var(--excel-green);
  }

  .pbi-card .objectives-list li::before {
    background: var(--gold);
    border: 1px solid #c9a800;
  }

  .tools-list {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    margin-top: 4px;
  }

  .tool-tag {
    font-size: 11px;
    font-weight: 600;
    padding: 3px 10px;
    border-radius: 2px;
    background: var(--section-bg);
    color: var(--navy);
    border: 1px solid var(--border);
  }

  .deliverable-box {
    background: var(--navy);
    color: var(--white);
    padding: 12px 16px;
    border-radius: 3px;
    margin-top: 14px;
  }

  .deliverable-box .del-label {
    font-size: 9px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gold);
    font-weight: 700;
    margin-bottom: 4px;
  }

  .deliverable-box p {
    font-size: 12px;
    color: rgba(255,255,255,0.85);
    line-height: 1.5;
  }

  /* CAPSTONE CARD */
  .capstone-card {
    grid-column: span 3;
    border: none;
  }

  .capstone-inner {
    background: var(--navy);
    border-radius: 4px;
    padding: 40px 48px;
    display: grid;
    grid-template-columns: 1fr 2fr;
    gap: 48px;
    align-items: start;
  }

  .capstone-left h3 {
    font-family: 'Alfa Slab One', serif;
    font-size: 28px;
    color: var(--gold);
    line-height: 1.2;
    margin-bottom: 12px;
  }

  .capstone-left p {
    font-size: 14px;
    color: rgba(255,255,255,0.65);
    line-height: 1.7;
  }

  .capstone-right {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }

  .capstone-item {
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(248,214,24,0.2);
    border-radius: 3px;
    padding: 20px;
  }

  .capstone-item .ci-label {
    font-size: 10px;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: var(--gold);
    font-weight: 700;
    margin-bottom: 8px;
  }

  .capstone-item p {
    font-size: 13px;
    color: rgba(255,255,255,0.8);
    line-height: 1.6;
  }

  /* SKILLS OVERVIEW */
  .skills-section {
    background: var(--section-bg);
    padding: 56px 48px;
  }

  .skills-section h2 {
    font-family: 'Alfa Slab One', serif;
    font-size: 28px;
    color: var(--navy);
    margin-bottom: 8px;
  }

  .skills-section .sub {
    font-size: 14px;
    color: var(--text-muted);
    margin-bottom: 36px;
  }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
  }

  .skill-block {
    background: var(--white);
    border: 1px solid var(--border);
    border-radius: 4px;
    padding: 24px;
  }

  .skill-block .sk-num {
    font-family: 'Alfa Slab One', serif;
    font-size: 32px;
    line-height: 1;
    margin-bottom: 8px;
  }

  .excel-num { color: var(--excel-green); }
  .pbi-num { color: var(--navy); }

  .skill-block h4 {
    font-size: 14px;
    font-weight: 700;
    color: var(--navy);
    margin-bottom: 6px;
  }

  .skill-block p {
    font-size: 12px;
    color: var(--text-muted);
    line-height: 1.6;
  }

  /* FOOTER */
  .footer {
    background: var(--navy);
    padding: 40px 48px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 24px;
    flex-wrap: wrap;
  }

  .footer-brand {
    font-family: 'Alfa Slab One', serif;
    font-size: 16px;
    color: var(--white);
  }

  .footer-brand span { color: var(--gold); }

  .footer-note {
    font-size: 12px;
    color: rgba(255,255,255,0.4);
  }

  /* PRINT */
  @media print {
    .day-card:hover {
      transform: none;
      box-shadow: none;
    }
  }

  @media (max-width: 900px) {
    .cover h1 { font-size: 36px; }
    .track-overview { grid-template-columns: 1fr; }
    .days-grid { grid-template-columns: 1fr 1fr; }
    .capstone-card { grid-column: span 2; }
    .capstone-inner { grid-template-columns: 1fr; }
    .capstone-right { grid-template-columns: 1fr; }
    .skills-grid { grid-template-columns: 1fr 1fr; }
  }
</style>
</head>
<body>

<!-- COVER -->
<div class="cover">
  <div class="cover-top">
    <div class="brand-dot"></div>
    <div class="brand-name">The Digital College &nbsp;/&nbsp; Data with Miss Mailiana</div>
  </div>
  <div class="cover-badge">EP Track</div>
  <h1>Excel &amp; <span>Power BI</span><br>Curriculum</h1>
  <p class="cover-subtitle">The Data Foundation Class &mdash; 12-Day Teaching Guide</p>
  <div class="cover-meta">
    <div class="meta-item">
      <label>Duration</label>
      <span>12 Days</span>
    </div>
    <div class="meta-item">
      <label>Schedule</label>
      <span>Tue / Wed / Thu</span>
    </div>
    <div class="meta-item">
      <label>Session Time</label>
      <span>6 PM &ndash; 8 PM &nbsp;|&nbsp; 7 PM &ndash; 9 PM</span>
    </div>
    <div class="meta-item">
      <label>Prerequisite</label>
      <span>No prior experience required</span>
    </div>
  </div>
</div>

<!-- TRACK OVERVIEW -->
<div class="track-overview">
  <div class="overview-left">
    <h2>What Students Build Over 12 Days</h2>
    <p>The EP Track moves from raw spreadsheet work to interactive published dashboards. Days 1 through 6 build Excel foundations. Days 7 through 12 apply those foundations inside Power BI. Each day has a clear objective, a set of tools, and a student deliverable.</p>
  </div>
  <div class="overview-right">
    <div class="stat-card">
      <div class="number">6</div>
      <div class="label">Excel Days</div>
    </div>
    <div class="stat-card">
      <div class="number">6</div>
      <div class="label">Power BI Days</div>
    </div>
    <div class="stat-card">
      <div class="number">2</div>
      <div class="label">Capstone Projects</div>
    </div>
    <div class="stat-card">
      <div class="number">12</div>
      <div class="label">Live Sessions</div>
    </div>
  </div>
</div>


<!-- EXCEL PHASE -->
<div class="phase-divider phase-excel">
  <div class="phase-label">Phase 1 &nbsp; Excel</div>
  <div class="phase-line"></div>
  <div class="phase-days">Days 1 &ndash; 6</div>
</div>

<div class="days-grid">

  <!-- DAY 1 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 01</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Data Structure &amp; Spreadsheet Organization</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Explain what structured data is and why it matters</li>
        <li>Set up a clean, analysis-ready spreadsheet from scratch</li>
        <li>Apply consistent formatting: column headers, data types, and naming</li>
        <li>Freeze panes, use filters, and sort datasets correctly</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Freeze Panes</span>
        <span class="tool-tag">AutoFilter</span>
        <span class="tool-tag">Sort</span>
        <span class="tool-tag">Named Ranges</span>
        <span class="tool-tag">Data Validation</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A clean, formatted dataset with proper headers, consistent data types, and named ranges applied.</p>
      </div>
    </div>
  </div>

  <!-- DAY 2 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 02</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Data Cleaning &amp; Preparation</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Identify and handle duplicates, blanks, and inconsistencies</li>
        <li>Use text functions to standardize messy data</li>
        <li>Remove extra spaces and fix capitalization errors</li>
        <li>Split and merge columns using formulas and Flash Fill</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Remove Duplicates</span>
        <span class="tool-tag">TRIM / CLEAN</span>
        <span class="tool-tag">UPPER / LOWER</span>
        <span class="tool-tag">Flash Fill</span>
        <span class="tool-tag">Find &amp; Replace</span>
        <span class="tool-tag">ISNUMBER / ISBLANK</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A cleaned version of a provided raw dataset with a documented change log in a second sheet.</p>
      </div>
    </div>
  </div>

  <!-- DAY 3 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 03</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Formulas &amp; Functions for Analysis</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Write core analytical formulas from memory</li>
        <li>Use conditional functions to segment data by criteria</li>
        <li>Look up values across tables using VLOOKUP and XLOOKUP</li>
        <li>Nest functions to solve multi-step problems</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">SUM / AVERAGE / COUNT</span>
        <span class="tool-tag">IF / IFS</span>
        <span class="tool-tag">SUMIF / COUNTIF</span>
        <span class="tool-tag">VLOOKUP</span>
        <span class="tool-tag">XLOOKUP</span>
        <span class="tool-tag">INDEX / MATCH</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A formula sheet solving 8 business analysis tasks using conditional and lookup functions on a sales dataset.</p>
      </div>
    </div>
  </div>

  <!-- DAY 4 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 04</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Pivot Tables &amp; Data Summarization</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Build a pivot table from a raw dataset in under 5 minutes</li>
        <li>Group, filter, and sort pivot data to answer business questions</li>
        <li>Use calculated fields to add derived metrics</li>
        <li>Refresh pivot tables as data updates</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">PivotTable</span>
        <span class="tool-tag">PivotChart</span>
        <span class="tool-tag">Slicers</span>
        <span class="tool-tag">Group Field</span>
        <span class="tool-tag">Calculated Field</span>
        <span class="tool-tag">Value Field Settings</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>3 pivot tables answering specific business questions, with slicers added for interactive filtering.</p>
      </div>
    </div>
  </div>

  <!-- DAY 5 -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 05</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Creating Charts &amp; Visual Reports</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Choose the right chart type for each data story</li>
        <li>Format charts for clarity: labels, titles, colors, and gridlines</li>
        <li>Build combo charts and secondary axes</li>
        <li>Apply conditional formatting to highlight key data points</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Bar / Column Charts</span>
        <span class="tool-tag">Line Charts</span>
        <span class="tool-tag">Pie / Donut</span>
        <span class="tool-tag">Combo Charts</span>
        <span class="tool-tag">Sparklines</span>
        <span class="tool-tag">Conditional Formatting</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A visual report sheet with 4 formatted charts and conditional formatting applied to a KPI summary table.</p>
      </div>
    </div>
  </div>

  <!-- DAY 6 CAPSTONE -->
  <div class="day-card excel-card">
    <div class="day-header">
      <div class="day-number">Day 06</div>
      <div class="day-tag excel-tag">Excel</div>
    </div>
    <div class="day-title">Dashboard Creation &mdash; Excel Capstone</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Design a single-page Excel dashboard combining pivot tables and charts</li>
        <li>Add slicers that control multiple visuals at once</li>
        <li>Apply professional formatting: no gridlines, consistent color palette</li>
        <li>Present the dashboard and explain each insight to the class</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">All Previous Tools</span>
        <span class="tool-tag">Slicer Connections</span>
        <span class="tool-tag">Camera Tool</span>
        <span class="tool-tag">Page Layout View</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A complete Excel dashboard on a real business dataset, ready for screenshot and posting to LinkedIn.</p>
      </div>
    </div>
  </div>

</div>


<!-- POWER BI PHASE -->
<div class="phase-divider phase-pbi">
  <div class="phase-label">Phase 2 &nbsp; Power BI</div>
  <div class="phase-line"></div>
  <div class="phase-days">Days 7 &ndash; 12</div>
</div>

<div class="days-grid">

  <!-- DAY 7 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 07</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Introduction to the Power BI Interface</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Navigate the Report, Data, and Model views confidently</li>
        <li>Understand the difference between Power BI Desktop and Power BI Service</li>
        <li>Connect to an Excel or CSV file as a first data source</li>
        <li>Add a basic visual to a blank report canvas</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Power BI Desktop</span>
        <span class="tool-tag">Report View</span>
        <span class="tool-tag">Data View</span>
        <span class="tool-tag">Model View</span>
        <span class="tool-tag">Get Data</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A Power BI file with one loaded table and two basic visuals placed on the report canvas.</p>
      </div>
    </div>
  </div>

  <!-- DAY 8 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 08</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Importing &amp; Transforming Data</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Use Power Query to clean and reshape data before loading</li>
        <li>Rename columns, change data types, and remove unnecessary rows</li>
        <li>Append and merge queries from multiple sources</li>
        <li>Apply transformations that automatically rerun on data refresh</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Power Query Editor</span>
        <span class="tool-tag">Remove Columns</span>
        <span class="tool-tag">Change Type</span>
        <span class="tool-tag">Merge Queries</span>
        <span class="tool-tag">Append Queries</span>
        <span class="tool-tag">Applied Steps</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A cleaned, transformed dataset loaded into Power BI with documented Applied Steps visible in Power Query.</p>
      </div>
    </div>
  </div>

  <!-- DAY 9 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 09</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Data Modeling Basics</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Define relationships between tables in the Model view</li>
        <li>Explain the difference between one-to-many and many-to-many relationships</li>
        <li>Write basic DAX measures: SUM, COUNT, CALCULATE</li>
        <li>Create a Date table and connect it to your data</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Model View</span>
        <span class="tool-tag">Relationships</span>
        <span class="tool-tag">DAX: SUM</span>
        <span class="tool-tag">DAX: CALCULATE</span>
        <span class="tool-tag">DAX: COUNTROWS</span>
        <span class="tool-tag">Date Table</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A data model with at least 2 related tables, a Date table, and 3 DAX measures added to the field list.</p>
      </div>
    </div>
  </div>

  <!-- DAY 10 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 10</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Creating Interactive Dashboards</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Build a multi-visual dashboard page with KPI cards, charts, and a table</li>
        <li>Add slicers and cross-filter behavior between visuals</li>
        <li>Use drill-through to let users explore details on demand</li>
        <li>Apply a consistent color theme across all report visuals</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">KPI Card</span>
        <span class="tool-tag">Bar Chart</span>
        <span class="tool-tag">Line Chart</span>
        <span class="tool-tag">Slicer</span>
        <span class="tool-tag">Drill-Through</span>
        <span class="tool-tag">Report Theme</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A 2-page interactive Power BI report with slicers, KPI cards, and drill-through navigation between pages.</p>
      </div>
    </div>
  </div>

  <!-- DAY 11 -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 11</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Data Visualization Best Practices</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Apply the principles of visual hierarchy to dashboard layout</li>
        <li>Choose the correct chart type for each analytical question</li>
        <li>Remove chart junk: unnecessary borders, gridlines, and labels</li>
        <li>Use color with purpose, not decoration</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Format Pane</span>
        <span class="tool-tag">Custom Colors</span>
        <span class="tool-tag">Tooltips</span>
        <span class="tool-tag">Conditional Formatting</span>
        <span class="tool-tag">Annotations</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A redesigned version of a poorly formatted dashboard from Day 10, with a written rationale for each change.</p>
      </div>
    </div>
  </div>

  <!-- DAY 12 CAPSTONE -->
  <div class="day-card pbi-card">
    <div class="day-header">
      <div class="day-number">Day 12</div>
      <div class="day-tag pbi-tag">Power BI</div>
    </div>
    <div class="day-title">Publishing, Sharing &amp; Final Project</div>
    <div class="day-divider"></div>
    <div class="day-body">
      <div class="section-title">Learning Objectives</div>
      <ul class="objectives-list">
        <li>Publish a report from Power BI Desktop to the Power BI Service</li>
        <li>Share a report link and explain workspace permissions</li>
        <li>Present final project findings to the group in under 5 minutes</li>
        <li>Export a PDF version for portfolio and LinkedIn posting</li>
      </ul>
      <div class="section-title">Tools &amp; Features</div>
      <div class="tools-list">
        <span class="tool-tag">Power BI Service</span>
        <span class="tool-tag">Publish</span>
        <span class="tool-tag">Share Report</span>
        <span class="tool-tag">Export to PDF</span>
        <span class="tool-tag">Workspace</span>
      </div>
      <div class="deliverable-box">
        <div class="del-label">Student Deliverable</div>
        <p>A published Power BI report with a shareable link, exported PDF, and a 5-minute live presentation to the cohort.</p>
      </div>
    </div>
  </div>

</div>


<!-- FINAL CAPSTONE SUMMARY -->
<div class="days-grid" style="padding-top:0;">
  <div class="day-card capstone-card">
    <div class="capstone-inner">
      <div class="capstone-left">
        <h3>Final Project Brief</h3>
        <p>Students receive a raw business dataset on Day 1. By Day 12, they have cleaned it in Excel, built pivot dashboards, imported it into Power BI, modeled the data, and published an interactive report. This is the project they post to LinkedIn.</p>
      </div>
      <div class="capstone-right">
        <div class="capstone-item">
          <div class="ci-label">Excel Capstone (Day 6)</div>
          <p>A professional Excel dashboard with pivot tables, slicers, and formatted charts answering at least 3 business questions from the dataset.</p>
        </div>
        <div class="capstone-item">
          <div class="ci-label">Power BI Capstone (Day 12)</div>
          <p>A published 2-page Power BI report with DAX measures, interactive slicers, drill-through, and a shared link in the Power BI Service.</p>
        </div>
        <div class="capstone-item">
          <div class="ci-label">LinkedIn Post</div>
          <p>Each student posts a screenshot of their dashboard on LinkedIn with a short write-up of the insights they found. This builds a public portfolio.</p>
        </div>
        <div class="capstone-item">
          <div class="ci-label">Peer Presentation</div>
          <p>Students present their final project to the cohort. Teachers evaluate on data accuracy, visual clarity, and quality of insights communicated.</p>
        </div>
      </div>
    </div>
  </div>
</div>


<!-- SKILLS OVERVIEW -->
<div class="skills-section">
  <h2>Skills Students Leave With</h2>
  <p class="sub">Verified by project work, not just attendance.</p>
  <div class="skills-grid">
    <div class="skill-block">
      <div class="sk-num excel-num">01</div>
      <h4>Data Cleaning</h4>
      <p>Students clean messy, real-world datasets using Excel functions and Power Query transformations.</p>
    </div>
    <div class="skill-block">
      <div class="sk-num excel-num">02</div>
      <h4>Analytical Formulas</h4>
      <p>Students write IF, SUMIF, VLOOKUP, XLOOKUP, and INDEX/MATCH formulas without a reference sheet.</p>
    </div>
    <div class="skill-block">
      <div class="sk-num excel-num">03</div>
      <h4>Pivot Tables</h4>
      <p>Students build pivot tables from scratch and connect slicers across multiple summaries.</p>
    </div>
    <div class="skill-block">
      <div class="sk-num excel-num">04</div>
      <h4>Excel Dashboards</h4>
      <p>Students produce a single-page interactive Excel dashboard with consistent formatting.</p>
    </div>
    <div class="skill-block">
      <div class="sk-num pbi-num">05</div>
      <h4>Power Query</h4>
      <p>Students transform and load data into Power BI using Power Query without writing code.</p>
    </div>
    <div class="skill-block">
      <div class="sk-num pbi-num">06</div>
      <h4>Data Modeling</h4>
      <p>Students build table relationships and write basic DAX measures in the Power BI Model view.</p>
    </div>
    <div class="skill-block">
      <div class="sk-num pbi-num">07</div>
      <h4>Power BI Reports</h4>
      <p>Students build multi-page interactive reports with drill-through, slicers, and KPI cards.</p>
    </div>
    <div class="skill-block">
      <div class="sk-num pbi-num">08</div>
      <h4>Publishing &amp; Sharing</h4>
      <p>Students publish to the Power BI Service, generate share links, and export reports to PDF.</p>
    </div>
  </div>
</div>


<!-- FOOTER -->
<div class="footer">
  <div class="footer-brand">The Digital College &nbsp;<span>/</span>&nbsp; Data with Miss Mailiana</div>
  <div class="footer-note">EP Track &nbsp;&bull;&nbsp; Excel &amp; Power BI &nbsp;&bull;&nbsp; 12-Day Curriculum &nbsp;&bull;&nbsp; The Data Foundation Class</div>
</div>

</body>
</html>
