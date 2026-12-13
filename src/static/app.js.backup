// Mapping of file extensions to language names for highlighting
const EXT = {
  abnf:'abnf', adoc:'asciidoc', asciidoc:'asciidoc',
  ahk:'autohotkey', ahkl:'autohotkey', au3:'autoit', awk:'awk', gawk:'awk',
  as:'actionscript', adb:'ada', ads:'ada', ada:'ada',
  apacheconf:'apache', vhost:'apache', applescript:'applescript', scpt:'applescript',
  sh:'bash', bash:'bash', zsh:'bash', ksh:'bash',
  bas:'basic', bb:'basic', bf:'brainfuck', bnf:'bnf', bsl:'1c', os:'1c',
  c:'c', h:'c', cs:'csharp', csx:'csharp',
  cpp:'cpp', cc:'cpp', cxx:'cpp', hpp:'cpp', hh:'cpp', hxx:'cpp',
  capnp:'capnproto', chpl:'chapel',
  clj:'clojure', cljs:'clojure', cljc:'clojure', edn:'clojure',
  cmake:'cmake', coffee:'coffeescript', cson:'coffeescript', cr:'crystal', css:'css',
  d:'d', dart:'dart', dpr:'delphi', dfm:'delphi', pas:'delphi', int:'delphi',
  diff:'diff', patch:'diff', jinja:'django', jinja2:'django', j2:'django',
  dockerfile:'dockerfile', bat:'dos', cmd:'dos', dts:'dts', dtsi:'dts',
  ebnf:'ebnf', ex:'elixir', exs:'elixir', elm:'elm',
  erl:'erlang', hrl:'erlang', escript:'erlang',
  f:'fortran', f90:'fortran', f95:'fortran', f03:'fortran', for:'fortran',
  fs:'fsharp', fsx:'fsharp', fsi:'fsharp', flix:'flix',
  glsl:'glsl', vert:'glsl', frag:'glsl', gml:'gml', go:'go',
  gradle:'gradle', gql:'graphql', graphql:'graphql',
  groovy:'groovy', gvy:'groovy', gy:'groovy', gsh:'groovy',
  hbs:'handlebars', handlebars:'handlebars',
  hs:'haskell', lhs:'haskell', hx:'haxe', hxml:'haxe',
  html:'html', htm:'html', xhtml:'html', http:'http', hy:'hy',
  ini:'ini', cfg:'ini', prefs:'ini', conf:'ini', properties:'ini',
  java:'java', js:'javascript', mjs:'javascript', cjs:'javascript', jsx:'javascript',
  json:'json', jsonc:'json', jl:'julia',
  kt:'kotlin', kts:'kotlin',
  tex:'latex', ltx:'latex', lean:'lean', less:'less', ldif:'ldif',
  lisp:'lisp', lsp:'lisp', ls:'livescript', ll:'llvm', lua:'lua',
  mk:'makefile', mak:'makefile', make:'makefile',
  md:'markdown', markdown:'markdown', mkd:'markdown', mkdown:'markdown', mdx:'markdown',
  mel:'mel', moo:'mercury', mips:'mipsasm', mm:'objectivec',
  ml:'ocaml', mli:'ocaml', mll:'ocaml', mly:'ocaml',
  nginx:'nginx', nginxconf:'nginx', nim:'nim', nims:'nim',
  nix:'nix', nsi:'nsis', nsh:'nsis',
  pl:'perl', pm:'perl', perl:'perl', pde:'processing',
  php:'php', phtml:'php', php3:'php', php4:'php', php5:'php', php7:'php',
  txt:'plaintext', text:'plaintext', log:'plaintext',
  pony:'pony', ps1:'powershell', psm1:'powershell', psd1:'powershell',
  pro:'prolog', prolog:'prolog', proto:'protobuf', pp:'puppet',
  py:'python', pyw:'python', gyp:'python', gypi:'python',
  q:'q', k:'q', qml:'qml', r:'r', re:'reasonml', rei:'reasonml',
  rb:'ruby', gemspec:'ruby', podspec:'ruby', rake:'ruby', erb:'ruby', ru:'ruby',
  rs:'rust', sas:'sas', scala:'scala', sc:'scala',
  scss:'scss', sass:'scss', scm:'scheme', sls:'scheme', ss:'scheme', sch:'scheme',
  sci:'scilab', sce:'scilab', scad:'openscad', smali:'smali', st:'smalltalk',
  sml:'sml', sig:'sml', sol:'solidity', sql:'sql', stan:'stan',
  do:'stata', ado:'stata', styl:'stylus', swift:'swift',
  tcl:'tcl', tk:'tcl', thrift:'thrift', toml:'toml', twig:'twig',
  ts:'typescript', tsx:'typescript', mts:'typescript', cts:'typescript',
  vala:'vala', vapi:'vala', vb:'vbnet', vbs:'vbscript',
  v:'verilog', sv:'verilog', svh:'verilog', vhd:'vhdl', vhdl:'vhdl', vim:'vim',
  wasm:'wasm', wat:'wasm', wren:'wren',
  asm:'x86asm', nasm:'x86asm', s:'x86asm',
  xml:'xml', rss:'xml', atom:'xml', xsd:'xml', xsl:'xml', xslt:'xml',
  plist:'xml', wsf:'xml', svg:'xml',
  xq:'xquery', xqm:'xquery', xqs:'xquery', xquery:'xquery',
  yaml:'yaml', yml:'yaml', zep:'zephir',
};

// DOM Elements & States
const editor = document.getElementById('editor');
const viewer = document.getElementById('viewer');
const viewerCode = document.getElementById('viewer-code');
const gutter = document.getElementById('gutter');
const toast = document.getElementById('toast');
const btnSave = document.getElementById('btn-save');
const btnNew = document.getElementById('btn-new');
const btnDuplicate = document.getElementById('btn-duplicate');
const btnRaw = document.getElementById('btn-raw');
const btnPasswordToggle = document.getElementById('btn-password-toggle');
const passwordGate = document.getElementById('password-gate');
const passwordGateForm = document.getElementById('password-gate-form');
const gatePasswordInput = document.getElementById('gate-password');
const passwordSetter = document.getElementById('password-setter');
const passwordSetterForm = document.getElementById('password-setter-form');
const setterPasswordInput = document.getElementById('setter-password');
const btnClearPassword = document.getElementById('btn-clear-password');
const btnCancelPassword = document.getElementById('btn-cancel-password');

let state = { mode: 'edit', pasteId: null, lang: null, content: '', currentPassword: '' };
let toastTimer = null;
let rafPending = false;
let currentLine = 1;

/**
 * Displays a toast message for a specified duration.
 * @param {string} msg - The message to display in the toast.
 * @param {number} [dur=2200] - The duration in milliseconds to display the toast (default: 2200).
 */
function showToast(msg, dur = 2200) {
  if (toastTimer) clearTimeout(toastTimer);
  toast.textContent = msg;
  toast.classList.add('show');
  if (dur > 0) toastTimer = setTimeout(() => toast.classList.remove('show'), dur);
}

/**
 * Dismisses the toast message.
 */
function dismissToast() {
  if (toastTimer) clearTimeout(toastTimer);
  toast.classList.remove('show');
}

/**
 * Ensures that the highlight.js library is loaded and ready for use.
 * @returns {Promise<void>}
 */
let hljsReady = null;

function ensureHljs() {
  if (typeof hljs !== 'undefined') return Promise.resolve();
  if (hljsReady) return hljsReady;
  hljsReady = new Promise((resolve) => {
    if (!document.getElementById('hljs-theme')) {
      const l = document.createElement('link');
      l.id = 'hljs-theme';
      l.rel = 'stylesheet';
      l.href = '/vendor/github.min.css';
      document.head.appendChild(l);
    }
    const s = document.createElement('script');
    s.src = '/vendor/highlight.min.js';
    s.onload = resolve;
    s.onerror = resolve;
    document.head.appendChild(s);
  });
  return hljsReady;
}

/**
 * Updates the line gutter based on the number of lines in the content.
 * @param {number} lines - The number of lines in the content.
 * @param {number} active - The active line number to highlight.
 */
function updateGutter(lines, active) {
  const existing = gutter.children.length;
  if (lines > existing) {
    const frag = document.createDocumentFragment();
    for (let i = existing + 1; i <= lines; i++) {
      const s = document.createElement('span');
      s.textContent = i;
      frag.appendChild(s);
    }
    gutter.appendChild(frag);
  } else {
    while (gutter.children.length > lines) gutter.removeChild(gutter.lastChild);
  }
  const prev = gutter.querySelector('.current');
  if (prev) prev.classList.remove('current');
  const cur = gutter.children[active - 1];
  if (cur) cur.classList.add('current');
  gutter.scrollTop = viewer.classList.contains('hidden') ? editor.scrollTop : viewer.scrollTop;
}

/**
 * Schedules an update to the line gutter.
 */
function scheduleGutterUpdate() {
  if (rafPending) return;
  rafPending = true;
  requestAnimationFrame(() => {
    rafPending = false;
    const lines = editor.value.split('\n').length;
    const pos = editor.selectionStart;
    const before = editor.value.slice(0, pos);
    currentLine = before.split('\n').length;
    updateGutter(lines, currentLine);
  });
}

/**
 * Schedules an update to the line gutter when the editor content changes.
 */
editor.addEventListener('input', () => {
  scheduleGutterUpdate();
});

/**
 * Requests that a callback be run at the next idle period.
 * @param {IdleRequestCallback} callback The callback function to execute at the next idle period.
 */
const idleCall = window.requestIdleCallback || ((cb) => setTimeout(cb, 1));
idleCall(() => {
  let typingTimer = null;
  editor.addEventListener('input', () => {
    document.body.classList.add('typing');
    clearTimeout(typingTimer);
    typingTimer = setTimeout(() => document.body.classList.remove('typing'), 800);
  });
});

editor.addEventListener('keyup', scheduleGutterUpdate);
editor.addEventListener('click', scheduleGutterUpdate);

editor.addEventListener('scroll', () => {
  gutter.scrollTop = editor.scrollTop;
});

editor.addEventListener('keydown', (e) => {
  if (e.key === 'Tab') {
    e.preventDefault();
    const s = editor.selectionStart;
    const end = editor.selectionEnd;
    editor.value = editor.value.slice(0, s) + '\t' + editor.value.slice(end);
    editor.selectionStart = editor.selectionEnd = s + 1;
    scheduleGutterUpdate();
  }
  if ((e.ctrlKey || e.metaKey) && !e.shiftKey && e.key === 's') { e.preventDefault(); save(); }
  if ((e.ctrlKey || e.metaKey) && !e.shiftKey && e.key === 'n') { e.preventDefault(); newPaste(); }
});

document.addEventListener('keydown', (e) => {
  if ((e.ctrlKey || e.metaKey) && !e.shiftKey && e.key === 'd' && state.mode === 'view') { e.preventDefault(); duplicate(); }
});

viewer.addEventListener('scroll', () => { gutter.scrollTop = viewer.scrollTop; });

/**
 * Switches the application to edit mode.
 */
function setEditMode() {
  state.mode = 'edit';
  document.title = 'RPS - New Paste';
  const metaRobots = document.querySelector('meta[name="robots"]');
  if (metaRobots) metaRobots.setAttribute('content', 'index, follow');
  editor.classList.remove('hidden');
  viewer.classList.add('hidden');
  btnSave.classList.remove('hidden');
  btnSave.disabled = false;
  btnSave.removeAttribute('aria-disabled');
  btnDuplicate.classList.add('hidden');
  btnRaw.classList.add('hidden');

  // Ensure password gate modal is hidden
  passwordGate.classList.add('hidden');
  document.getElementById('content').classList.remove('hidden');
  document.getElementById('toolbar').classList.remove('hidden');

  // Manage password UI inputs
  btnPasswordToggle.classList.remove('hidden');
  if (state.currentPassword) {
    btnPasswordToggle.classList.add('active-mode');
  } else {
    btnPasswordToggle.classList.remove('active-mode');
  }

  scheduleGutterUpdate();
  editor.focus();
}

/**
 * Switches the application to view mode.
 * @param {string} content - The content of the paste to display.
 * @param {string} lang - The language of the paste to display.
 * @param {boolean} [justSaved=false] - Whether the page was just saved.
 */
async function setViewMode(content, lang, justSaved = false) {
  state.mode = 'view';
  state.content = content;
  state.lang = lang;
  document.title = 'RPS - Viewing Paste';
  const metaRobots = document.querySelector('meta[name="robots"]');
  if (metaRobots) metaRobots.setAttribute('content', 'noindex, nofollow');

  viewerCode.textContent = content;
  viewerCode.className = '';

  const lines = content.split('\n').length;
  updateGutter(lines, 1);

  document.getElementById('content').classList.remove('hidden');
  document.getElementById('toolbar').classList.remove('hidden');
  editor.classList.add('hidden');
  viewer.classList.remove('hidden');
  btnSave.classList.add('hidden');
  btnDuplicate.classList.remove('hidden');
  btnRaw.classList.remove('hidden');

  // Hide editing password controls in view mode
  btnPasswordToggle.classList.add('hidden');

  // Update Raw link with password query if needed
  if (state.pasteId) {
    let url = '/raw/' + state.pasteId;
    if (state.currentPassword) {
      url += '?password=' + encodeURIComponent(state.currentPassword);
    }
    btnRaw.href = url;
  } else {
    btnRaw.href = '#';
  }

  viewer.focus();

  if (justSaved) {
    showToast('Saved...', 2000);
    if (!window.location.pathname.includes('.')) {
      const savedPasteId = state.pasteId;
      setTimeout(() => {
        if (state.mode === 'view' && state.pasteId === savedPasteId) {
          showToast('Tip: Add a file extension to the URL (e.g. .rs) for syntax highlighting.', 6000);
        }
      }, 2000);
    }
  } else if (lang === 'unrecognized') {
    showToast('Language not recognised. Displaying as plaintext.', 4000);
  } else if (lang && lang !== 'plaintext') {
    showToast('Loading syntax highlighting...', 0);
    await ensureHljs();
    dismissToast();
    if (typeof hljs !== 'undefined') {
      viewerCode.className = 'language-' + lang;
      hljs.highlightElement(viewerCode);
    }
  } else if (!window.location.pathname.includes('.')) {
    showToast('Tip: Add a file extension to the URL (e.g. .rs) for syntax highlighting.', 6000);
  }
}

/**
 * Switches the application to loading mode to allow instant page render.
 * @param {string} id - The ID of the paste being loaded.
 */
function setLoadingMode(id) {
  state.mode = 'loading';
  state.pasteId = id;
  state.content = '';
  document.title = 'RPS - Loading...';

  viewerCode.textContent = 'Loading paste contents...';
  viewerCode.className = 'loading-placeholder';

  updateGutter(1, 1);

  document.getElementById('content').classList.remove('hidden');
  document.getElementById('toolbar').classList.remove('hidden');
  editor.classList.add('hidden');
  viewer.classList.remove('hidden');
  btnSave.classList.add('hidden');
  btnDuplicate.classList.add('hidden');
  btnRaw.classList.add('hidden');

  // Hide password editing elements
  btnPasswordToggle.classList.add('hidden');

  viewer.focus();
}

/**
 * Duplicates the current paste and switches to edit mode.
 */
function duplicate() {
  editor.value = state.content;
  state.currentPassword = '';
  btnPasswordToggle.classList.remove('active-mode');
  history.pushState(null, '', '/');
  setEditMode();
  scheduleGutterUpdate();
}

/**
 * Creates a new paste.
 */
function newPaste() {
  if (state.mode === 'edit' && editor.value.trim() && !confirm('Are you sure you want to discard your current changes and start a new paste?')) {
    return;
  }
  editor.value = '';
  state.currentPassword = '';
  btnPasswordToggle.classList.remove('active-mode');
  history.pushState(null, '', '/');
  setEditMode();
}

/**
 * Saves the current paste to the server.
 */
async function save() {
  if (btnSave.disabled) return;
  const content = editor.value;
  if (!content.trim()) { showToast('Nothing to save.'); return; }
  btnSave.disabled = true;
  btnSave.setAttribute('aria-disabled', 'true');
  showToast('Saving...', 0);

  const payload = { content };
  if (state.currentPassword) {
    payload.password = state.currentPassword;
  }

  try {
    const res = await fetch('/api/paste', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
    });
    if (!res.ok) {
      const errMsg = await res.text();
      throw new Error(errMsg || 'Save failed. Try again.');
    }
    const { id } = await res.json();
    dismissToast();
    btnSave.disabled = false;
    btnSave.removeAttribute('aria-disabled');
    history.pushState({ id }, '', '/' + id);
    state.pasteId = id;
    setViewMode(content, null, true);
  } catch (e) {
    showToast(e.message || 'Save failed. Try again.');
    btnSave.disabled = false;
    btnSave.removeAttribute('aria-disabled');
  }
}

/**
 * Loads a paste from the server and switches to view mode.
 * @param {string} id - The ID of the paste to load.
 * @param {string} lang - The language of the paste to display.
 */
async function loadPaste(id, lang, password = null) {
  setLoadingMode(id);
  showToast('Loading paste...', 0);
  try {
    const headers = {};
    if (password) {
      headers['X-Paste-Password'] = password;
    }
    const res = await fetch('/api/paste/' + id, { headers });

    if (res.status === 401) {
      dismissToast();
      state.pasteId = id;
      state.lang = lang;

      // Hide content background until correct password entered
      document.getElementById('content').classList.add('hidden');
      document.getElementById('toolbar').classList.add('hidden');

      // Unhide password gate overlay
      passwordGate.classList.remove('hidden');
      gatePasswordInput.value = '';
      setPasswordVisible(gatePasswordInput.parentElement, false);
      gatePasswordInput.focus();

      if (password) {
        showToast('Incorrect password.');
      }
      return;
    }

    if (res.status === 404) {
      editor.value = 'Paste not found or has expired.';
      history.pushState(null, '', '/');
      setEditMode();
      showToast('Paste not found.');
      return;
    }
    if (!res.ok) {
      const errMsg = await res.text();
      throw new Error(errMsg || 'Failed to load paste.');
    }
    const data = await res.json();
    dismissToast();
    state.pasteId = id;
    if (password) {
      state.currentPassword = password;
    }
    passwordGate.classList.add('hidden');
    setViewMode(data.content, lang || data.language || null);
  } catch (e) {
    editor.value = '';
    setEditMode();
    showToast(e.message || 'Failed to load paste.');
  }
}



/**
 * Regular expression to validate standard URL paste IDs.
 * @constant {RegExp}
 */
const PASTE_ID_RE = /^[a-zA-Z0-9_-]{1,64}$/;

/**
 * Extracts the requested paste ID and mapped language extension from the URL path.
 * @param {string} path - The raw URL pathname.
 * @returns {{id: string|null, lang: string|null}} Object containing parsed ID and language.
 */
function parsePath(path) {
  const clean = path.replace(/^\//, '');
  if (!clean) return { id: null, lang: null };
  const dot = clean.lastIndexOf('.');
  if (dot > 0) {
    const id = clean.slice(0, dot);
    if (!PASTE_ID_RE.test(id)) return { id: null, lang: null };
    const ext = clean.slice(dot + 1).toLowerCase();
    return { id, lang: EXT[ext] || 'unrecognized' };
  }
  if (!PASTE_ID_RE.test(clean)) return { id: null, lang: null };
  return { id: clean, lang: null };
}

/**
 * Determines application behavior based on the current URL route.
 * @param {string} path - The URL pathname to process.
 */
function handlePath(path) {
  const { id, lang } = parsePath(path);
  if (!id) {
    setEditMode();
  } else {
    loadPaste(id, lang);
  }
}

/**
 * Listens for browser history traversal events to update view state.
 */
window.addEventListener('popstate', () => handlePath(window.location.pathname));

// Initial route handling on page load.
handlePath(window.location.pathname);

/**
 * Immediately invoked function expression to restore duplicated editor contents from session storage.
 */
(function () {
  try {
    const dup = sessionStorage.getItem('rps_duplicate');
    if (dup) {
      sessionStorage.removeItem('rps_duplicate');
      editor.value = dup;
      scheduleGutterUpdate();
    }
  } catch {}
}());
// END: To be removed / reworked heavily

// Event Listeners for action buttons
btnSave.addEventListener('click', save);
btnNew.addEventListener('click', newPaste);
btnDuplicate.addEventListener('click', duplicate);

/**
 * Validates password constraints (4-72 chars, printable ASCII, no spaces).
 * @param {string} password - The password to validate.
 * @returns {string|null} Null if valid, or an error message string if invalid.
 */
function validatePassword(password) {
  if (password.length < 4) {
    return 'Password must be at least 4 chars long';
  }
  if (password.length > 72) {
    return 'Password must be at most 72 chars long';
  }
  for (let i = 0; i < password.length; i++) {
    const code = password.charCodeAt(i);
    // ASCII range 33-126 (printable without space)
    if (code < 33 || code > 126) {
      return 'Password must contain only printable ASCII characters and no spaces';
    }
  }
  return null;
}

// Toggle password input visibility in edit mode by opening setter modal
btnPasswordToggle.addEventListener('click', () => {
  if (state.mode !== 'edit') return;
  setterPasswordInput.value = state.currentPassword;
  setPasswordVisible(setterPasswordInput.parentElement, false);
  passwordSetter.classList.remove('hidden');
  setterPasswordInput.focus();
});

// Setter modal Apply
passwordSetterForm.addEventListener('submit', (e) => {
  e.preventDefault();
  const val = setterPasswordInput.value;
  if (val) {
    const errorMsg = validatePassword(val);
    if (errorMsg) {
      showToast(errorMsg);
      return;
    }
    state.currentPassword = val;
    btnPasswordToggle.classList.add('active-mode');
  } else {
    state.currentPassword = '';
    btnPasswordToggle.classList.remove('active-mode');
  }
  passwordSetter.classList.add('hidden');
});

// Setter modal Clear
btnClearPassword.addEventListener('click', () => {
  state.currentPassword = '';
  setterPasswordInput.value = '';
  btnPasswordToggle.classList.remove('active-mode');
  passwordSetter.classList.add('hidden');
});

// Setter modal Cancel
btnCancelPassword.addEventListener('click', () => {
  passwordSetter.classList.add('hidden');
});

// Unlock protected paste
passwordGateForm.addEventListener('submit', (e) => {
  e.preventDefault();
  const enteredPassword = gatePasswordInput.value;
  if (!enteredPassword) return;
  if (enteredPassword.length > 72) {
    showToast('Password exceeds maximum length');
    return;
  }
  loadPaste(state.pasteId, state.lang, enteredPassword);
});

/**
 * Sets whether a password field's value is visible and syncs its peek button.
 */
function setPasswordVisible(field, visible) {
  const input = field.querySelector('input');
  const peek = field.querySelector('.password-peek');
  input.type = visible ? 'text' : 'password';
  peek.setAttribute('aria-pressed', String(visible));
  peek.setAttribute('aria-label', visible ? 'Hide password' : 'Show password');
}

// Toggle password peeking on modal password fields
document.querySelectorAll('.password-field').forEach((field) => {
  const input = field.querySelector('input');
  field.querySelector('.password-peek').addEventListener('click', () => {
    setPasswordVisible(field, input.type === 'password');
    input.focus();
  });
});
