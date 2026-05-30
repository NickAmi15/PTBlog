<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>The Journal</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Mono:wght@300;400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.6.0/mammoth.browser.min.js"></script>
  <style>
    :root {
      --ink: #1a1614;
      --paper: #f5f0e8;
      --cream: #ede8dc;
      --rust: #b5451b;
      --warm-gray: #8c8680;
      --border: #d4cec4;
      --serif: 'Playfair Display', Georgia, serif;
      --mono: 'DM Mono', monospace;
      --sans: 'DM Sans', sans-serif;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: var(--paper);
      color: var(--ink);
      font-family: var(--sans);
      min-height: 100vh;
    }

    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noise'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noise)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 999;
      opacity: 0.4;
    }

    /* HEADER */
    header { border-bottom: 2px solid var(--ink); padding: 0 40px; }

    .header-top {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 18px 0 14px;
      border-bottom: 1px solid var(--border);
    }

    .header-date {
      font-family: var(--mono); font-size: 11px;
      color: var(--warm-gray); letter-spacing: 0.08em; text-transform: uppercase;
    }

    .header-tagline {
      font-family: var(--mono); font-size: 11px;
      color: var(--warm-gray); letter-spacing: 0.08em;
    }

    .masthead { text-align: center; padding: 28px 0 20px; }

    .masthead h1 {
      font-family: var(--serif);
      font-size: clamp(52px, 8vw, 96px);
      font-weight: 700; letter-spacing: -0.02em; line-height: 1; color: var(--ink);
    }

    .masthead h1 em { font-style: italic; color: var(--rust); }

    .masthead-rule { display: flex; align-items: center; gap: 16px; margin-top: 16px; }
    .masthead-rule hr { flex: 1; border: none; border-top: 1px solid var(--ink); }
    .masthead-rule span {
      font-family: var(--mono); font-size: 10px;
      letter-spacing: 0.15em; text-transform: uppercase; color: var(--warm-gray);
    }

    nav {
      display: flex; justify-content: center; align-items: center;
      gap: 36px; padding: 14px 0;
      font-family: var(--mono); font-size: 11px;
      letter-spacing: 0.1em; text-transform: uppercase;
    }

    nav a { color: var(--ink); text-decoration: none; transition: color 0.2s; }
    nav a:hover { color: var(--rust); }

    .upload-btn-nav {
      background: var(--ink); color: var(--paper) !important;
      padding: 6px 16px; cursor: pointer; transition: background 0.2s !important;
      border: none; font-family: var(--mono); font-size: 11px;
      letter-spacing: 0.1em; text-transform: uppercase;
    }
    .upload-btn-nav:hover { background: var(--rust) !important; }

    /* AUTHOR NAV CONTROLS */
    #newPostBtn { display: none; }
    #authorControls { display: none; align-items: center; gap: 16px; }

    .author-badge {
      font-family: var(--mono); font-size: 10px; letter-spacing: 0.1em;
      text-transform: uppercase; color: var(--rust);
    }

    .sign-out-btn {
      background: none; border: 1px solid var(--border);
      color: var(--warm-gray); padding: 5px 12px; cursor: pointer;
      font-family: var(--mono); font-size: 10px; letter-spacing: 0.1em;
      text-transform: uppercase; transition: all 0.2s;
    }
    .sign-out-btn:hover { border-color: var(--rust); color: var(--rust); }

    .author-login-link {
      color: var(--warm-gray) !important; font-size: 10px;
      border-bottom: 1px dashed var(--border); cursor: pointer;
    }
    .author-login-link:hover { color: var(--rust) !important; border-color: var(--rust); }

    /* MODALS SHARED */
    .modal-overlay {
      display: none; position: fixed; inset: 0;
      background: rgba(26,22,20,0.7); z-index: 100;
      align-items: center; justify-content: center;
      backdrop-filter: blur(2px);
    }
    .modal-overlay.active { display: flex; }

    @keyframes modalIn {
      from { opacity: 0; transform: translateY(12px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .modal {
      background: var(--paper); border: 2px solid var(--ink);
      width: 90%; max-width: 560px; padding: 48px;
      position: relative; animation: modalIn 0.25s ease;
    }

    .modal-sm { max-width: 400px; }

    .modal-close {
      position: absolute; top: 20px; right: 24px;
      background: none; border: none; font-size: 24px;
      cursor: pointer; color: var(--warm-gray); line-height: 1;
    }
    .modal-close:hover { color: var(--rust); }

    .modal h2 { font-family: var(--serif); font-size: 28px; margin-bottom: 6px; }

    .modal-desc {
      font-family: var(--mono); font-size: 11px;
      color: var(--warm-gray); letter-spacing: 0.06em; margin-bottom: 32px;
    }

    .form-group { margin-bottom: 20px; }

    .form-group label {
      display: block; font-family: var(--mono); font-size: 10px;
      letter-spacing: 0.12em; text-transform: uppercase;
      color: var(--warm-gray); margin-bottom: 8px;
    }

    .form-input {
      width: 100%; padding: 12px 14px;
      border: 1px solid var(--border); background: var(--cream);
      font-family: var(--sans); font-size: 15px; color: var(--ink);
      outline: none; transition: border-color 0.2s;
    }
    .form-input:focus { border-color: var(--ink); }

    .field-error {
      font-family: var(--mono); font-size: 11px;
      color: var(--rust); letter-spacing: 0.06em;
      margin-top: 6px; min-height: 16px;
    }

    .drop-zone {
      border: 2px dashed var(--border); padding: 36px;
      text-align: center; cursor: pointer; transition: all 0.2s; background: var(--cream);
    }
    .drop-zone:hover, .drop-zone.dragover { border-color: var(--rust); background: #f0ebe0; }
    .drop-zone-icon { font-size: 32px; margin-bottom: 10px; }
    .drop-zone p { font-family: var(--sans); font-size: 14px; color: var(--warm-gray); margin-bottom: 0; }
    .drop-zone p strong { color: var(--rust); }
    .drop-zone input[type="file"] { display: none; }
    .file-selected { font-family: var(--mono); font-size: 12px; color: var(--rust); margin-top: 10px; }

    .submit-btn {
      width: 100%; padding: 14px; background: var(--ink); color: var(--paper);
      border: none; font-family: var(--mono); font-size: 12px;
      letter-spacing: 0.12em; text-transform: uppercase;
      cursor: pointer; margin-top: 24px; transition: background 0.2s;
    }
    .submit-btn:hover { background: var(--rust); }
    .submit-btn:disabled { background: var(--border); cursor: not-allowed; }

    /* LOGIN MODAL extras */
    .authors-list {
      margin-bottom: 24px;
      border: 1px solid var(--border);
      background: var(--cream);
    }

    .author-option {
      display: flex; align-items: center; gap: 12px;
      padding: 12px 16px; cursor: pointer;
      border-bottom: 1px solid var(--border);
      transition: background 0.15s;
    }
    .author-option:last-child { border-bottom: none; }
    .author-option:hover { background: #e8e3d8; }
    .author-option.selected { background: #e0dbd0; }

    .author-option input[type="radio"] { accent-color: var(--rust); }

    .author-option-name {
      font-family: var(--serif); font-size: 16px;
    }

    .author-option-role {
      font-family: var(--mono); font-size: 10px;
      color: var(--warm-gray); letter-spacing: 0.08em; margin-top: 2px;
    }

    /* MAIN */
    main { max-width: 1200px; margin: 0 auto; padding: 48px 40px; }

    .featured-post {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 48px; margin-bottom: 56px;
      padding-bottom: 56px; border-bottom: 1px solid var(--border);
    }

    .featured-label {
      font-family: var(--mono); font-size: 10px;
      letter-spacing: 0.15em; text-transform: uppercase;
      color: var(--rust); margin-bottom: 16px;
    }

    .featured-post h2 {
      font-family: var(--serif); font-size: clamp(28px, 3vw, 42px);
      line-height: 1.15; margin-bottom: 16px; cursor: pointer;
    }
    .featured-post h2:hover { color: var(--rust); }

    .post-meta {
      font-family: var(--mono); font-size: 11px;
      color: var(--warm-gray); letter-spacing: 0.06em; margin-bottom: 18px;
    }

    .post-excerpt { font-size: 15px; line-height: 1.7; color: #3d3832; }

    .read-more {
      display: inline-block; margin-top: 20px;
      font-family: var(--mono); font-size: 11px; letter-spacing: 0.1em;
      text-transform: uppercase; color: var(--rust); text-decoration: none;
      border-bottom: 1px solid var(--rust); padding-bottom: 2px;
      cursor: pointer; background: none; border-top: none; border-left: none; border-right: none;
    }

    .featured-image-placeholder {
      background: var(--cream); border: 1px solid var(--border);
      display: flex; align-items: center; justify-content: center;
      min-height: 280px; position: relative; overflow: hidden;
    }
    .featured-image-placeholder::after {
      content: ''; position: absolute; inset: 0;
      background: repeating-linear-gradient(45deg, transparent, transparent 20px, rgba(0,0,0,0.02) 20px, rgba(0,0,0,0.02) 21px);
    }
    .placeholder-text { font-family: var(--serif); font-style: italic; font-size: 48px; color: var(--border); z-index: 1; }

    .section-header { display: flex; align-items: center; gap: 20px; margin-bottom: 36px; }
    .section-header h3 { font-family: var(--mono); font-size: 11px; letter-spacing: 0.15em; text-transform: uppercase; white-space: nowrap; }
    .section-header hr { flex: 1; border: none; border-top: 1px solid var(--border); }

    .posts-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 36px; }

    .post-card { cursor: pointer; transition: opacity 0.2s; }
    .post-card:hover { opacity: 0.75; }
    .post-card-number { font-family: var(--mono); font-size: 10px; color: var(--border); letter-spacing: 0.1em; margin-bottom: 10px; }
    .post-card h4 { font-family: var(--serif); font-size: 20px; line-height: 1.3; margin-bottom: 10px; }
    .post-card .post-meta { margin-bottom: 10px; }
    .post-card p { font-size: 13px; line-height: 1.65; color: #5a5550; }
    .post-card-divider { border: none; border-top: 1px solid var(--border); margin-bottom: 20px; }

    .empty-state { grid-column: 1/-1; text-align: center; padding: 60px 20px; }
    .empty-state p { font-family: var(--serif); font-style: italic; font-size: 22px; color: var(--border); margin-bottom: 12px; }
    .empty-state span { font-family: var(--mono); font-size: 11px; color: var(--warm-gray); letter-spacing: 0.08em; }

    /* READER */
    .reader-overlay { display: none; position: fixed; inset: 0; background: var(--paper); z-index: 200; overflow-y: auto; }
    .reader-overlay.active { display: block; }

    .reader-header {
      border-bottom: 1px solid var(--border); padding: 20px 48px;
      display: flex; align-items: center; justify-content: space-between;
      position: sticky; top: 0; background: var(--paper); z-index: 10;
    }

    .reader-back {
      font-family: var(--mono); font-size: 11px; letter-spacing: 0.1em;
      text-transform: uppercase; color: var(--ink); background: none; border: none;
      cursor: pointer; display: flex; align-items: center; gap: 8px;
    }
    .reader-back:hover { color: var(--rust); }

    .reader-content { max-width: 680px; margin: 0 auto; padding: 64px 48px; }

    .reader-content h1 {
      font-family: var(--serif); font-size: clamp(32px, 4vw, 52px);
      line-height: 1.15; margin-bottom: 20px;
    }

    .reader-content .post-meta { margin-bottom: 40px; padding-bottom: 40px; border-bottom: 1px solid var(--border); }

    .reader-body { font-size: 17px; line-height: 1.85; color: #2a2622; }
    .reader-body p { margin-bottom: 1.4em; }
    .reader-body h1, .reader-body h2, .reader-body h3 { font-family: var(--serif); margin: 1.5em 0 0.5em; }
    .reader-body strong { font-weight: 600; }
    .reader-body em { font-style: italic; }
    .reader-body ul, .reader-body ol { padding-left: 1.5em; margin-bottom: 1.4em; }
    .reader-body li { margin-bottom: 0.4em; }

    /* FOOTER */
    footer {
      border-top: 2px solid var(--ink); padding: 32px 40px;
      display: flex; justify-content: space-between; align-items: center;
    }
    footer p { font-family: var(--mono); font-size: 11px; color: var(--warm-gray); letter-spacing: 0.06em; }
    .footer-brand { font-family: var(--serif); font-size: 22px; color: var(--ink); }

    /* TOAST */
    .toast {
      position: fixed; bottom: 32px; right: 32px;
      background: var(--ink); color: var(--paper);
      padding: 14px 24px; font-family: var(--mono); font-size: 12px;
      letter-spacing: 0.08em; z-index: 1000;
      transform: translateY(80px); opacity: 0; transition: all 0.3s ease;
    }
    .toast.show { transform: translateY(0); opacity: 1; }
    .toast.success { border-left: 4px solid #5a8a5a; }
    .toast.error   { border-left: 4px solid var(--rust); }

    @media (max-width: 768px) {
      header, main, footer { padding-left: 20px; padding-right: 20px; }
      .featured-post { grid-template-columns: 1fr; }
      .featured-image-placeholder { min-height: 180px; }
      .posts-grid { grid-template-columns: 1fr; }
      .modal { padding: 32px 24px; }
      .reader-content { padding: 40px 24px; }
      .reader-header { padding: 16px 20px; }
    }
  </style>
</head>
<body>

<!-- ── LOGIN MODAL ───────────────────────────────────── -->
<div class="modal-overlay" id="loginModal">
  <div class="modal modal-sm">
    <button class="modal-close" onclick="closeLoginModal()">×</button>
    <h2>Author Sign In</h2>
    <p class="modal-desc">Select your name and enter your password</p>

    <div class="form-group">
      <label>Who are you?</label>
      <div class="authors-list" id="authorsList"></div>
    </div>

    <div class="form-group">
      <label>Password</label>
      <input class="form-input" type="password" id="loginPassword" placeholder="Enter your password"
        onkeydown="if(event.key==='Enter') attemptLogin()"/>
      <div class="field-error" id="loginError"></div>
    </div>

    <button class="submit-btn" onclick="attemptLogin()">Sign In</button>

    <p style="font-family:var(--mono);font-size:10px;color:var(--warm-gray);letter-spacing:0.06em;margin-top:20px;text-align:center">
      Readers don't need an account — only authors sign in.
    </p>
  </div>
</div>

<!-- ── UPLOAD MODAL ──────────────────────────────────── -->
<div class="modal-overlay" id="uploadModal">
  <div class="modal">
    <button class="modal-close" onclick="closeUploadModal()">×</button>
    <h2>New Post</h2>
    <p class="modal-desc">Upload a .docx file to publish a new entry</p>

    <div class="form-group">
      <label>Post Title (optional — overrides filename)</label>
      <input class="form-input" type="text" id="customTitle" placeholder="Leave blank to use filename"/>
    </div>

    <div class="form-group">
      <label>Author</label>
      <input class="form-input" type="text" id="authorName" placeholder="Signed in as…" readonly/>
    </div>

    <div class="form-group">
      <label>Upload .docx File</label>
      <div class="drop-zone" id="dropZone" onclick="document.getElementById('fileInput').click()">
        <div class="drop-zone-icon">📄</div>
        <p>Drop your <strong>.docx</strong> file here or click to browse</p>
        <input type="file" id="fileInput" accept=".docx"/>
        <div class="file-selected" id="fileSelected"></div>
      </div>
    </div>

    <button class="submit-btn" id="publishBtn" onclick="publishPost()" disabled>Publish Post</button>
  </div>
</div>

<!-- ── POST READER ───────────────────────────────────── -->
<div class="reader-overlay" id="readerOverlay">
  <div class="reader-header">
    <button class="reader-back" onclick="closeReader()">← Back to Journal</button>
    <span style="font-family:var(--mono);font-size:11px;color:var(--warm-gray);letter-spacing:0.08em" id="readerDate"></span>
  </div>
  <div class="reader-content">
    <h1 id="readerTitle"></h1>
    <div class="post-meta" id="readerMeta"></div>
    <div class="reader-body" id="readerBody"></div>
  </div>
</div>

<!-- ── TOAST ─────────────────────────────────────────── -->
<div class="toast" id="toast"></div>

<!-- ── HEADER ────────────────────────────────────────── -->
<header>
  <div class="header-top">
    <span class="header-date" id="headerDate"></span>
    <span class="header-tagline">Independent · Thoughtful · Curious</span>
  </div>
  <div class="masthead">
    <h1>The <em>Journal</em></h1>
    <div class="masthead-rule">
      <hr/><span>Est. 2026 · Volume I</span><hr/>
    </div>
  </div>
  <nav>
    <a href="#">Home</a>
    <a href="#">Archive</a>
    <a href="#">About</a>
    <!-- shown only to logged-in authors -->
    <button id="newPostBtn" class="upload-btn-nav" onclick="openUploadModal()">+ New Post</button>
    <!-- author controls shown when signed in -->
    <span id="authorControls">
      <span class="author-badge" id="authorBadge"></span>
      <button class="sign-out-btn" onclick="signOut()">Sign Out</button>
    </span>
    <!-- shown to everyone else -->
    <a id="authorLoginLink" class="author-login-link" onclick="openLoginModal()">Author Login</a>
  </nav>
</header>

<!-- ── MAIN ──────────────────────────────────────────── -->
<main>
  <div id="featuredSection"></div>
  <div class="section-header">
    <h3>Latest Entries</h3><hr/>
  </div>
  <div class="posts-grid" id="postsGrid"></div>
</main>

<footer>
  <p>© 2026 The Journal. All rights reserved.</p>
  <span class="footer-brand">The <em style="font-family:var(--serif);font-style:italic">Journal</em></span>
  <p id="footerCount"></p>
</footer>

<script>
// ─────────────────────────────────────────────────────────
// AUTHOR CONFIGURATION
// To add/remove authors or change passwords, edit this list.
// Passwords are stored here in plain text — fine for a local
// HTML file, but upgrade to a backend if deploying publicly.
// ─────────────────────────────────────────────────────────
const AUTHORS = [
  { name: 'Alex Rivera',   role: 'Editor-in-Chief', password: 'journal2026'  },
  { name: 'Sam Chen',      role: 'Staff Writer',     password: 'writer2026'   },
  { name: 'Jordan Blake',  role: 'Contributing Ed.', password: 'blake2026'    },
];
// ─────────────────────────────────────────────────────────

let posts        = JSON.parse(localStorage.getItem('journal_posts') || '[]');
let selectedFile = null;
let currentAuthor = null; // set on login

// ── INIT ─────────────────────────────────────────────────
document.getElementById('headerDate').textContent =
  new Date().toLocaleDateString('en-US', { weekday:'long', year:'numeric', month:'long', day:'numeric' });

buildAuthorsList();
renderAll();

// ── BUILD AUTHOR RADIO LIST ───────────────────────────────
function buildAuthorsList() {
  const container = document.getElementById('authorsList');
  container.innerHTML = AUTHORS.map((a, i) => `
    <label class="author-option" onclick="selectAuthorOption(this)">
      <input type="radio" name="authorSelect" value="${i}" ${i===0?'checked':''}>
      <div>
        <div class="author-option-name">${esc(a.name)}</div>
        <div class="author-option-role">${esc(a.role)}</div>
      </div>
    </label>
  `).join('');
  // mark first as selected
  container.querySelector('.author-option').classList.add('selected');
}

function selectAuthorOption(el) {
  document.querySelectorAll('.author-option').forEach(o => o.classList.remove('selected'));
  el.classList.add('selected');
}

// ── LOGIN MODAL ───────────────────────────────────────────
function openLoginModal() {
  document.getElementById('loginModal').classList.add('active');
  document.getElementById('loginPassword').value = '';
  document.getElementById('loginError').textContent = '';
  setTimeout(() => document.getElementById('loginPassword').focus(), 100);
}

function closeLoginModal() {
  document.getElementById('loginModal').classList.remove('active');
}

function attemptLogin() {
  const selected = document.querySelector('input[name="authorSelect"]:checked');
  if (!selected) return;
  const idx      = parseInt(selected.value);
  const author   = AUTHORS[idx];
  const password = document.getElementById('loginPassword').value;

  if (password === author.password) {
    currentAuthor = author;
    closeLoginModal();
    updateNavForAuthor();
    showToast('Welcome back, ' + author.name.split(' ')[0], 'success');
  } else {
    document.getElementById('loginError').textContent = 'Incorrect password. Try again.';
    document.getElementById('loginPassword').value = '';
    document.getElementById('loginPassword').focus();
  }
}

function signOut() {
  currentAuthor = null;
  updateNavForAuthor();
  showToast('Signed out', 'success');
}

function updateNavForAuthor() {
  const isAuthor = !!currentAuthor;
  document.getElementById('newPostBtn').style.display      = isAuthor ? 'inline-block' : 'none';
  document.getElementById('authorControls').style.display  = isAuthor ? 'flex' : 'none';
  document.getElementById('authorLoginLink').style.display = isAuthor ? 'none' : 'inline';
  if (isAuthor) {
    document.getElementById('authorBadge').textContent = '✦ ' + currentAuthor.name;
  }
}

// ── UPLOAD MODAL ──────────────────────────────────────────
function openUploadModal() {
  if (!currentAuthor) { openLoginModal(); return; }
  document.getElementById('authorName').value = currentAuthor.name;
  document.getElementById('uploadModal').classList.add('active');
}

function closeUploadModal() {
  document.getElementById('uploadModal').classList.remove('active');
  selectedFile = null;
  document.getElementById('fileInput').value = '';
  document.getElementById('fileSelected').textContent = '';
  document.getElementById('customTitle').value = '';
  document.getElementById('publishBtn').disabled = true;
}

document.getElementById('uploadModal').addEventListener('click', e => {
  if (e.target === document.getElementById('uploadModal')) closeUploadModal();
});

document.getElementById('loginModal').addEventListener('click', e => {
  if (e.target === document.getElementById('loginModal')) closeLoginModal();
});

// ── DRAG & DROP ───────────────────────────────────────────
const dropZone = document.getElementById('dropZone');
const fileInput = document.getElementById('fileInput');

dropZone.addEventListener('dragover', e => { e.preventDefault(); dropZone.classList.add('dragover'); });
dropZone.addEventListener('dragleave', () => dropZone.classList.remove('dragover'));
dropZone.addEventListener('drop', e => {
  e.preventDefault(); dropZone.classList.remove('dragover');
  if (e.dataTransfer.files[0]) handleFile(e.dataTransfer.files[0]);
});
fileInput.addEventListener('change', e => { if (e.target.files[0]) handleFile(e.target.files[0]); });

function handleFile(file) {
  if (!file.name.endsWith('.docx')) { showToast('Please upload a .docx file', 'error'); return; }
  selectedFile = file;
  document.getElementById('fileSelected').textContent = '✓ ' + file.name;
  document.getElementById('publishBtn').disabled = false;
}

// ── PUBLISH ───────────────────────────────────────────────
async function publishPost() {
  if (!selectedFile || !currentAuthor) return;
  const btn = document.getElementById('publishBtn');
  btn.textContent = 'Processing…'; btn.disabled = true;

  try {
    const arrayBuffer = await selectedFile.arrayBuffer();
    const result = await mammoth.convertToHtml({ arrayBuffer });
    const customTitle = document.getElementById('customTitle').value.trim();
    const title = customTitle || selectedFile.name.replace('.docx','').replace(/[-_]/g,' ');

    const tempDiv = document.createElement('div');
    tempDiv.innerHTML = result.value;
    const excerpt = (tempDiv.textContent || '').slice(0,200).trim() + '…';

    const post = {
      id:      Date.now(),
      title,
      author:  currentAuthor.name,
      role:    currentAuthor.role,
      date:    new Date().toLocaleDateString('en-US', { year:'numeric', month:'long', day:'numeric' }),
      html:    result.value,
      excerpt,
    };

    posts.unshift(post);
    localStorage.setItem('journal_posts', JSON.stringify(posts));
    closeUploadModal();
    renderAll();
    showToast('Post published successfully', 'success');
  } catch (err) {
    showToast('Failed to parse document. Try re-saving as .docx.', 'error');
    btn.textContent = 'Publish Post'; btn.disabled = false;
  }
}

// ── RENDER ────────────────────────────────────────────────
function renderAll() {
  renderFeatured(); renderGrid();
  document.getElementById('footerCount').textContent =
    posts.length + (posts.length === 1 ? ' entry' : ' entries') + ' published';
}

function renderFeatured() {
  const el = document.getElementById('featuredSection');
  if (!posts.length) { el.innerHTML = ''; return; }
  const p = posts[0];
  el.innerHTML = `
    <div class="featured-post">
      <div>
        <div class="featured-label">★ Featured</div>
        <h2 onclick="openReader(${p.id})">${esc(p.title)}</h2>
        <div class="post-meta">${esc(p.author)} &nbsp;·&nbsp; ${esc(p.date)}</div>
        <p class="post-excerpt">${esc(p.excerpt)}</p>
        <button class="read-more" onclick="openReader(${p.id})">Read Full Post →</button>
      </div>
      <div class="featured-image-placeholder">
        <span class="placeholder-text">${esc(p.title[0]||'?')}</span>
      </div>
    </div>`;
}

function renderGrid() {
  const grid = document.getElementById('postsGrid');
  const list = posts.length > 1 ? posts.slice(1) : [];
  if (!posts.length) {
    grid.innerHTML = `<div class="empty-state"><p>No entries yet.</p><span>Authors can sign in to publish the first piece.</span></div>`;
    return;
  }
  if (!list.length) {
    grid.innerHTML = `<div class="empty-state"><p>More to come.</p><span>Upload another .docx to add a second entry.</span></div>`;
    return;
  }
  grid.innerHTML = list.map(p => `
    <div class="post-card" onclick="openReader(${p.id})">
      <hr class="post-card-divider"/>
      <div class="post-card-number">№ ${String(posts.indexOf(p)+1).padStart(2,'0')}</div>
      <h4>${esc(p.title)}</h4>
      <div class="post-meta">${esc(p.author)} · ${esc(p.date)}</div>
      <p>${esc(p.excerpt)}</p>
    </div>`).join('');
}

// ── READER ────────────────────────────────────────────────
function openReader(id) {
  const post = posts.find(p => p.id === id);
  if (!post) return;
  document.getElementById('readerTitle').textContent = post.title;
  document.getElementById('readerMeta').textContent  = `By ${post.author}  ·  ${post.date}`;
  document.getElementById('readerDate').textContent  = post.date;
  document.getElementById('readerBody').innerHTML    = post.html;
  document.getElementById('readerOverlay').classList.add('active');
  window.scrollTo(0,0);
}

function closeReader() {
  document.getElementById('readerOverlay').classList.remove('active');
}

// ── TOAST ─────────────────────────────────────────────────
function showToast(msg, type='success') {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.className = `toast ${type} show`;
  setTimeout(() => t.classList.remove('show'), 3500);
}

// ── UTIL ──────────────────────────────────────────────────
function esc(str) {
  return String(str)
    .replace(/&/g,'&amp;').replace(/</g,'&lt;')
    .replace(/>/g,'&gt;').replace(/"/g,'&quot;');
}
</script>
</body>
</html>
