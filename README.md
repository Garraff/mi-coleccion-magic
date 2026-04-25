<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Inventario MTG - Versión Estable Español</title>
    <link href="https://cdn.jsdelivr.net/npm/keyrune@latest/css/keyrune.css" rel="stylesheet">
    <link href="https://cdn.jsdelivr.net/npm/mana-font@latest/css/mana.css" rel="stylesheet">
    <style>
        :root{
            --bg:#1a1a1a; --sidebar-bg:#121212; --card-bg:#2d2d2d;
            --accent:#6c5ce7; --text:#fff; --muted:#b0b0b0;
            --gold:#f1c40f; --success:#00b894; --danger:#ff7675;
        }
        *{box-sizing:border-box}
        body{font-family:'Segoe UI',Tahoma,sans-serif;background:var(--bg);color:var(--text);margin:0;display:flex;height:100vh;overflow:hidden}

        /* LOGIN */
        #login-overlay{position:fixed;inset:0;background:radial-gradient(circle,#2d2d2d 0%,#000 100%);z-index:9999;display:flex;align-items:center;justify-content:center}
        .login-box{background:var(--card-bg);padding:40px;border-radius:15px;border:2px solid var(--accent);text-align:center;box-shadow:0 0 50px rgba(108,92,231,.2)}
        .login-box input{padding:12px;width:220px;border-radius:6px;border:1px solid #444;margin-top:15px;display:block;background:#111;color:#fff}
        .login-box button{margin-top:15px;padding:10px 25px;background:var(--accent);color:#fff;border:none;border-radius:6px;cursor:pointer;font-weight:bold;width:100%}

        #app-container{display:none;height:100vh;width:100vw}

        /* SIDEBAR IZQ */
        .sidebar-left{width:260px;background:var(--sidebar-bg);border-right:2px solid var(--accent);padding:18px;display:flex;flex-direction:column;gap:8px;flex-shrink:0;overflow-y:auto}
        .sidebar-left h3{color:var(--gold);font-size:.7rem;text-align:center;letter-spacing:2px;margin:0 0 10px}

        .search-side{background:#111;border:1px solid #444;color:#fff;padding:10px 14px;border-radius:20px;width:100%;font-family:inherit;margin-bottom:8px}
        .search-side:focus{outline:none;border-color:var(--gold)}

        .set-option{display:flex;align-items:center;gap:10px;background:#252525;color:#fff;border:1px solid #444;padding:10px 12px;border-radius:8px;cursor:pointer;transition:.2s;font-size:.88rem;text-align:left;width:100%;font-family:inherit;position:relative}
        .set-option:hover{border-color:var(--gold);background:#333}
        .set-option.active{color:var(--gold);border-color:var(--accent);background:#2a234a}
        .set-option .set-name{flex:1}
        .set-option .set-pct{font-size:.7rem;color:var(--muted);font-weight:bold}
        .set-option.active .set-pct{color:var(--gold)}
        .progress-bar{position:absolute;left:0;bottom:0;height:3px;background:var(--success);border-radius:0 0 8px 8px;transition:width .3s}

        .filter-btn{display:flex;align-items:center;gap:10px;background:#252525;color:#fff;border:1px solid #444;padding:10px 12px;border-radius:8px;cursor:pointer;transition:.2s;font-size:.85rem;width:100%;font-family:inherit;justify-content:center}
        .filter-btn:hover{border-color:var(--gold);background:#333}
        .filter-btn.active{color:var(--gold);border-color:var(--accent);background:#2a234a}

        /* MAIN */
        .main-content{flex-grow:1;overflow-y:auto;padding:20px;position:relative}
        .header-app{background:var(--card-bg);padding:15px 25px;border-radius:12px;display:flex;justify-content:space-between;align-items:center;border-bottom:4px solid var(--accent);margin-bottom:20px;position:sticky;top:0;z-index:100;flex-wrap:wrap;gap:12px}
        .stats{display:flex;gap:20px;font-size:.85rem;color:var(--muted)}
        .stats b{color:var(--gold)}

        /* GALLERY */
        #gallery-view{display:none;grid-template-columns:repeat(auto-fill,minmax(180px,1fr));gap:25px;padding-bottom:50px}
        #gallery-view.show{display:grid}
        .gallery-item{background:#222;border-radius:12px;overflow:hidden;border:2px solid #444;transition:transform .25s,border-color .25s;aspect-ratio:2.5/3.5;position:relative;cursor:pointer}
        .gallery-item.owned{border-color:var(--success);box-shadow:0 0 12px rgba(0,184,148,.4)}
        .gallery-item:hover{transform:translateY(-6px);border-color:var(--gold)}
        .gallery-item img{width:100%;height:100%;display:block;object-fit:cover}
        .card-info-overlay{position:absolute;bottom:0;width:100%;background:linear-gradient(transparent,rgba(0,0,0,.95));padding:10px 8px 8px;font-size:.75rem;text-align:center;pointer-events:none}

        /* LIST */
        #list-view{display:none}
        #list-view.show{display:block}
        .table-container{background:var(--card-bg);border-radius:10px;overflow:hidden;border:1px solid #444}
        table{width:100%;border-collapse:collapse;font-size:.85rem;table-layout:auto}
        thead th{background:#1d1d1d;color:var(--gold);padding:10px 6px;text-align:left;border-bottom:2px solid var(--accent);font-weight:600;text-transform:uppercase;font-size:.7rem;letter-spacing:1px;position:sticky;top:0;white-space:nowrap}
        thead th.sortable{cursor:pointer;user-select:none}
        thead th.sortable:hover{background:#2a234a;color:#fff}
        thead th .sort-arrow{opacity:.4;margin-left:4px;font-size:.75rem}
        thead th.sort-asc .sort-arrow,thead th.sort-desc .sort-arrow{opacity:1;color:#fff}
        tbody td{padding:5px 6px;border-bottom:1px solid #333}
        tbody tr:hover{background:#252525}
        tbody tr.owned{background:rgba(0,184,148,.08)}
        .row-check{width:16px;height:16px;cursor:pointer;accent-color:var(--success)}
        .qty-input{width:48px;padding:4px;background:#111;border:1px solid #444;color:#fff;border-radius:4px;text-align:center;font-family:inherit;font-size:.85rem}
        .foil-toggle{cursor:pointer;font-size:1.05rem;user-select:none;opacity:.3;transition:.2s}
        .foil-toggle.active{opacity:1;text-shadow:0 0 8px var(--gold)}
        .name-cell{cursor:pointer;font-weight:500}
        .name-cell:hover{color:var(--gold);text-shadow:0 0 6px rgba(241,196,15,.4)}
        .row-num{color:var(--muted);font-size:.75rem;text-align:center}
        .type-cell{color:var(--muted);font-size:.78rem;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;max-width:160px}
        .price-cell{color:var(--gold);font-weight:bold;font-size:.82rem;white-space:nowrap;text-align:right}
        .price-cell.dim{color:var(--muted);font-weight:normal}
        .price-cell a{color:inherit;text-decoration:none}
        .price-cell a:hover{text-decoration:underline}
        .cost-cell .ms{font-size:.9rem;margin-right:0}
        .cost-cell{white-space:nowrap;text-align:center}

        /* LOADER */
        #loader{position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);background:rgba(0,0,0,.85);padding:30px 40px;border-radius:15px;color:var(--gold);border:2px solid var(--gold);display:none;z-index:2000}

        /* PANEL DERECHO */
        .sidebar-right{
            width:280px; background:var(--sidebar-bg); border-left:2px solid var(--accent);
            padding:20px; flex-shrink:0; overflow-y:auto;
            display:flex; flex-direction:column; gap:16px;
        }
        .panel{background:var(--card-bg);border-radius:10px;padding:16px;border:1px solid #444}
        .panel h4{margin:0 0 12px;color:var(--gold);font-size:.75rem;letter-spacing:2px;text-transform:uppercase}

        .progress-ring{display:flex;align-items:center;justify-content:center;margin-bottom:10px;position:relative}
        .progress-ring svg{transform:rotate(-90deg)}
        .progress-ring .pct-text{position:absolute;font-size:1.6rem;font-weight:bold;color:var(--gold)}

        .big-bar{width:100%;height:18px;background:#111;border-radius:10px;overflow:hidden;border:1px solid #333;position:relative;margin-bottom:6px}
        .big-bar-fill{height:100%;background:linear-gradient(90deg,var(--success),var(--gold));transition:width .4s;border-radius:10px}
        .big-bar-text{position:absolute;inset:0;display:flex;align-items:center;justify-content:center;font-size:.75rem;font-weight:bold;text-shadow:0 0 4px #000}

        .breakdown{display:flex;flex-direction:column;gap:6px;font-size:.82rem}
        .breakdown-row{display:flex;justify-content:space-between;align-items:center;padding:4px 0;border-bottom:1px solid #333}
        .breakdown-row:last-child{border:none}
        .breakdown-row .lbl{display:flex;align-items:center;gap:8px;color:var(--muted)}
        .breakdown-row .val{font-weight:bold;color:var(--text)}
        .color-dot{width:14px;height:14px;border-radius:50%;display:inline-block;border:1px solid #555}

        .total-value{font-size:1.4rem;color:var(--gold);font-weight:bold;text-align:center;padding:8px 0}
        #hover-preview{
            position:fixed; pointer-events:none; z-index:9000;
            width:340px; aspect-ratio:2.5/3.5; border-radius:14px;
            box-shadow:0 12px 30px rgba(0,0,0,.8);
            border:2px solid var(--gold); background:#111;
            display:none; transition:opacity .15s;
        }
        #hover-preview img{width:100%;height:100%;display:block;border-radius:12px}

        .btn-save{background:var(--success);color:#fff;border:none;padding:12px 25px;border-radius:8px;cursor:pointer;font-weight:bold}

        /* MODAL */
        .modal-bg{position:fixed;inset:0;background:rgba(0,0,0,.85);display:none;align-items:center;justify-content:center;z-index:5000}
        .modal-bg.show{display:flex}
        .modal-box{background:var(--card-bg);padding:25px;border-radius:12px;max-width:720px;width:90%;max-height:90vh;overflow-y:auto;border:2px solid var(--accent);display:flex;gap:20px;flex-wrap:wrap}
        .modal-box img{width:280px;max-width:100%;border-radius:10px}
        .modal-info{flex:1;min-width:240px}
        .modal-info h2{margin-top:0;color:var(--gold)}
        .close-btn{background:var(--danger);color:#fff;border:none;padding:6px 14px;border-radius:6px;cursor:pointer;float:right}

        @media(max-width:1100px){.sidebar-right{display:none}}
        @media(max-width:768px){body{flex-direction:column}.sidebar-left{width:100%;max-height:200px}#hover-preview{display:none!important}}
    </style>
</head>
<body>

<div id="login-overlay">
    <div class="login-box">
        <i class="ss ss-prm ss-grad ss-3x" style="color:var(--gold)"></i>
        <h2 style="margin-top:15px">Vault of Whispers</h2>
        <input type="password" id="pass-input" placeholder="Contraseña" autocomplete="off">
        <button id="login-btn">DESBLOQUEAR</button>
        <p id="error-msg" style="color:var(--danger);display:none;margin-top:10px">Acceso denegado.</p>
    </div>
</div>

<div id="app-container">
    <aside class="sidebar-left">
        <h3>COLECCIONES</h3>
        <input type="text" class="search-side" id="search-input" placeholder="🔎 Buscar carta...">
        <div id="set-list"></div>
        <hr style="border:0;border-top:1px solid #333;margin:15px 0;width:100%">
        <button class="filter-btn active" id="btn-list">☰ Ver Lista</button>
        <button class="filter-btn" id="btn-gallery">🖼 Ver Galería</button>
        <div style="margin-top:auto;padding-top:15px">
            <button class="filter-btn" id="logout-btn" style="opacity:.6">Cerrar sesión</button>
        </div>
    </aside>

    <main class="main-content">
        <div id="loader">🔮 Invocando cartas en español...</div>

        <div class="header-app">
            <div style="display:flex;align-items:center;gap:15px">
                <i id="header-icon" class="ss ss-lrw" style="font-size:2.5rem"></i>
                <h2 id="current-set-title" style="margin:0;letter-spacing:1px;text-transform:uppercase">Lorwyn</h2>
            </div>
            <div class="stats">
                <span>Total: <b id="stat-total">0</b></span>
                <span>Poseídas: <b id="stat-owned">0</b></span>
                <span>Progreso: <b id="stat-pct">0%</b></span>
                <span>Foil: <b id="stat-foil">0</b></span>
            </div>
            <button class="btn-save" id="save-btn">💾 GUARDAR PROGRESO</button>
        </div>

        <div id="list-view" class="show">
            <div class="table-container">
                <table>
                    <thead>
                        <tr>
                            <th style="width:30px">V</th>
                            <th class="sortable" data-sort="num" style="width:40px">#<span class="sort-arrow">▲▼</span></th>
                            <th class="sortable" data-sort="name">Nombre de la Carta<span class="sort-arrow">▲▼</span></th>
                            <th class="sortable" data-sort="cmc" style="width:110px">Coste<span class="sort-arrow">▲▼</span></th>
                            <th class="sortable" data-sort="type" style="width:200px">Tipo<span class="sort-arrow">▲▼</span></th>
                            <th class="sortable" data-sort="price" style="width:80px">Precio<span class="sort-arrow">▲▼</span></th>
                            <th class="sortable" data-sort="owned" style="width:75px">Poseo<span class="sort-arrow">▲▼</span></th>
                            <th style="width:75px">Extra</th>
                            <th style="width:50px">Foil</th>
                        </tr>
                    </thead>
                    <tbody id="card-list-body"></tbody>
                </table>
            </div>
        </div>

        <div id="gallery-view"></div>
    </main>

    <aside class="sidebar-right">
        <div class="panel">
            <h4>📊 Progreso del set</h4>
            <div class="big-bar">
                <div class="big-bar-fill" id="big-bar-fill" style="width:0%"></div>
                <div class="big-bar-text" id="big-bar-text">0 / 0</div>
            </div>
            <div class="breakdown">
                <div class="breakdown-row"><span class="lbl">Cartas únicas</span><span class="val" id="rp-unique">0</span></div>
                <div class="breakdown-row"><span class="lbl">Total con extras</span><span class="val" id="rp-total">0</span></div>
                <div class="breakdown-row"><span class="lbl">✨ Foil</span><span class="val" id="rp-foil">0</span></div>
            </div>
        </div>

        <div class="panel">
            <h4>💰 Valor estimado</h4>
            <div class="total-value" id="rp-value">0,00 €</div>
            <p style="font-size:.7rem;color:var(--muted);margin:0;text-align:center">Precios Cardmarket (MKM)</p>
        </div>

        <div class="panel">
            <h4>🎨 Por color</h4>
            <div class="breakdown" id="rp-colors"></div>
        </div>

        <div class="panel">
            <h4>⭐ Por rareza</h4>
            <div class="breakdown" id="rp-rarity"></div>
        </div>
    </aside>
</div>

<!-- Preview flotante (sigue al cursor) -->
<div id="hover-preview"><img id="hover-img" alt=""></div>

<div class="modal-bg" id="modal"><div class="modal-box" id="modal-content"></div></div>

<script>
(() => {
    'use strict';
    const ACCESS_KEY = "planeswalker";
    const STORAGE_KEY = "mtg_inventory_v2";
    const CACHE_PREFIX = "mtg_set_cache_v4_";
    const CACHE_TTL = 1000*60*60*24;

    const SETS = [
        { code:'lrw', name:'Lorwyn' },
        { code:'som', name:'Mirrodin' },
        { code:'mbs', name:'Sitiado' },
        { code:'nph', name:'Phyrexia' },
        { code:'spm', name:'Spider-Man' },
    ];

    let currentCards = [];
    let currentSet = SETS[0];
    let inventory = load();
    let viewMode = 'list';
    let sortKey = null, sortDir = 1; // 1 asc, -1 desc
    // Cache de IDs por set para calcular progreso sin volver a llamar Scryfall
    let setCardIds = JSON.parse(localStorage.getItem('mtg_set_ids') || '{}');

    const $ = id => document.getElementById(id);
    const esc = s => String(s ?? '').replace(/[&<>"']/g, c => ({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));

    function load(){ try{return JSON.parse(localStorage.getItem(STORAGE_KEY))||{}}catch{return{}} }
    function save(){ localStorage.setItem(STORAGE_KEY, JSON.stringify(inventory)); }
    function getInv(id){ return inventory[id] || { owned:0, extra:0, foil:false }; }
    function setInv(id, data){
        const d = { ...getInv(id), ...data };
        if (!d.owned && !d.extra && !d.foil) delete inventory[id];
        else inventory[id] = d;
        save();
        updateStats();
        renderSetList(); // refrescar % en sidebar
    }

    // LOGIN
    $('login-btn').addEventListener('click', checkAccess);
    $('pass-input').addEventListener('keydown', e => { if(e.key==='Enter') checkAccess(); });
    function checkAccess(){
        if ($('pass-input').value === ACCESS_KEY){
            $('login-overlay').style.display='none';
            $('app-container').style.display='flex';
            renderSetList();
            loadSet(SETS[0]);
        } else $('error-msg').style.display='block';
    }
    $('logout-btn').addEventListener('click', ()=>location.reload());

    // PROGRESO POR SET
    function setProgress(code){
        const ids = setCardIds[code] || [];
        if (!ids.length) return { pct:0, owned:0, total:0 };
        let owned = 0;
        ids.forEach(id => { if ((inventory[id]?.owned||0) > 0) owned++; });
        return { pct: Math.round(owned/ids.length*100), owned, total: ids.length };
    }

    // SIDEBAR
    function renderSetList(){
        const list = $('set-list');
        list.innerHTML = '';
        SETS.forEach(s => {
            const p = setProgress(s.code);
            const b = document.createElement('button');
            b.className = 'set-option' + (s.code===currentSet.code?' active':'');
            b.dataset.code = s.code;
            b.innerHTML = `
                <i class="ss ss-${s.code}"></i>
                <span class="set-name">${esc(s.name)}</span>
                <span class="set-pct">${p.total?p.pct+'%':'—'}</span>
                <span class="progress-bar" style="width:${p.pct}%"></span>`;
            b.title = p.total ? `${p.owned} / ${p.total} cartas` : 'Cargar para ver progreso';
            b.addEventListener('click', ()=>loadSet(s));
            list.appendChild(b);
        });
    }
    function setActive(code){
        document.querySelectorAll('.set-option[data-code]').forEach(b =>
            b.classList.toggle('active', b.dataset.code===code));
    }

    // VIEW TOGGLE
    $('btn-list').addEventListener('click', ()=>setView('list'));
    $('btn-gallery').addEventListener('click', ()=>setView('gallery'));
    function setView(mode){
        viewMode = mode;
        $('btn-list').classList.toggle('active', mode==='list');
        $('btn-gallery').classList.toggle('active', mode==='gallery');
        $('list-view').classList.toggle('show', mode==='list');
        $('gallery-view').classList.toggle('show', mode==='gallery');
        render();
    }

    // CARGA SCRYFALL
    async function loadSet(set){
        currentSet = set;
        setActive(set.code);
        $('current-set-title').innerText = set.name;
        $('header-icon').className = `ss ss-${set.code}`;
        $('header-icon').style.fontSize = '2.5rem';
        $('loader').style.display = 'block';
        $('card-list-body').innerHTML = '';
        $('gallery-view').innerHTML = '';
        try{
            currentCards = await fetchSet(set.code);
            // Guardar IDs para progreso
            setCardIds[set.code] = currentCards.map(c => c.id);
            try{ localStorage.setItem('mtg_set_ids', JSON.stringify(setCardIds)); }catch{}
            renderSetList();
            render();
        } catch(e){
            console.error(e);
            $('card-list-body').innerHTML = `<tr><td colspan="9" style="color:var(--danger);text-align:center;padding:20px">Error: ${esc(e.message)}</td></tr>`;
        } finally {
            $('loader').style.display = 'none';
        }
    }

    async function fetchSet(code){
        const key = CACHE_PREFIX + code;
        try{
            const raw = localStorage.getItem(key);
            if (raw){
                const {ts, data} = JSON.parse(raw);
                if (Date.now()-ts < CACHE_TTL) return data;
            }
        }catch{}

        // Fetch ES y EN en paralelo: ES da nombres en español, EN da precios MKM fiables
        const [esCards, enCards] = await Promise.all([
            fetchScryfall(`set:${code} lang:es`, true).catch(()=>[]),
            fetchScryfall(`set:${code}`, false).catch(()=>[]),
        ]);

        // Mezclar: usamos las cartas EN como base (siempre tienen precios) y enriquecemos con printed_name/text de ES
        const esByNum = {}, esByOracle = {};
        esCards.forEach(c => {
            if (c.collector_number) esByNum[c.collector_number] = c;
            if (c.oracle_id) esByOracle[c.oracle_id] = c;
        });

        const merged = (enCards.length ? enCards : esCards).map(en => {
            // 1º intento: match por collector_number; 2º: oracle_id
            const es = esByNum[en.collector_number] || esByOracle[en.oracle_id];
            if (es){
                return {
                    ...en,
                    printed_name: es.printed_name || en.printed_name,
                    printed_type_line: es.printed_type_line || en.printed_type_line,
                    printed_text: es.printed_text || en.printed_text,
                };
            }
            return en;
        });

        try{ localStorage.setItem(key, JSON.stringify({ts:Date.now(), data:merged})); }catch{}
        return merged;
    }

    async function fetchScryfall(query, multilingual){
        let url = `https://api.scryfall.com/cards/search?q=${encodeURIComponent(query)}&order=set&unique=prints${multilingual?'&include_multilingual=true':''}`;
        const all = [];
        while (url){
            const r = await fetch(url);
            if (!r.ok){
                if (r.status===404) return [];
                throw new Error('HTTP '+r.status);
            }
            const d = await r.json();
            all.push(...(d.data||[]));
            url = d.has_more ? d.next_page : null;
            if (url) await new Promise(res=>setTimeout(res,100));
        }
        return all;
    }

    function getImg(c){
        return c.image_uris?.normal
            || c.card_faces?.[0]?.image_uris?.normal
            || 'https://errors.scryfall.com/missing.jpg';
    }
    function nameOf(c){ return c.printed_name || c.name; }
    function manaCostOf(c){
        return c.mana_cost || c.card_faces?.[0]?.mana_cost || '';
    }
    function manaSymbols(cost){
        if (!cost) return '<span style="color:var(--muted);font-size:.75rem">—</span>';
        return cost.replace(/\{([^}]+)\}/g, (_, s) => {
            const cls = s.toLowerCase().replace(/\//g,'').replace(/^t$/,'tap');
            return `<i class="ms ms-${cls} ms-cost ms-shadow"></i>`;
        });
    }
    function typeOf(c){
        const t = c.printed_type_line || c.type_line || '';
        // Acortar "Criatura legendaria — Arquero kithkin" → solo lo principal
        return t.split('—')[0].trim();
    }
    function priceOf(c){
        const eur = c.prices?.eur;
        const usd = c.prices?.usd;
        const mkmLink = c.purchase_uris?.cardmarket;
        if (eur){
            const txt = parseFloat(eur).toFixed(2)+' €';
            return mkmLink ? { html: `<a href="${esc(mkmLink)}" target="_blank" rel="noopener" title="Ver en Cardmarket">${esc(txt)}</a>`, dim:false }
                           : { html: esc(txt), dim:false };
        }
        if (usd) return { html: '$'+esc(parseFloat(usd).toFixed(2)), dim:false };
        return { html: '—', dim:true };
    }

    // PREVIEW FLOTANTE
    const preview = $('hover-preview');
    const previewImg = $('hover-img');
    function showPreview(card, e){
        previewImg.src = getImg(card);
        preview.style.display = 'block';
        movePreview(e);
    }
    function hidePreview(){ preview.style.display = 'none'; }
    function movePreview(e){
        const pad = 20;
        const w = preview.offsetWidth, h = preview.offsetHeight;
        let x = e.clientX + pad;
        let y = e.clientY + pad;
        if (x + w > window.innerWidth) x = e.clientX - w - pad;
        if (y + h > window.innerHeight) y = window.innerHeight - h - pad;
        if (y < pad) y = pad;
        preview.style.left = x + 'px';
        preview.style.top = y + 'px';
    }
    document.addEventListener('mousemove', e => {
        if (preview.style.display === 'block') movePreview(e);
    });

    // RENDER
    function sortCards(cards){
        if (!sortKey) return cards;
        const arr = [...cards];
        const get = c => {
            switch(sortKey){
                case 'num':   return parseInt(c.collector_number)||0;
                case 'name':  return (nameOf(c)||'').toLowerCase();
                case 'cmc':   return c.cmc ?? 0;
                case 'type':  return (typeOf(c)||'').toLowerCase();
                case 'price': return parseFloat(c.prices?.eur || c.prices?.usd || 0);
                case 'owned': return getInv(c.id).owned || 0;
                default: return 0;
            }
        };
        arr.sort((a,b) => {
            const va = get(a), vb = get(b);
            if (va < vb) return -1*sortDir;
            if (va > vb) return  1*sortDir;
            return 0;
        });
        return arr;
    }

    function render(){
        const q = $('search-input').value.trim().toLowerCase();
        let visible = currentCards.filter(c => !q || nameOf(c).toLowerCase().includes(q) || c.name.toLowerCase().includes(q));
        visible = sortCards(visible);
        if (viewMode==='list') renderList(visible);
        else renderGallery(visible);
        updateStats(visible);
        updateSortIndicators();
    }

    function updateSortIndicators(){
        document.querySelectorAll('thead th.sortable').forEach(th => {
            th.classList.remove('sort-asc','sort-desc');
            const arrow = th.querySelector('.sort-arrow');
            if (th.dataset.sort === sortKey){
                th.classList.add(sortDir===1 ? 'sort-asc' : 'sort-desc');
                if (arrow) arrow.textContent = sortDir===1 ? '▲' : '▼';
            } else if (arrow) {
                arrow.textContent = '▲▼';
            }
        });
    }

    // Click en cabeceras para ordenar (delegación, sólo se asigna una vez)
    document.addEventListener('click', e => {
        const th = e.target.closest('thead th.sortable');
        if (!th) return;
        const k = th.dataset.sort;
        if (sortKey === k) sortDir = -sortDir;
        else { sortKey = k; sortDir = 1; }
        render();
    });

    function renderList(cards){
        const tbody = $('card-list-body');
        if (!cards.length){
            tbody.innerHTML = `<tr><td colspan="9" style="text-align:center;color:var(--muted);padding:20px">Sin resultados</td></tr>`;
            return;
        }
        tbody.innerHTML = cards.map((c,i) => {
            const inv = getInv(c.id);
            const seen = inv.owned>0 || inv.extra>0;
            const price = priceOf(c);
            return `
              <tr data-id="${esc(c.id)}" class="${seen?'owned':''}">
                <td><input type="checkbox" class="row-check" data-act="seen" ${seen?'checked':''}></td>
                <td class="row-num">${esc(c.collector_number||i+1)}</td>
                <td class="name-cell" data-act="detail">${esc(nameOf(c))}</td>
                <td class="cost-cell">${manaSymbols(manaCostOf(c))}</td>
                <td class="type-cell">${esc(typeOf(c))}</td>
                <td class="price-cell ${price.dim?'dim':''}">${price.html}</td>
                <td><input type="number" min="0" class="qty-input" data-act="owned" value="${inv.owned||0}"></td>
                <td><input type="number" min="0" class="qty-input" data-act="extra" value="${inv.extra||0}"></td>
                <td><span class="foil-toggle ${inv.foil?'active':''}" data-act="foil" title="Foil">✨</span></td>
              </tr>`;
        }).join('');

        tbody.querySelectorAll('tr').forEach(tr => {
            const id = tr.dataset.id;
            const card = currentCards.find(c => c.id===id);
            const nameCell = tr.querySelector('.name-cell');

            // Preview flotante solo al pasar por el NOMBRE
            nameCell.addEventListener('mouseenter', e => showPreview(card, e));
            nameCell.addEventListener('mouseleave', hidePreview);
            nameCell.addEventListener('click', ()=>{ hidePreview(); openDetail(id); });

            tr.querySelector('[data-act="seen"]').addEventListener('change', e => {
                if (e.target.checked) setInv(id, { owned: Math.max(1, getInv(id).owned) });
                else setInv(id, { owned:0, extra:0 });
                render();
            });
            tr.querySelector('[data-act="owned"]').addEventListener('change', e => {
                setInv(id, { owned: Math.max(0, parseInt(e.target.value)||0) });
                tr.classList.toggle('owned', getInv(id).owned>0 || getInv(id).extra>0);
            });
            tr.querySelector('[data-act="extra"]').addEventListener('change', e => {
                setInv(id, { extra: Math.max(0, parseInt(e.target.value)||0) });
                tr.classList.toggle('owned', getInv(id).owned>0 || getInv(id).extra>0);
            });
            tr.querySelector('[data-act="foil"]').addEventListener('click', e => {
                const cur = !getInv(id).foil;
                setInv(id, { foil: cur });
                e.target.classList.toggle('active', cur);
            });
        });
    }

    function renderGallery(cards){
        const g = $('gallery-view');
        if (!cards.length){
            g.innerHTML = `<p style="color:var(--muted);grid-column:1/-1;text-align:center">Sin resultados</p>`;
            return;
        }
        g.innerHTML = cards.map(c => {
            const inv = getInv(c.id);
            const owned = inv.owned + inv.extra;
            return `
              <div class="gallery-item ${owned>0?'owned':''}" data-id="${esc(c.id)}">
                <img src="${esc(getImg(c))}" alt="${esc(nameOf(c))}" loading="lazy"
                     onerror="this.src='https://errors.scryfall.com/missing.jpg'">
                <div class="card-info-overlay">${esc(nameOf(c))} ${owned>0?`<b style="color:var(--success)">×${owned}</b>`:''}</div>
              </div>`;
        }).join('');
        g.querySelectorAll('.gallery-item').forEach(el => {
            el.addEventListener('click', ()=>openDetail(el.dataset.id));
        });
    }

    function updateStats(visible){
        const v = visible || currentCards;
        $('stat-total').textContent = v.length;
        let owned=0, foil=0, ownedUnique=0, value=0;
        const byColor = { W:0, U:0, B:0, R:0, G:0, C:0, M:0 }; // mono + colorless + multi
        const byColorTotal = { W:0, U:0, B:0, R:0, G:0, C:0, M:0 };
        const byRarity = { common:0, uncommon:0, rare:0, mythic:0 };
        const byRarityTotal = { common:0, uncommon:0, rare:0, mythic:0 };

        v.forEach(c => {
            const inv = getInv(c.id);
            const q = (inv.owned||0) + (inv.extra||0);
            owned += q;
            if (inv.foil) foil++;
            if (inv.owned>0) ownedUnique++;
            const pe = parseFloat(c.prices?.eur || c.prices?.usd || 0);
            if (inv.owned>0) value += pe * inv.owned;
            if (inv.extra>0) value += pe * inv.extra;

            const colors = c.colors || c.card_faces?.[0]?.colors || [];
            let key = 'C';
            if (colors.length === 1) key = colors[0];
            else if (colors.length > 1) key = 'M';
            byColorTotal[key] = (byColorTotal[key]||0)+1;
            if (inv.owned>0) byColor[key] = (byColor[key]||0)+1;

            if (c.rarity && byRarityTotal[c.rarity]!==undefined){
                byRarityTotal[c.rarity]++;
                if (inv.owned>0) byRarity[c.rarity]++;
            }
        });

        $('stat-owned').textContent = owned;
        $('stat-foil').textContent = foil;
        $('stat-pct').textContent = v.length ? Math.round(ownedUnique/v.length*100)+'%' : '0%';

        // Panel derecho
        const pct = v.length ? Math.round(ownedUnique/v.length*100) : 0;
        $('big-bar-fill').style.width = pct+'%';
        $('big-bar-text').textContent = `${ownedUnique} / ${v.length}  (${pct}%)`;
        $('rp-unique').textContent = ownedUnique;
        $('rp-total').textContent = owned;
        $('rp-foil').textContent = foil;
        $('rp-value').textContent = value.toFixed(2).replace('.',',') + ' €';

        const colorMeta = {
            W:{name:'Blanco', bg:'#f8f4d0'},
            U:{name:'Azul',   bg:'#3b9bd6'},
            B:{name:'Negro',  bg:'#2b2b2b'},
            R:{name:'Rojo',   bg:'#d63b3b'},
            G:{name:'Verde',  bg:'#3bb86a'},
            C:{name:'Incoloro', bg:'#888'},
            M:{name:'Multicolor', bg:'linear-gradient(45deg,#f8f4d0,#3b9bd6,#d63b3b,#3bb86a)'},
        };
        $('rp-colors').innerHTML = Object.keys(colorMeta).filter(k => byColorTotal[k]>0).map(k => `
            <div class="breakdown-row">
                <span class="lbl"><span class="color-dot" style="background:${colorMeta[k].bg}"></span>${colorMeta[k].name}</span>
                <span class="val">${byColor[k]||0} / ${byColorTotal[k]}</span>
            </div>`).join('') || '<div style="color:var(--muted);font-size:.75rem">—</div>';

        const rarityMeta = {
            common:{name:'Común', color:'#bbb'},
            uncommon:{name:'Infrecuente', color:'#9aa'},
            rare:{name:'Rara', color:'#d4af37'},
            mythic:{name:'Mítica', color:'#ff6b35'},
        };
        $('rp-rarity').innerHTML = Object.keys(rarityMeta).filter(k => byRarityTotal[k]>0).map(k => `
            <div class="breakdown-row">
                <span class="lbl" style="color:${rarityMeta[k].color}">${rarityMeta[k].name}</span>
                <span class="val">${byRarity[k]||0} / ${byRarityTotal[k]}</span>
            </div>`).join('') || '<div style="color:var(--muted);font-size:.75rem">—</div>';
    }

    // MODAL
    function openDetail(id){
        const c = currentCards.find(x => x.id===id);
        if (!c) return;
        const inv = getInv(c.id);
        $('modal-content').innerHTML = `
            <button class="close-btn" id="close-modal">Cerrar</button>
            <img src="${esc(getImg(c))}" alt="${esc(nameOf(c))}">
            <div class="modal-info">
                <h2>${esc(nameOf(c))}</h2>
                <p style="color:var(--muted);font-style:italic">${esc(c.name)}</p>
                <p><b>Tipo:</b> ${esc(c.printed_type_line || c.type_line || '—')}</p>
                <p><b>Coste:</b> ${esc(c.mana_cost || '—')}</p>
                <p><b>Rareza:</b> ${esc(c.rarity || '—')}</p>
                <p><b>Texto:</b><br>${esc(c.printed_text || c.oracle_text || c.card_faces?.[0]?.oracle_text || '—').replace(/\n/g,'<br>')}</p>
                <p><b>Precio:</b> ${c.prices?.usd?'$'+esc(c.prices.usd):'N/D'} ${c.prices?.usd_foil?' / Foil $'+esc(c.prices.usd_foil):''}</p>
                <p><b>Tu inventario:</b> ${inv.owned} poseídas, ${inv.extra} extras${inv.foil?', ✨ foil':''}</p>
                <p><a href="${esc(c.scryfall_uri)}" target="_blank" rel="noopener" style="color:var(--gold)">Ver en Scryfall ↗</a></p>
            </div>`;
        $('modal').classList.add('show');
        $('close-modal').addEventListener('click', ()=>$('modal').classList.remove('show'));
    }
    $('modal').addEventListener('click', e => { if(e.target.id==='modal') $('modal').classList.remove('show'); });

    // BUSCADOR + GUARDAR
    $('search-input').addEventListener('input', render);
    $('save-btn').addEventListener('click', () => {
        save();
        const btn = $('save-btn');
        const orig = btn.innerHTML;
        btn.innerHTML = '✅ GUARDADO';
        setTimeout(()=>btn.innerHTML=orig, 1500);
    });
})();
</script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9f1fa296ec806031',t:'MTc3NzE0NDA5Mw=='};var a=document.createElement('script');a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script><script defer src="https://static.cloudflareinsights.com/beacon.min.js/v8c78df7c7c0f484497ecbca7046644da1771523124516" integrity="sha512-8DS7rgIrAmghBFwoOTujcf6D9rXvH8xm8JQ1Ja01h9QX8EzXldiszufYa4IFfKdLUKTTrnSFXLDkUEOTrZQ8Qg==" data-cf-beacon='{"version":"2024.11.0","token":"7f7b0fd8732c4326aae4b9d58d5c514a","server_timing":{"name":{"cfCacheStatus":true,"cfEdge":true,"cfExtPri":true,"cfL4":true,"cfOrigin":true,"cfSpeedBrain":true},"location_startswith":null}}' crossorigin="anonymous"></script>
</body>
</html>
