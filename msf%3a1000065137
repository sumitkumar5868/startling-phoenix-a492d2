/* ============================================================
   LABGEN AI — script.js
   Full working implementation
   ============================================================ */

/* ---- GLOBALS ---- */
let selectedLang = 'C';
let generatedSections = {};
let mermaidChartCode = '';
let mermaidDiagramCode = '';
let uploadedFormatStructure = null;
let lastDocxBlob = null;

const OPENROUTER_URL = 'https://openrouter.ai/api/v1/chat/completions';
const MODEL = 'mistralai/mistral-7b-instruct';

/* ---- INIT ---- */
document.addEventListener('DOMContentLoaded', () => {
  mermaid.initialize({ startOnLoad: false, theme: 'dark', securityLevel: 'loose' });
  document.getElementById('expDate').valueAsDate = new Date();
  loadApiKeyFromStorage();
  setupDragDrop();
});

/* ============================================================
   NAVIGATION
   ============================================================ */
function showPage(page) {
  document.querySelectorAll('.page').forEach(p => p.classList.add('hidden'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));

  if (page === 'generator') {
    document.getElementById('page-generator').classList.remove('hidden');
    document.getElementById('navGenerator').classList.add('active');
  } else if (page === 'dashboard') {
    document.getElementById('page-dashboard').classList.remove('hidden');
    document.getElementById('navDashboard').classList.add('active');
    renderDashboard();
  }
}

/* ============================================================
   API KEY
   ============================================================ */
function loadApiKeyFromStorage() {
  const key = localStorage.getItem('labgen_api_key');
  if (key) {
    document.getElementById('apiKeyInline').value = key;
    showApiStatus('apiKeyStatus', '✓ API key loaded from storage', 'ok');
    const modal = document.getElementById('apiKeyModal');
    if (modal) modal.value = key;
  }
}

function saveApiKey() {
  const val = document.getElementById('apiKeyInline').value.trim();
  if (!val) { showApiStatus('apiKeyStatus', '✗ Please enter an API key', 'err'); return; }
  localStorage.setItem('labgen_api_key', val);
  showApiStatus('apiKeyStatus', '✓ API key saved!', 'ok');
}

function openApiModal() {
  document.getElementById('apiModal').classList.remove('hidden');
  const key = localStorage.getItem('labgen_api_key');
  if (key) document.getElementById('apiKeyModal').value = key;
}

function closeApiModal(e) {
  if (!e || e.target === document.getElementById('apiModal')) {
    document.getElementById('apiModal').classList.add('hidden');
  }
}

function saveApiKeyModal() {
  const val = document.getElementById('apiKeyModal').value.trim();
  if (!val) { showApiStatus('apiModalStatus', '✗ Please enter an API key', 'err'); return; }
  localStorage.setItem('labgen_api_key', val);
  document.getElementById('apiKeyInline').value = val;
  showApiStatus('apiModalStatus', '✓ API key saved!', 'ok');
  setTimeout(() => document.getElementById('apiModal').classList.add('hidden'), 800);
}

function showApiStatus(id, msg, type) {
  const el = document.getElementById(id);
  if (!el) return;
  el.textContent = msg;
  el.className = 'api-status ' + type;
}

function getApiKey() {
  return localStorage.getItem('labgen_api_key') || document.getElementById('apiKeyInline').value.trim();
}

/* ============================================================
   LANGUAGE SELECTOR
   ============================================================ */
function selectLang(btn) {
  document.querySelectorAll('.lang-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  selectedLang = btn.dataset.lang;
}

/* ============================================================
   FORMAT UPLOAD & ANALYSIS
   ============================================================ */
function setupDragDrop() {
  const zone = document.getElementById('uploadZone');
  if (!zone) return;
  zone.addEventListener('dragover', (e) => { e.preventDefault(); zone.classList.add('dragover'); });
  zone.addEventListener('dragleave', () => zone.classList.remove('dragover'));
  zone.addEventListener('drop', (e) => {
    e.preventDefault();
    zone.classList.remove('dragover');
    const file = e.dataTransfer.files[0];
    if (file) processFormatFile(file);
  });
}

function handleFormatUpload(event) {
  const file = event.target.files[0];
  if (file) processFormatFile(file);
}

async function processFormatFile(file) {
  const status = document.getElementById('formatStatus');
  status.className = 'format-status';
  status.classList.remove('hidden');
  status.textContent = `📂 Analyzing: ${file.name}...`;

  const uploadZone = document.getElementById('uploadZone');
  uploadZone.querySelector('.upload-text').textContent = `✅ ${file.name}`;
  uploadZone.querySelector('.upload-icon').textContent = '📋';

  // Simple text extraction — detect common lab section keywords
  try {
    const text = await readFileAsText(file);
    const sections = detectLabSections(text);
    uploadedFormatStructure = sections;
    status.className = 'format-status success';
    status.innerHTML = `✅ Format analyzed! Detected sections: <strong>${sections.join(', ')}</strong>`;
  } catch (err) {
    // If we can't read (binary), just acknowledge
    uploadedFormatStructure = null;
    status.className = 'format-status success';
    status.textContent = `✅ Format file received: ${file.name}. Using standard lab structure.`;
  }
}

function readFileAsText(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();
    reader.onload = e => resolve(e.target.result);
    reader.onerror = reject;
    if (file.name.endsWith('.pdf')) {
      // For PDFs, just read as text (best effort)
      reader.readAsText(file);
    } else {
      reader.readAsText(file);
    }
  });
}

function detectLabSections(text) {
  const keywords = ['aim', 'objective', 'theory', 'algorithm', 'program', 'code', 'output',
    'result', 'conclusion', 'viva', 'flowchart', 'diagram', 'procedure', 'apparatus'];
  const found = [];
  const lower = text.toLowerCase();
  keywords.forEach(k => { if (lower.includes(k)) found.push(k.charAt(0).toUpperCase() + k.slice(1)); });
  return found.length ? found : ['Aim', 'Algorithm', 'Program', 'Output', 'Result', 'Conclusion'];
}

/* ============================================================
   MAIN GENERATION
   ============================================================ */
async function generateLabRecord() {
  const key = getApiKey();
  if (!key) { alert('⚠️ Please enter your OpenRouter API key in Step 5.'); return; }

  const topic = document.getElementById('expTopic').value.trim();
  if (!topic) { alert('⚠️ Please enter the Experiment Topic in Step 2.'); return; }

  const selectedSections = getSelectedSections();
  if (!selectedSections.length) { alert('⚠️ Please select at least one section to generate.'); return; }

  // Hide preview, show loading
  document.getElementById('previewSection').classList.add('hidden');
  const loading = document.getElementById('loadingSection');
  loading.classList.remove('hidden');
  loading.scrollIntoView({ behavior: 'smooth' });

  const steps = buildGenerationSteps(selectedSections);
  generatedSections = {};
  mermaidChartCode = '';
  mermaidDiagramCode = '';

  try {
    for (let i = 0; i < steps.length; i++) {
      const step = steps[i];
      updateLoading(step.label, ((i + 1) / steps.length) * 100);
      await sleep(200);
      const result = await callAI(key, step.prompt, topic);
      generatedSections[step.key] = result;
    }

    // Post-process
    if (generatedSections.flowchart) mermaidChartCode = extractMermaidCode(generatedSections.flowchart);
    if (generatedSections.diagram) mermaidDiagramCode = extractMermaidCode(generatedSections.diagram);

    updateLoading('Rendering preview...', 100);
    await sleep(400);

    loading.classList.add('hidden');
    await renderPreview(selectedSections);
    saveRecordToHistory();

  } catch (err) {
    loading.classList.add('hidden');
    alert('❌ Generation failed: ' + err.message + '\n\nCheck your API key and try again.');
    console.error(err);
  }
}

function getSelectedSections() {
  const checks = document.querySelectorAll('.section-check input[type="checkbox"]');
  const selected = [];
  checks.forEach(c => { if (c.checked) selected.push(c.value); });
  return selected;
}

function buildGenerationSteps(sections) {
  const topic = document.getElementById('expTopic').value.trim();
  const aim = document.getElementById('expAim').value.trim() || `To implement and study ${topic}`;
  const steps = [];

  const map = {
    algorithm: {
      label: '📋 Generating algorithm...',
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}
Language: ${selectedLang}
Aim: ${aim}

Write a detailed, numbered ALGORITHM (pseudo code) for this experiment. 
Format it as a numbered step-by-step list. Start with BEGIN and end with END.
Steps should be clear, academic, and suitable for a university lab record.
Write ONLY the algorithm steps, no introductory text.`
    },
    flowchart: {
      label: '🔀 Generating flowchart...',
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}

Generate a Mermaid.js flowchart for this algorithm.
Use ONLY valid Mermaid flowchart syntax starting with: flowchart TD
Use shapes: ([text]) for start/end, [text] for process, {text} for decisions, (text) for I/O.
Keep node IDs simple like A, B, C, D1, D2 (no spaces, no special chars in IDs).
Keep node text concise (max 5 words).
Output ONLY the mermaid code block. No explanation.
Example format:
\`\`\`mermaid
flowchart TD
    A([Start]) --> B[Initialize Variables]
    B --> C{Condition}
    C -->|Yes| D[Process]
    C -->|No| E([End])
    D --> E
\`\`\``
    },
    diagram: {
      label: '🗂️ Generating system diagram...',
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}

Generate a Mermaid.js system/architecture diagram.
Use graph LR or flowchart LR syntax.
Show the data flow, system components, or process pipeline relevant to the topic.
Output ONLY the mermaid code block. No explanation.`
    },
    code: {
      label: `💻 Generating ${selectedLang} code...`,
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}
Language: ${selectedLang}
Aim: ${aim}

Write a complete, well-commented ${selectedLang} program for this experiment.
Include:
- All necessary imports/headers
- Main function (or equivalent)
- Sample input handling
- Clear output statements
- Comments explaining key lines

Write ONLY the code. No markdown fences needed. No explanation outside the code.`
    },
    error: {
      label: '⚠️ Simulating compilation error...',
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}
Language: ${selectedLang}

Simulate a realistic compilation/runtime error example for this program.
Include:
1. A short buggy code snippet (5-10 lines)
2. The error message that would appear
3. The corrected version of that snippet
4. Explanation of the error

Format as:
BUGGY CODE:
[code]

ERROR MESSAGE:
[error]

CORRECTED CODE:
[code]

EXPLANATION:
[text]`
    },
    output: {
      label: '📤 Generating program output...',
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}
Language: ${selectedLang}

Write a realistic sample program output for this experiment.
Show:
1. Sample input (what the user enters)
2. The program's output
3. At least 2-3 test cases with different inputs

Format clearly like a terminal session. Write ONLY the output section content.`
    },
    viva: {
      label: '🎓 Generating viva questions...',
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}
Language: ${selectedLang}

Generate 10 important viva voce questions and answers for this experiment.
Questions should test understanding of:
- Concept fundamentals
- Algorithm complexity
- Real-world applications
- Programming specifics

Format EXACTLY as:
Q1: [question]
A1: [concise answer]

Q2: [question]
A2: [concise answer]

...and so on for all 10.`
    },
    conclusion: {
      label: '✅ Writing conclusion...',
      prompt: `You are writing an academic lab record for engineering students.

Topic: ${topic}
Language: ${selectedLang}
Aim: ${aim}

Write a professional, academic conclusion for this lab experiment (3-4 paragraphs).
Include:
- What was implemented
- What was learned
- Time and space complexity observations
- Real-world applications or relevance
- Any challenges faced and how they were resolved

Write in formal academic tone suitable for a university lab record.`
    }
  };

  sections.forEach(s => {
    if (map[s]) steps.push({ key: s, ...map[s] });
  });
  return steps;
}

async function callAI(apiKey, prompt, topic) {
  const response = await fetch(OPENROUTER_URL, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey}`,
      'Content-Type': 'application/json',
      'HTTP-Referer': window.location.origin,
      'X-Title': 'LabGenAI'
    },
    body: JSON.stringify({
      model: MODEL,
      max_tokens: 2000,
      messages: [
        { role: 'system', content: 'You are an expert academic assistant helping engineering students write professional lab records. Always provide complete, accurate, well-formatted content.' },
        { role: 'user', content: prompt }
      ]
    })
  });

  if (!response.ok) {
    const err = await response.json().catch(() => ({}));
    throw new Error(err.error?.message || `API error ${response.status}: ${response.statusText}`);
  }

  const data = await response.json();
  return data.choices?.[0]?.message?.content || 'No content generated.';
}

function extractMermaidCode(text) {
  // Try to extract content from ```mermaid ``` blocks
  const match = text.match(/```(?:mermaid)?\s*(flowchart[\s\S]*?)```/i) ||
                text.match(/```(?:mermaid)?\s*(graph[\s\S]*?)```/i);
  if (match) return match[1].trim();

  // If no fences, try to find raw flowchart/graph syntax
  const raw = text.match(/(flowchart\s+[A-Z]{1,2}[\s\S]+)/i) ||
              text.match(/(graph\s+[A-Z]{1,2}[\s\S]+)/i);
  if (raw) return raw[1].trim();

  // Fallback: generate a simple default
  const topic = document.getElementById('expTopic').value.trim();
  return `flowchart TD
    A([Start]) --> B[Initialize Program]
    B --> C[Read Input]
    C --> D{Valid Input?}
    D -->|Yes| E[Process: ${topic.slice(0,20)}]
    D -->|No| F[Show Error]
    F --> C
    E --> G[Display Output]
    G --> H([End])`;
}

function updateLoading(text, pct) {
  const el = document.getElementById('loadingText');
  const bar = document.getElementById('progressFill');
  if (el) el.textContent = text;
  if (bar) bar.style.width = pct + '%';
}

function sleep(ms) { return new Promise(r => setTimeout(r, ms)); }

/* ============================================================
   RENDER PREVIEW
   ============================================================ */
async function renderPreview(sections) {
  const tabsEl = document.getElementById('previewTabs');
  const contentEl = document.getElementById('previewContent');
  tabsEl.innerHTML = '';
  contentEl.innerHTML = '';

  const tabConfig = {
    algorithm: { icon: '📋', label: 'Algorithm' },
    flowchart:  { icon: '🔀', label: 'Flowchart' },
    diagram:    { icon: '🗂️', label: 'Diagram' },
    code:       { icon: '💻', label: 'Code' },
    error:      { icon: '⚠️', label: 'Error' },
    output:     { icon: '📤', label: 'Output' },
    viva:       { icon: '🎓', label: 'Viva' },
    conclusion: { icon: '✅', label: 'Conclusion' }
  };

  let firstTab = true;
  for (const key of sections) {
    if (!generatedSections[key]) continue;
    const cfg = tabConfig[key] || { icon: '📄', label: key };

    // Tab button
    const btn = document.createElement('button');
    btn.className = 'preview-tab' + (firstTab ? ' active' : '');
    btn.textContent = `${cfg.icon} ${cfg.label}`;
    btn.onclick = () => switchTab(key);
    btn.id = `tab-${key}`;
    tabsEl.appendChild(btn);

    // Panel
    const panel = document.createElement('div');
    panel.className = 'preview-panel' + (firstTab ? ' active' : '');
    panel.id = `panel-${key}`;
    panel.innerHTML = await buildPanelHTML(key, generatedSections[key]);
    contentEl.appendChild(panel);

    firstTab = false;
  }

  // Render mermaid charts
  await sleep(100);
  try {
    if (mermaidChartCode && document.getElementById('mermaid-flowchart')) {
      await renderMermaid('mermaid-flowchart', mermaidChartCode);
    }
    if (mermaidDiagramCode && document.getElementById('mermaid-diagram')) {
      await renderMermaid('mermaid-diagram', mermaidDiagramCode);
    }
  } catch(e) {
    console.warn('Mermaid render warning:', e);
  }

  document.getElementById('previewSection').classList.remove('hidden');
  document.getElementById('previewSection').scrollIntoView({ behavior: 'smooth' });
}

async function buildPanelHTML(key, content) {
  switch (key) {
    case 'algorithm':
      return `
        <div class="preview-editor" contenteditable="true" id="edit-algorithm">${escHtml(content)}</div>`;

    case 'flowchart':
      return `
        <div class="flowchart-box">
          <div id="mermaid-flowchart" class="mermaid-target"></div>
          <details style="margin-top:16px">
            <summary style="cursor:pointer;color:var(--muted);font-size:13px">📝 Edit Mermaid Code</summary>
            <textarea class="code-editor" id="mermaid-code" rows="10" style="margin-top:12px" onchange="updateMermaid()">${escHtml(mermaidChartCode)}</textarea>
          </details>
        </div>`;

    case 'diagram':
      return `
        <div class="flowchart-box">
          <div id="mermaid-diagram" class="mermaid-target"></div>
          <details style="margin-top:16px">
            <summary style="cursor:pointer;color:var(--muted);font-size:13px">📝 Edit Mermaid Code</summary>
            <textarea class="code-editor" id="mermaid-diagram-code" rows="10" style="margin-top:12px">${escHtml(mermaidDiagramCode)}</textarea>
          </details>
        </div>`;

    case 'code':
      return `<textarea class="code-editor" id="edit-code" rows="20">${escHtml(content)}</textarea>`;

    case 'error':
      return `<div class="preview-editor" contenteditable="true" id="edit-error" style="font-family:monospace;font-size:13px">${escHtml(content)}</div>`;

    case 'output':
      return `<div class="preview-editor" contenteditable="true" id="edit-output" style="font-family:monospace;font-size:13px;background:#0d1117;color:#39d353">${escHtml(content)}</div>`;

    case 'viva':
      return buildVivaHTML(content);

    case 'conclusion':
      return `<div class="preview-editor" contenteditable="true" id="edit-conclusion">${escHtml(content)}</div>`;

    default:
      return `<div class="preview-editor" contenteditable="true">${escHtml(content)}</div>`;
  }
}

function buildVivaHTML(content) {
  const lines = content.split('\n');
  let html = '<ul class="viva-list">';
  let i = 0;
  while (i < lines.length) {
    const line = lines[i].trim();
    const qMatch = line.match(/^Q\d+[:\.]\s*(.+)/i);
    if (qMatch) {
      let ans = '';
      if (i + 1 < lines.length) {
        const aMatch = lines[i+1].trim().match(/^A\d+[:\.]\s*(.+)/i);
        if (aMatch) { ans = aMatch[1]; i++; }
      }
      html += `<li class="viva-item"><div class="viva-q">❓ ${escHtml(qMatch[1])}</div><div class="viva-a">💡 ${escHtml(ans)}</div></li>`;
    }
    i++;
  }
  // Fallback if parsing fails
  if (html === '<ul class="viva-list">') {
    html += `<li class="viva-item"><div class="preview-editor" contenteditable="true">${escHtml(content)}</div></li>`;
  }
  html += '</ul>';
  return html;
}

async function renderMermaid(containerId, code) {
  const el = document.getElementById(containerId);
  if (!el) return;
  try {
    const id = 'mermaid_' + Date.now() + '_' + Math.random().toString(36).slice(2);
    const { svg } = await mermaid.render(id, code);
    el.innerHTML = svg;
  } catch (e) {
    el.innerHTML = `<div style="color:var(--danger);padding:16px;font-size:13px">⚠️ Flowchart syntax error. Edit the Mermaid code below to fix it.<br/><pre style="margin-top:8px;opacity:0.6">${e.message}</pre></div>`;
  }
}

function switchTab(key) {
  document.querySelectorAll('.preview-tab').forEach(t => t.classList.remove('active'));
  document.querySelectorAll('.preview-panel').forEach(p => p.classList.remove('active'));
  const tab = document.getElementById(`tab-${key}`);
  const panel = document.getElementById(`panel-${key}`);
  if (tab) tab.classList.add('active');
  if (panel) panel.classList.add('active');
}

async function updateMermaid() {
  const newCode = document.getElementById('mermaid-code')?.value;
  if (newCode) {
    mermaidChartCode = newCode;
    await renderMermaid('mermaid-flowchart', newCode);
  }
}

function escHtml(str) {
  if (!str) return '';
  return String(str)
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;');
}

/* ============================================================
   DOCUMENT GENERATION (docx.js)
   ============================================================ */
async function downloadDocument() {
  const btn = document.querySelector('.btn-download');
  btn.textContent = '⏳ Building document...';
  btn.disabled = true;

  try {
    const doc = await buildDocx();
    const blob = await docx.Packer.toBlob(doc);
    lastDocxBlob = blob;
    const topic = document.getElementById('expTopic').value.trim() || 'lab-record';
    const filename = `${topic.replace(/\s+/g, '_').slice(0, 40)}_LabRecord.docx`;
    saveAs(blob, filename);
    btn.textContent = '✅ Downloaded!';
    setTimeout(() => { btn.textContent = '⬇️ Download .docx'; btn.disabled = false; }, 2000);
  } catch (err) {
    btn.textContent = '❌ Error — Try Again';
    btn.disabled = false;
    console.error('DOCX error:', err);
    alert('Document generation failed: ' + err.message);
  }
}

async function buildDocx() {
  const { Document, Paragraph, TextRun, HeadingLevel, AlignmentType, PageBreak, Table, TableRow, TableCell, WidthType, BorderStyle } = docx;

  const school = v('school') || 'University Name';
  const campus = v('campus') || 'Campus Name';
  const acadYear = v('academicYear') || '2024-25';
  const subName = v('subjectName') || 'Subject Name';
  const subCode = v('subjectCode') || 'SUB000';
  const sem = v('semester') || 'N/A';
  const prog = v('program') || 'B.E.';
  const branch = v('branch') || 'CSE';
  const spec = v('specialization') || 'N/A';
  const expDate = v('expDate') || new Date().toLocaleDateString();
  const expName = v('expName') || 'Experiment';
  const topic = v('expTopic') || 'Topic';
  const aim = v('expAim') || '';

  const children = [];

  // --- Title Header ---
  children.push(
    new Paragraph({ text: school.toUpperCase(), heading: HeadingLevel.TITLE, alignment: AlignmentType.CENTER }),
    new Paragraph({ text: campus, alignment: AlignmentType.CENTER, spacing: { after: 100 } }),
    new Paragraph({ text: '', spacing: { after: 200 } })
  );

  // --- Info Table ---
  const infoRows = [
    ['Subject', subName, 'Code', subCode],
    ['Program', prog, 'Branch', branch],
    ['Specialization', spec, 'Semester', sem],
    ['Academic Year', acadYear, 'Date', expDate]
  ];
  const infoTable = new Table({
    width: { size: 100, type: WidthType.PERCENTAGE },
    rows: infoRows.map(row => new TableRow({
      children: [
        makeCell(row[0], true), makeCell(row[1]),
        makeCell(row[2], true), makeCell(row[3])
      ]
    }))
  });
  children.push(infoTable, blankPara());

  // --- Experiment Header ---
  children.push(
    heading2(`${expName}`),
    heading2(`Topic: ${topic}`),
    blankPara()
  );

  if (aim) {
    children.push(sectionHeading('AIM'), bodyText(aim), blankPara());
  }

  // --- Selected Sections ---
  for (const [key, content] of Object.entries(generatedSections)) {
    children.push(new Paragraph({ children: [new PageBreak()] }));
    const sectionName = {
      algorithm: 'ALGORITHM / PSEUDO CODE',
      flowchart: 'FLOWCHART',
      diagram: 'SYSTEM DIAGRAM',
      code: `PROGRAM CODE (${selectedLang})`,
      error: 'COMPILATION ERROR',
      output: 'PROGRAM OUTPUT',
      viva: 'VIVA QUESTIONS',
      conclusion: 'CONCLUSION'
    }[key] || key.toUpperCase();

    children.push(sectionHeading(sectionName));

    if (key === 'code' || key === 'output' || key === 'error') {
      // Monospace style for code
      const lines = content.split('\n');
      lines.forEach(line => {
        children.push(new Paragraph({
          children: [new TextRun({ text: line || ' ', font: 'Courier New', size: 20 })],
          spacing: { before: 0, after: 0 }
        }));
      });
    } else if (key === 'viva') {
      const lines = content.split('\n');
      lines.forEach(line => {
        if (line.trim()) {
          children.push(new Paragraph({
            children: [new TextRun({ text: line.trim(), size: 22 })],
            spacing: { before: 60, after: 60 }
          }));
        }
      });
    } else if (key === 'flowchart' || key === 'diagram') {
      children.push(bodyText('[Flowchart / Diagram - See rendered version in preview]'));
      // Note about mermaid
      children.push(new Paragraph({
        children: [new TextRun({ text: `Mermaid Code:\n${mermaidChartCode || mermaidDiagramCode}`, font: 'Courier New', size: 18 })],
        spacing: { before: 120 }
      }));
    } else {
      const paragraphs = content.split('\n\n');
      paragraphs.forEach(p => {
        if (p.trim()) children.push(bodyText(p.trim()), blankPara());
      });
    }

    children.push(blankPara());
  }

  // --- Result ---
  children.push(
    new Paragraph({ children: [new PageBreak()] }),
    sectionHeading('RESULT'),
    bodyText(`The program for "${topic}" has been successfully implemented and executed in ${selectedLang}. The output matches the expected results, confirming the correct implementation of the algorithm.`)
  );

  return new Document({
    sections: [{
      properties: {},
      children
    }]
  });
}

// --- DOCX helpers ---
function v(id) { return (document.getElementById(id)?.value || '').trim(); }

function makeCell(text, isHeader = false) {
  const { TableCell, Paragraph, TextRun, WidthType } = docx;
  return new TableCell({
    width: { size: 25, type: WidthType.PERCENTAGE },
    children: [new Paragraph({
      children: [new TextRun({ text, bold: isHeader, size: 22 })]
    })]
  });
}

function blankPara() {
  return new docx.Paragraph({ text: '', spacing: { after: 100 } });
}

function heading2(text) {
  return new docx.Paragraph({
    text,
    heading: docx.HeadingLevel.HEADING_2,
    alignment: docx.AlignmentType.CENTER,
    spacing: { before: 200, after: 100 }
  });
}

function sectionHeading(text) {
  return new docx.Paragraph({
    children: [new docx.TextRun({ text, bold: true, size: 26, underline: {} })],
    spacing: { before: 240, after: 120 }
  });
}

function bodyText(text) {
  return new docx.Paragraph({
    children: [new docx.TextRun({ text, size: 22 })],
    spacing: { before: 60, after: 60 },
    alignment: docx.AlignmentType.JUSTIFIED
  });
}

/* ============================================================
   HISTORY / DASHBOARD
   ============================================================ */
function saveRecordToHistory() {
  const record = {
    id: Date.now(),
    topic: v('expTopic') || 'Unnamed Experiment',
    subject: v('subjectName') || 'N/A',
    school: v('school') || 'N/A',
    lang: selectedLang,
    date: new Date().toLocaleDateString(),
    sections: Object.keys(generatedSections),
    content: generatedSections
  };

  const history = getHistory();
  history.unshift(record);
  // Keep max 20
  if (history.length > 20) history.pop();
  localStorage.setItem('labgen_history', JSON.stringify(history));
}

function getHistory() {
  try { return JSON.parse(localStorage.getItem('labgen_history') || '[]'); }
  catch { return []; }
}

function renderDashboard() {
  const grid = document.getElementById('dashboardGrid');
  const empty = document.getElementById('dashEmpty');
  const history = getHistory();

  if (!history.length) {
    grid.innerHTML = '';
    empty.classList.remove('hidden');
    return;
  }

  empty.classList.add('hidden');
  grid.innerHTML = history.map(r => `
    <div class="record-card" id="rec-${r.id}">
      <div class="record-icon">🧪</div>
      <div class="record-topic">${escHtml(r.topic)}</div>
      <div class="record-meta">
        📚 ${escHtml(r.subject)} &nbsp;|&nbsp; 🖥 ${r.lang}<br/>
        🏫 ${escHtml(r.school)}<br/>
        📅 ${r.date}
      </div>
      <div class="record-actions">
        <button class="btn-rec-download" onclick="redownload(${r.id})">⬇️ Download</button>
        <button class="btn-rec-delete" onclick="deleteRecord(${r.id})">🗑️ Delete</button>
      </div>
    </div>
  `).join('');
}

async function redownload(id) {
  const history = getHistory();
  const rec = history.find(r => r.id === id);
  if (!rec) return;

  // Temporarily restore state
  const prevSections = generatedSections;
  const prevLang = selectedLang;

  generatedSections = rec.content;
  selectedLang = rec.lang;

  // Restore form fields silently
  setVal('expTopic', rec.topic);
  setVal('subjectName', rec.subject);
  setVal('school', rec.school);

  try {
    const doc = await buildDocx();
    const blob = await docx.Packer.toBlob(doc);
    const filename = `${rec.topic.replace(/\s+/g, '_').slice(0,40)}_LabRecord.docx`;
    saveAs(blob, filename);
  } catch (e) {
    alert('Download failed: ' + e.message);
  }

  generatedSections = prevSections;
  selectedLang = prevLang;
}

function deleteRecord(id) {
  if (!confirm('Delete this lab record?')) return;
  let history = getHistory();
  history = history.filter(r => r.id !== id);
  localStorage.setItem('labgen_history', JSON.stringify(history));
  const el = document.getElementById(`rec-${id}`);
  if (el) { el.style.transition = 'all 0.3s'; el.style.opacity = '0'; el.style.transform = 'scale(0.9)'; setTimeout(() => renderDashboard(), 300); }
}

function setVal(id, val) {
  const el = document.getElementById(id);
  if (el) el.value = val || '';
}
