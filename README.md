<!doctype html>
<!--
  Draft2Solid
  Copyright (c) 2026 Joshua Adewole
  All Rights Reserved.
  License: Proprietary (see LICENSE.txt)
-->

<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>2D → 3D Extrusion Converter (OFFLINE)</title>

  <meta name="author" content="Joshua Adewole">
  <meta name="copyright" content="Copyright (c) 2026 Joshua Adewole. All Rights Reserved.">

  <style>
    body{margin:0;font-family:system-ui,Segoe UI,Roboto,Arial;background:#0b1020;color:#eaf0ff}
    .wrap{max-width:1200px;margin:0 auto;padding:18px}
    .grid{display:grid;grid-template-columns:420px 1fr;gap:14px}
    .card{background:#101a33;border:1px solid rgba(255,255,255,.08);border-radius:16px;overflow:hidden}
    .hd{padding:12px 14px;border-bottom:1px solid rgba(255,255,255,.06);display:flex;justify-content:space-between;align-items:center}
    .bd{padding:14px}
    .btn{border:0;border-radius:12px;padding:10px 12px;background:rgba(255,255,255,.08);color:#eaf0ff;cursor:pointer}
    .btn.primary{background:linear-gradient(135deg,#7c5cff,#23d5ab)}
    .row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
    label{display:block;font-size:12px;color:#8ea0c9;margin-bottom:6px}
    input,select{width:100%;padding:10px 11px;border-radius:12px;border:1px solid rgba(255,255,255,.10);background:rgba(0,0,0,.2);color:#eaf0ff}
    #canvas{width:100%;height:70vh;min-height:520px;display:block;background:#0a1024}
    .pill{font-size:12px;padding:6px 10px;border-radius:999px;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.08)}
    .toast{position:fixed;right:16px;bottom:16px;background:rgba(16,26,51,.9);border:1px solid rgba(255,255,255,.10);padding:10px 12px;border-radius:14px;opacity:0;transform:translateY(10px);transition:.15s}
    .toast.show{opacity:1;transform:translateY(0)}
    @media(max-width:1000px){.grid{grid-template-columns:1fr}}
  
    .cadbar{
      display:flex;gap:8px;flex-wrap:wrap;
      padding:10px 12px;
      border-top:1px solid rgba(255,255,255,.06);
      border-bottom:1px solid rgba(255,255,255,.06);
      background: rgba(0,0,0,.12);
    }
    .cadbar .b{
      appearance:none;border:0;cursor:pointer;
      padding:8px 10px;border-radius:12px;
      background:rgba(255,255,255,.06);
      color:var(--text);
      box-shadow: 0 0 0 1px rgba(255,255,255,.07) inset;
      font-weight:650;
      letter-spacing:.4px;
    }
    .cadbar .b:hover{background:rgba(255,255,255,.09)}
    .cadbar .sep{width:1px;background:rgba(255,255,255,.08);margin:0 2px}

  
    /* --- NASA CAD THEME (SolidWorks style) --- */
    :root{
      --cad-bg1:#0b1224;
      --cad-bg2:#0a1020;
      --cad-panel: rgba(255,255,255,.05);
      --cad-stroke: rgba(255,255,255,.10);
      --cad-btn: rgba(255,255,255,.07);
      --cad-btn2: rgba(255,255,255,.11);
    }
    .viewer{
      background:
        radial-gradient(1100px 700px at 20% 12%, rgba(124,92,255,.14), transparent 60%),
        radial-gradient(900px 600px at 85% 25%, rgba(35,213,171,.10), transparent 55%),
        linear-gradient(180deg, var(--cad-bg1), var(--cad-bg2));
    }
    #canvas{
      background:
        radial-gradient(1200px 800px at 30% 20%, rgba(255,255,255,.06), transparent 55%),
        radial-gradient(900px 600px at 70% 30%, rgba(255,255,255,.03), transparent 60%),
        linear-gradient(180deg, rgba(255,255,255,.02), rgba(0,0,0,.08));
    }
    .cadbar{
      position: sticky;
      top: 0;
      z-index: 5;
      backdrop-filter: blur(10px);
    }
    .cadbar .b{
      border-radius: 14px;
      padding: 9px 12px;
      background: var(--cad-btn);
      box-shadow: 0 0 0 1px rgba(255,255,255,.08) inset, 0 10px 25px rgba(0,0,0,.25);
      transition: transform .08s ease, background .18s ease, box-shadow .18s ease;
    }
    .cadbar .b:hover{
      background: var(--cad-btn2);
      box-shadow: 0 0 0 1px rgba(255,255,255,.10) inset, 0 14px 35px rgba(0,0,0,.28);
    }

  </style>
</head>
<body>

  <!-- Splash / Startup Screen -->
  <div id="splash" style="
    position:fixed; inset:0; z-index:9999;
    display:flex; align-items:center; justify-content:center;
    background: radial-gradient(1200px 700px at 20% 10%, rgba(124,92,255,.22), transparent 60%),
                radial-gradient(900px 600px at 85% 25%, rgba(35,213,171,.18), transparent 55%),
                linear-gradient(180deg, #070b16, #0b1020);
    transition: opacity .35s ease;
  ">
    <div style="
      display:flex; flex-direction:column; align-items:center; gap:14px;
      padding:22px 26px; border-radius:22px;
      background: rgba(0,0,0,.22);
      border: 1px solid rgba(255,255,255,.10);
      box-shadow: 0 12px 35px rgba(0,0,0,.35);
      backdrop-filter: blur(10px);
      text-align:center;
      max-width: 520px;
    ">
      <img src="./assets/logo.png" alt="Draft2Solid" style="width:110px;height:110px;object-fit:contain;border-radius:22px">
      <div style="font-weight:800; font-size:20px; letter-spacing:.2px">Draft2Solid</div>
      <div style="color:#8ea0c9; font-size:13px; line-height:1.35">
        Loading 3D engine… please wait
      </div>
      <div style="width:240px; height:8px; border-radius:999px; overflow:hidden; background: rgba(255,255,255,.08); border:1px solid rgba(255,255,255,.08)">
        <div id="splashBar" style="width:20%; height:100%; border-radius:999px; background: linear-gradient(135deg, rgba(124,92,255,.95), rgba(35,213,171,.75)); animation: splashMove 1.1s ease-in-out infinite"></div>
      </div>
      <div style="font-size:12px; color:#8ea0c9">Offline CAD Converter • DXF / SVG / PNG</div>
    </div>
  </div>

  <style>
    @keyframes splashMove{
      0%{transform: translateX(-40%)}
      50%{transform: translateX(140%)}
      100%{transform: translateX(-40%)}
    }
  
    .cadbar{
      display:flex;gap:8px;flex-wrap:wrap;
      padding:10px 12px;
      border-top:1px solid rgba(255,255,255,.06);
      border-bottom:1px solid rgba(255,255,255,.06);
      background: rgba(0,0,0,.12);
    }
    .cadbar .b{
      appearance:none;border:0;cursor:pointer;
      padding:8px 10px;border-radius:12px;
      background:rgba(255,255,255,.06);
      color:var(--text);
      box-shadow: 0 0 0 1px rgba(255,255,255,.07) inset;
      font-weight:650;
      letter-spacing:.4px;
    }
    .cadbar .b:hover{background:rgba(255,255,255,.09)}
    .cadbar .sep{width:1px;background:rgba(255,255,255,.08);margin:0 2px}

  
    /* --- NASA CAD THEME (SolidWorks style) --- */
    :root{
      --cad-bg1:#0b1224;
      --cad-bg2:#0a1020;
      --cad-panel: rgba(255,255,255,.05);
      --cad-stroke: rgba(255,255,255,.10);
      --cad-btn: rgba(255,255,255,.07);
      --cad-btn2: rgba(255,255,255,.11);
    }
    .viewer{
      background:
        radial-gradient(1100px 700px at 20% 12%, rgba(124,92,255,.14), transparent 60%),
        radial-gradient(900px 600px at 85% 25%, rgba(35,213,171,.10), transparent 55%),
        linear-gradient(180deg, var(--cad-bg1), var(--cad-bg2));
    }
    #canvas{
      background:
        radial-gradient(1200px 800px at 30% 20%, rgba(255,255,255,.06), transparent 55%),
        radial-gradient(900px 600px at 70% 30%, rgba(255,255,255,.03), transparent 60%),
        linear-gradient(180deg, rgba(255,255,255,.02), rgba(0,0,0,.08));
    }
    .cadbar{
      position: sticky;
      top: 0;
      z-index: 5;
      backdrop-filter: blur(10px);
    }
    .cadbar .b{
      border-radius: 14px;
      padding: 9px 12px;
      background: var(--cad-btn);
      box-shadow: 0 0 0 1px rgba(255,255,255,.08) inset, 0 10px 25px rgba(0,0,0,.25);
      transition: transform .08s ease, background .18s ease, box-shadow .18s ease;
    }
    .cadbar .b:hover{
      background: var(--cad-btn2);
      box-shadow: 0 0 0 1px rgba(255,255,255,.10) inset, 0 14px 35px rgba(0,0,0,.28);
    }

  </style>

  <div class="wrap">
    <h2 style="margin:0 0 12px">2D Drawing → 3D Extrusion Converter (OFFLINE)</h2>

    <div class="grid">
      <div class="card">
        <div class="hd">
          <div>Controls</div>
          <span class="pill" id="pillState">Ready</span>
        </div>
        <div class="bd">
          <input id="file" type="file" accept=".svg,.dxf,.png,.jpg,.jpeg,image/*" hidden>
          <button class="btn primary" id="btnPick" type="button">Import File</button>
          <button class="btn" id="btnDemo" type="button">Load Demo</button>
          <button class="btn" id="btnFit" type="button">Fit</button>
          <button class="btn" id="btnReset" type="button">Reset</button>

          <div style="height:12px"></div>

          <div class="row">
            <div>
              <label>Extrusion Depth (mm)</label>
              <input id="depth" type="number" value="25" step="0.1" min="0.1">
            </div>
            <div>
              <label>Units</label>
              <select id="units">
                <option value="mm" selected>mm</option>
                <option value="cm">cm</option>
                <option value="m">m</option>
                <option value="inch">inch</option>
              </select>
            </div>
          </div>

          <div style="height:12px"></div>

          <div class="row">
            <div>
              <label>Simplify</label>
              <input id="simplify" type="range" min="0" max="20" value="6">
            </div>
            <div>
              <label>DXF Curve Steps</label>
              <input id="curveSteps" type="range" min="8" max="96" value="32">
            </div>
          </div>

          <div style="height:12px"></div>

          <button class="btn primary" id="btnConvert" type="button">Convert to 3D</button>
          <div style="height:10px"></div>
          <button class="btn" id="btnBoolean" type="button">Boolean Merge (Union)</button>
          <div style="font-size:12px;color:#8ea0c9;margin-top:6px">
            Merges overlapping solids into one CAD body (CSG).
          </div>


          <div style="height:12px"></div>

          <div class="row">
            <button class="btn" id="btnSTL" type="button">Export STL</button>
            <button class="btn" id="btnOBJ" type="button">Export OBJ</button>
          </div>
          <div style="height:10px"></div>
          <button class="btn" id="btnGLB" type="button">Export GLB</button>

          <div style="height:12px"></div>
          <div class="pill" id="pillMesh">No mesh loaded</div>
        </div>
      </div>
          <div style="height:12px"></div>

          <div class="row">
            <div>
              <label for="projection">Projection</label>
              <select id="projection">
                <option value="persp" selected>Perspective</option>
                <option value="ortho">Orthographic</option>
                <option value="iso">Isometric (True)</option>
              </select>
            </div>
            <div>
              <label for="displayMode">Display</label>
              <select id="displayMode">
                <option value="solid" selected>Solid (Clean)</option>
                <option value="wire">Wireframe</option>
                <option value="tri">Triangles (Debug)</option>
              </select>
            </div>
          </div>


      <div class="card">
        <div class="hd"><div>3D View</div></div>

        <div class="cadbar" id="cadbar">
          <button class="b" id="vIso">ISO</button>
          <button class="b" id="vTop">TOP</button>
          <button class="b" id="vFront">FRONT</button>
          <button class="b" id="vLeft">LEFT</button>
          <span class="sep"></span>
          <button class="b" id="vOrtho">ORTHO</button>
          <button class="b" id="vPersp">PERSP</button>
          <span class="sep"></span>
          <button class="b" id="vFit">FIT</button>
        </div>

        <canvas id="canvas"></canvas>
      </div>
    </div>
  </div>

  <div class="toast" id="toast"></div>

  <!-- OFFLINE LIBS -->
  <script src="./libs/three.min.js"></script>
  <script src="./libs/OrbitControls.js"></script>
  <script src="./libs/STLExporter.js"></script>
  <script src="./libs/OBJExporter.js"></script>
  <script src="./libs/GLTFExporter.js"></script>
  <script src="./libs/dxf-parser.js"></script>
  <script src="./libs/imagetracer.js"></script>
  <script src="./libs/csg.js"></script>

  <script src="./app.js"></script>

  <script>
    // Hide splash when the app finishes booting
    window.addEventListener('load', ()=>{
      const s = document.getElementById('splash');
      if(!s) return;
      // small delay so user sees the logo even on fast PCs
      setTimeout(()=>{
        s.style.opacity = '0';
        setTimeout(()=>s.remove(), 420);
      }, 650);
    });
  </script>

</body>
</html>
