import * as pdfjsLib from './vendor/pdf.min.mjs';

pdfjsLib.GlobalWorkerOptions.workerSrc = './vendor/pdf.worker.min.mjs';

const { PDFDocument, degrees } = window.PDFLib;

// ---------- 狀態 ----------
// sources: 每個載入的 PDF（保留原始位元組供 pdf-lib 使用，及 pdf.js 文件供縮圖）
// pages:   目前工作集合，依顯示順序排列；可重排、刪除、旋轉
const state = {
  sources: [],   // { name, bytes, pdfjsDoc }
  pages: [],     // { id, sourceIndex, pageIndex, rotation, selected }
};
let nextId = 1;

// ---------- DOM ----------
const el = (id) => document.getElementById(id);
const dropZone = el('dropZone');
const editor = el('editor');
const pageGrid = el('pageGrid');
const fileInput = el('fileInput');
const overlay = el('overlay');
const overlayText = el('overlayText');

// ---------- 工具函式 ----------
function showOverlay(text = '處理中…') {
  overlayText.textContent = text;
  overlay.hidden = false;
}
function hideOverlay() { overlay.hidden = true; }

let toastTimer;
function toast(msg, isError = false) {
  const t = el('toast');
  t.textContent = msg;
  t.classList.toggle('error', isError);
  t.hidden = false;
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => { t.hidden = true; }, 3000);
}

function selectedPages() { return state.pages.filter(p => p.selected); }

function updateSelCount() {
  const n = selectedPages().length;
  el('selCount').textContent = `已選 ${n} 頁`;
  el('extractBtn').disabled = n === 0;
  el('deleteBtn').disabled = n === 0;
  el('rotateLeftBtn').disabled = n === 0;
  el('rotateRightBtn').disabled = n === 0;
}

// ---------- 載入 PDF ----------
async function loadFiles(fileList) {
  const files = [...fileList].filter(f =>
    f.type === 'application/pdf' || f.name.toLowerCase().endsWith('.pdf'));
  if (files.length === 0) { toast('請選擇 PDF 檔案', true); return; }

  showOverlay('載入中…');
  try {
    for (const file of files) {
      const buf = new Uint8Array(await file.arrayBuffer());
      // pdf.js 會轉移 buffer，故各自複製一份
      const pdfjsDoc = await pdfjsLib.getDocument({ data: buf.slice() }).promise;
      const sourceIndex = state.sources.length;
      state.sources.push({ name: file.name, bytes: buf, pdfjsDoc });
      for (let i = 0; i < pdfjsDoc.numPages; i++) {
        state.pages.push({ id: nextId++, sourceIndex, pageIndex: i, rotation: 0, selected: false });
      }
    }
    dropZone.hidden = true;
    editor.hidden = false;
    await render();
    updateSelCount();
    toast(`已載入，共 ${state.pages.length} 頁`);
  } catch (err) {
    console.error(err);
    toast('載入失敗：' + err.message, true);
  } finally {
    hideOverlay();
  }
}

// ---------- 縮圖渲染 ----------
async function renderThumbnail(canvas, page) {
  const src = state.sources[page.sourceIndex];
  const pdfPage = await src.pdfjsDoc.getPage(page.pageIndex + 1);
  // 基礎 viewport（不含使用者新增旋轉），再加上 page.rotation
  const baseRotation = pdfPage.rotate;
  const viewport = pdfPage.getViewport({ scale: 1, rotation: (baseRotation + page.rotation) % 360 });
  const targetW = 220;
  const scale = targetW / viewport.width;
  const vp = pdfPage.getViewport({ scale, rotation: (baseRotation + page.rotation) % 360 });
  const ratio = window.devicePixelRatio || 1;
  canvas.width = Math.ceil(vp.width * ratio);
  canvas.height = Math.ceil(vp.height * ratio);
  canvas.style.width = vp.width + 'px';
  canvas.style.height = vp.height + 'px';
  const ctx = canvas.getContext('2d');
  ctx.scale(ratio, ratio);
  await pdfPage.render({ canvasContext: ctx, viewport: vp }).promise;
}

async function render() {
  pageGrid.innerHTML = '';
  for (let idx = 0; idx < state.pages.length; idx++) {
    const page = state.pages[idx];
    const card = document.createElement('div');
    card.className = 'page-card' + (page.selected ? ' selected' : '');
    card.dataset.id = page.id;
    card.draggable = true;

    const wrap = document.createElement('div');
    wrap.className = 'thumb-wrap';
    const canvas = document.createElement('canvas');
    wrap.appendChild(canvas);
    applyWatermarkOverlay(wrap, page);

    const check = document.createElement('div');
    check.className = 'check';
    check.textContent = '✓';

    const srcTag = document.createElement('div');
    srcTag.className = 'src-tag';
    srcTag.textContent = state.sources[page.sourceIndex].name;
    srcTag.title = state.sources[page.sourceIndex].name;

    const meta = document.createElement('div');
    meta.className = 'page-meta';
    const numSpan = document.createElement('span');
    numSpan.className = 'page-num';
    numSpan.textContent = `第 ${idx + 1} 頁`;
    meta.appendChild(numSpan);
    if (page.rotation % 360 !== 0) {
      const rot = document.createElement('span');
      rot.className = 'rot-badge';
      rot.textContent = `${((page.rotation % 360) + 360) % 360}°`;
      meta.appendChild(rot);
    }

    card.append(check, srcTag, wrap, meta);
    pageGrid.appendChild(card);

    // 點擊選取（拖曳時不觸發）
    card.addEventListener('click', () => {
      page.selected = !page.selected;
      card.classList.toggle('selected', page.selected);
      updateSelCount();
    });

    attachDrag(card, page);

    // 渲染縮圖（非阻塞）
    renderThumbnail(canvas, page).catch(e => console.error('縮圖失敗', e));
  }
}

// 僅更新單張卡片縮圖與旋轉徽章（旋轉後使用，避免整頁重繪）
async function refreshCard(page) {
  const card = pageGrid.querySelector(`.page-card[data-id="${page.id}"]`);
  if (!card) return;
  const canvas = card.querySelector('canvas');
  await renderThumbnail(canvas, page);
  let badge = card.querySelector('.rot-badge');
  const norm = ((page.rotation % 360) + 360) % 360;
  if (norm === 0) { if (badge) badge.remove(); }
  else {
    if (!badge) {
      badge = document.createElement('span');
      badge.className = 'rot-badge';
      card.querySelector('.page-meta').appendChild(badge);
    }
    badge.textContent = `${norm}°`;
  }
}

// ---------- 拖曳排序 ----------
let dragSrcId = null;
function attachDrag(card, page) {
  card.addEventListener('dragstart', (e) => {
    dragSrcId = page.id;
    card.classList.add('dragging');
    e.dataTransfer.effectAllowed = 'move';
  });
  card.addEventListener('dragend', () => {
    dragSrcId = null;
    card.classList.remove('dragging');
    pageGrid.querySelectorAll('.drop-target').forEach(c => c.classList.remove('drop-target'));
  });
  card.addEventListener('dragover', (e) => {
    e.preventDefault();
    e.dataTransfer.dropEffect = 'move';
    if (page.id !== dragSrcId) card.classList.add('drop-target');
  });
  card.addEventListener('dragleave', () => card.classList.remove('drop-target'));
  card.addEventListener('drop', (e) => {
    e.preventDefault();
    card.classList.remove('drop-target');
    if (dragSrcId === null || dragSrcId === page.id) return;
    const from = state.pages.findIndex(p => p.id === dragSrcId);
    const to = state.pages.findIndex(p => p.id === page.id);
    const [moved] = state.pages.splice(from, 1);
    state.pages.splice(to, 0, moved);
    render();
  });
}

// ---------- 操作 ----------
function rotateSelected(delta) {
  const sel = selectedPages();
  if (sel.length === 0) return;
  sel.forEach(p => { p.rotation = (p.rotation + delta) % 360; refreshCard(p); });
}

function deleteSelected() {
  const sel = selectedPages();
  if (sel.length === 0) return;
  if (sel.length === state.pages.length) {
    toast('無法刪除全部頁面', true);
    return;
  }
  const ids = new Set(sel.map(p => p.id));
  state.pages = state.pages.filter(p => !ids.has(p.id));
  render();
  updateSelCount();
  toast(`已刪除 ${ids.size} 頁`);
}

// 依據傳入的頁面清單建立新的 PDF 位元組（保留順序、旋轉與浮水印）
async function buildPdf(pages) {
  const out = await PDFDocument.create();
  const cache = new Map();   // sourceIndex -> PDFLib 文件
  const wmCache = new Map(); // 浮水印設定 -> 已嵌入圖片，避免重複嵌入
  for (const p of pages) {
    let srcDoc = cache.get(p.sourceIndex);
    if (!srcDoc) {
      srcDoc = await PDFDocument.load(state.sources[p.sourceIndex].bytes, { ignoreEncryption: true });
      cache.set(p.sourceIndex, srcDoc);
    }
    const [copied] = await out.copyPages(srcDoc, [p.pageIndex]);
    if (p.rotation % 360 !== 0) {
      const base = copied.getRotation().angle;
      copied.setRotation(degrees((base + p.rotation) % 360));
    }
    out.addPage(copied);
    if (p.watermark && p.watermark.text) {
      const key = JSON.stringify(p.watermark);
      let entry = wmCache.get(key);
      if (!entry) {
        const png = await renderWatermarkPng(p.watermark);
        entry = { img: await out.embedPng(png.bytes), w: png.w, h: png.h };
        wmCache.set(key, entry);
      }
      drawWatermarkImage(copied, p.watermark, entry);
    }
  }
  return out.save();
}

// 以 canvas 將浮水印文字渲染成 PNG（支援中文等任意字元，使用系統字型）
async function renderWatermarkPng(wm) {
  const canvas = document.createElement('canvas');
  const ctx = canvas.getContext('2d');
  const font = `bold ${wm.size}px "Microsoft JhengHei", "PingFang TC", sans-serif`;
  ctx.font = font;
  const pad = Math.ceil(wm.size * 0.2);
  const w = Math.ceil(ctx.measureText(wm.text).width) + pad * 2;
  const h = Math.ceil(wm.size * 1.4);
  canvas.width = w; canvas.height = h;
  ctx.font = font;
  const c = wm.color;
  ctx.fillStyle = `rgb(${Math.round(c.r * 255)},${Math.round(c.g * 255)},${Math.round(c.b * 255)})`;
  ctx.textBaseline = 'middle';
  ctx.textAlign = 'left';
  ctx.fillText(wm.text, pad, h / 2);
  const blob = await new Promise(res => canvas.toBlob(res, 'image/png'));
  return { bytes: new Uint8Array(await blob.arrayBuffer()), w, h };
}

// 將浮水印圖片置中、依角度旋轉繪製於頁面（必要時等比縮小以容納於頁面）
function drawWatermarkImage(page, wm, entry) {
  const { width, height } = page.getSize();
  let tw = entry.w, th = entry.h;
  const maxW = width * 0.95;
  if (tw > maxW) { const s = maxW / tw; tw *= s; th *= s; }
  const theta = (wm.angle * Math.PI) / 180;
  const cos = Math.cos(theta), sin = Math.sin(theta);
  const cx = width / 2, cy = height / 2;
  // drawImage 以左下角為錨點並繞之旋轉，反推錨點使圖片中點對齊頁面中心
  const x = cx - (tw / 2 * cos - th / 2 * sin);
  const y = cy - (tw / 2 * sin + th / 2 * cos);
  page.drawImage(entry.img, { x, y, width: tw, height: th, opacity: wm.opacity, rotate: degrees(wm.angle) });
}

// 在縮圖上以 CSS 疊加浮水印預覽（近似，非實際渲染）
function applyWatermarkOverlay(wrap, page) {
  const old = wrap.querySelector('.wm-overlay');
  if (old) old.remove();
  if (!page.watermark || !page.watermark.text) return;
  const wm = page.watermark;
  const ov = document.createElement('div');
  ov.className = 'wm-overlay';
  const span = document.createElement('span');
  span.textContent = wm.text;
  const c = wm.color;
  span.style.color = `rgb(${Math.round(c.r*255)},${Math.round(c.g*255)},${Math.round(c.b*255)})`;
  span.style.opacity = wm.opacity;
  span.style.transform = `rotate(${-wm.angle}deg)`;
  span.style.fontSize = Math.max(10, wm.size * 0.28) + 'px';
  ov.appendChild(span);
  wrap.appendChild(ov);
}

function hexToRgb01(hex) {
  const m = /^#?([0-9a-f]{6})$/i.exec(hex);
  if (!m) return { r: 0.5, g: 0.5, b: 0.5 };
  const n = parseInt(m[1], 16);
  return { r: ((n >> 16) & 255) / 255, g: ((n >> 8) & 255) / 255, b: (n & 255) / 255 };
}

function downloadBlob(blob, filename) {
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = filename;
  document.body.appendChild(a);
  a.click();
  a.remove();
  setTimeout(() => URL.revokeObjectURL(url), 1000);
}
function download(bytes, filename) {
  downloadBlob(new Blob([bytes], { type: 'application/pdf' }), filename);
}

// ---------- 頁碼範圍解析（如 "1-5, 8, 11-13"）----------
function parseRanges(text, max) {
  const result = new Set();
  for (const part of text.split(',')) {
    const seg = part.trim();
    if (!seg) continue;
    const m = /^(\d+)\s*-\s*(\d+)$/.exec(seg);
    if (m) {
      let a = parseInt(m[1], 10), b = parseInt(m[2], 10);
      if (a > b) [a, b] = [b, a];
      for (let i = a; i <= b; i++) if (i >= 1 && i <= max) result.add(i);
    } else if (/^\d+$/.test(seg)) {
      const n = parseInt(seg, 10);
      if (n >= 1 && n <= max) result.add(n);
    } else {
      return null; // 格式錯誤
    }
  }
  return result;
}

function selectByRange() {
  const text = el('rangeInput').value.trim();
  if (!text) { toast('請輸入頁碼，例如 1-5, 8', true); return; }
  const set = parseRanges(text, state.pages.length);
  if (set === null) { toast('頁碼格式不正確', true); return; }
  if (set.size === 0) { toast('沒有符合的頁碼', true); return; }
  state.pages.forEach((p, i) => p.selected = set.has(i + 1));
  pageGrid.querySelectorAll('.page-card').forEach((c, i) => c.classList.toggle('selected', set.has(i + 1)));
  updateSelCount();
  toast(`已依範圍選取 ${set.size} 頁`);
}

// ---------- 最小化 ZIP 封裝（store，不壓縮）----------
const crcTable = (() => {
  const t = new Uint32Array(256);
  for (let n = 0; n < 256; n++) {
    let c = n;
    for (let k = 0; k < 8; k++) c = (c & 1) ? (0xEDB88320 ^ (c >>> 1)) : (c >>> 1);
    t[n] = c >>> 0;
  }
  return t;
})();
function crc32(u8) {
  let c = 0xFFFFFFFF;
  for (let i = 0; i < u8.length; i++) c = crcTable[(c ^ u8[i]) & 0xFF] ^ (c >>> 8);
  return (c ^ 0xFFFFFFFF) >>> 0;
}
function buildZip(files) {
  const enc = new TextEncoder();
  const chunks = [];
  const central = [];
  let offset = 0;
  const push = (u8) => { chunks.push(u8); offset += u8.length; };
  const u16 = (v) => new Uint8Array([v & 255, (v >> 8) & 255]);
  const u32 = (v) => new Uint8Array([v & 255, (v >> 8) & 255, (v >> 16) & 255, (v >>> 24) & 255]);

  for (const f of files) {
    const name = enc.encode(f.name);
    const data = f.data;
    const crc = crc32(data);
    const localOffset = offset;
    // 本地檔頭：UTF-8 旗標 (bit 11)，store
    push(u32(0x04034b50));
    push(u16(20)); push(u16(0x0800)); push(u16(0));
    push(u16(0)); push(u16(0));
    push(u32(crc)); push(u32(data.length)); push(u32(data.length));
    push(u16(name.length)); push(u16(0));
    push(name); push(data);
    // 中央目錄紀錄
    const cd = [];
    const cpush = (u8) => cd.push(u8);
    cpush(u32(0x02014b50));
    cpush(u16(20)); cpush(u16(20)); cpush(u16(0x0800)); cpush(u16(0));
    cpush(u16(0)); cpush(u16(0));
    cpush(u32(crc)); cpush(u32(data.length)); cpush(u32(data.length));
    cpush(u16(name.length)); cpush(u16(0)); cpush(u16(0));
    cpush(u16(0)); cpush(u16(0)); cpush(u32(0)); cpush(u32(localOffset));
    cpush(name);
    central.push(cd);
  }
  const cdStart = offset;
  let cdSize = 0;
  for (const cd of central) for (const u8 of cd) { push(u8); cdSize += u8.length; }
  // 結尾目錄紀錄 (EOCD)
  push(u32(0x06054b50));
  push(u16(0)); push(u16(0));
  push(u16(files.length)); push(u16(files.length));
  push(u32(cdSize)); push(u32(cdStart)); push(u16(0));

  return new Blob(chunks, { type: 'application/zip' });
}

// ---------- 分割 ----------
function buildSegments(mode, n) {
  const pages = state.pages;
  const segs = [];
  if (mode === 'each') {
    pages.forEach(p => segs.push([p]));
  } else if (mode === 'everyN') {
    const step = Math.max(1, n | 0);
    for (let i = 0; i < pages.length; i += step) segs.push(pages.slice(i, i + step));
  } else if (mode === 'selected') {
    let cur = null;
    pages.forEach((p, i) => {
      if (i === 0 || p.selected) { cur = []; segs.push(cur); }
      cur.push(p);
    });
  }
  return segs.filter(s => s.length > 0);
}

async function doSplit(mode, n) {
  const segs = buildSegments(mode, n);
  if (segs.length <= 1) { toast('分割後只有一個檔案，請調整設定', true); return; }
  showOverlay(`分割中（${segs.length} 個檔案）…`);
  try {
    const files = [];
    const pad = String(segs.length).length;
    for (let i = 0; i < segs.length; i++) {
      const bytes = await buildPdf(segs[i]);
      const idx = String(i + 1).padStart(pad, '0');
      files.push({ name: `${baseName()}_part${idx}.pdf`, data: new Uint8Array(bytes) });
    }
    const zip = buildZip(files);
    downloadBlob(zip, `${baseName()}_split.zip`);
    toast(`已分割成 ${files.length} 個檔案並打包下載`);
  } catch (err) {
    console.error(err);
    toast('分割失敗：' + err.message, true);
  } finally {
    hideOverlay();
  }
}

function baseName() {
  const n = state.sources[0]?.name || 'document.pdf';
  return n.replace(/\.pdf$/i, '');
}

async function exportPages(pages, suffix) {
  if (pages.length === 0) { toast('沒有可匯出的頁面', true); return; }
  showOverlay('產生 PDF 中…');
  try {
    const bytes = await buildPdf(pages);
    download(bytes, `${baseName()}_${suffix}.pdf`);
    toast(`已匯出 ${pages.length} 頁`);
  } catch (err) {
    console.error(err);
    toast('匯出失敗：' + err.message, true);
  } finally {
    hideOverlay();
  }
}

// ---------- 事件綁定 ----------
el('pickBtn').addEventListener('click', () => fileInput.click());
el('addBtn').addEventListener('click', () => fileInput.click());
fileInput.addEventListener('change', () => {
  if (fileInput.files.length) loadFiles(fileInput.files);
  fileInput.value = '';
});

el('selectAllBtn').addEventListener('click', () => {
  state.pages.forEach(p => p.selected = true);
  pageGrid.querySelectorAll('.page-card').forEach(c => c.classList.add('selected'));
  updateSelCount();
});
el('clearSelBtn').addEventListener('click', () => {
  state.pages.forEach(p => p.selected = false);
  pageGrid.querySelectorAll('.page-card').forEach(c => c.classList.remove('selected'));
  updateSelCount();
});
el('rotateLeftBtn').addEventListener('click', () => rotateSelected(-90));
el('rotateRightBtn').addEventListener('click', () => rotateSelected(90));
el('deleteBtn').addEventListener('click', deleteSelected);
el('extractBtn').addEventListener('click', () => exportPages(selectedPages(), '擷取'));
el('exportBtn').addEventListener('click', () => exportPages(state.pages, '編輯'));

// 頁碼範圍
el('rangeBtn').addEventListener('click', selectByRange);
el('rangeInput').addEventListener('keydown', (e) => { if (e.key === 'Enter') selectByRange(); });

// 通用 Modal 開關
function openModal(id) { el(id).hidden = false; }
function closeModal(id) { el(id).hidden = true; }
document.querySelectorAll('[data-close]').forEach(btn =>
  btn.addEventListener('click', () => closeModal(btn.dataset.close)));
document.querySelectorAll('.modal').forEach(m =>
  m.addEventListener('click', (e) => { if (e.target === m) m.hidden = true; }));

// 浮水印
el('watermarkBtn').addEventListener('click', () => openModal('wmModal'));
el('wmOpacity').addEventListener('input', () => {
  el('wmOpacityVal').textContent = Number(el('wmOpacity').value).toFixed(2);
});
el('wmApply').addEventListener('click', () => {
  const text = el('wmText').value.trim();
  const target = document.querySelector('input[name="wmTarget"]:checked').value;
  const targets = target === 'selected' ? selectedPages() : state.pages;
  if (target === 'selected' && targets.length === 0) { toast('尚未選取頁面', true); return; }
  const wm = text ? {
    text,
    size: Math.max(8, Number(el('wmSize').value) || 60),
    angle: Number(el('wmAngle').value) || 0,
    opacity: Number(el('wmOpacity').value),
    color: hexToRgb01(el('wmColor').value),
  } : null;
  targets.forEach(p => {
    p.watermark = wm ? { ...wm } : null;
    const card = pageGrid.querySelector(`.page-card[data-id="${p.id}"]`);
    if (card) applyWatermarkOverlay(card.querySelector('.thumb-wrap'), p);
  });
  closeModal('wmModal');
  toast(wm ? `已套用浮水印至 ${targets.length} 頁` : `已移除 ${targets.length} 頁的浮水印`);
});

// 分割
el('splitBtn').addEventListener('click', () => openModal('splitModal'));
el('splitGo').addEventListener('click', () => {
  const mode = document.querySelector('input[name="splitMode"]:checked').value;
  const n = Number(el('splitN').value) || 1;
  closeModal('splitModal');
  doSplit(mode, n);
});

// 拖放載入
['dragover', 'dragenter'].forEach(ev =>
  dropZone.addEventListener(ev, (e) => { e.preventDefault(); dropZone.classList.add('dragover'); }));
['dragleave', 'drop'].forEach(ev =>
  dropZone.addEventListener(ev, (e) => { e.preventDefault(); dropZone.classList.remove('dragover'); }));
dropZone.addEventListener('drop', (e) => {
  if (e.dataTransfer.files.length) loadFiles(e.dataTransfer.files);
});
// 編輯中時整頁拖放也可再合併
window.addEventListener('dragover', (e) => { if (!editor.hidden) e.preventDefault(); });
window.addEventListener('drop', (e) => {
  if (!editor.hidden && e.dataTransfer.files.length) {
    e.preventDefault();
    loadFiles(e.dataTransfer.files);
  }
});

// ---------- PWA：安裝 & Service Worker ----------
let deferredPrompt;
window.addEventListener('beforeinstallprompt', (e) => {
  e.preventDefault();
  deferredPrompt = e;
  el('installBtn').hidden = false;
  el('installHint').hidden = false;
});
el('installBtn').addEventListener('click', async () => {
  if (!deferredPrompt) return;
  deferredPrompt.prompt();
  await deferredPrompt.userChoice;
  deferredPrompt = null;
  el('installBtn').hidden = true;
  el('installHint').hidden = true;
});

if ('serviceWorker' in navigator) {
  window.addEventListener('load', () => {
    navigator.serviceWorker.register('sw.js').catch(e => console.warn('SW 註冊失敗', e));
  });
}
