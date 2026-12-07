# hutan-terkutuk-Indonesia-
Cari. Lima batu atau pakai kode cheat dan ada 4 ending 
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Hutan Terkutuk 3D - Wendigo Battle</title>
    <style>
        body { margin: 0; overflow: hidden; background: #000; font-family: sans-serif; user-select: none; -webkit-user-select: none; touch-action: none; }
        #ui { position: absolute; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; display: flex; flex-direction: column; justify-content: space-between; padding: 10px; box-sizing: border-box; }
        .hud-top { display: flex; justify-content: space-between; align-items: flex-start; pointer-events: auto; }
        .bar-container { background: rgba(0,0,0,0.65); padding: 6px 8px; border-radius: 5px; border: 1px solid #444; }
        .bar { width: 110px; height: 5px; background: #333; margin-top: 3px; border-radius: 2px; overflow: hidden; }
        .fill { height: 100%; width: 100%; transition: width 0.1s; }
        #hp-fill { background: #ff3333; }
        #st-fill { background: #33ccff; }
        #boss-hp-fill { background: #9900cc; }
        .hud-text { color: #fff; font-size: 9px; font-weight: bold; }
        .boss-hud { background: rgba(40,0,40,0.75); border: 1px solid #aa00ff; display: none; margin-top: 5px; }
        .btn-mini { background: rgba(25,25,25,0.75); color: #fff; border: 1px solid #666; border-radius: 4px; padding: 5px 8px; font-size: 9px; cursor: pointer; pointer-events: auto; margin-left: 3px; }
        #screen-start, #screen-end { position: absolute; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.9); display: flex; flex-direction: column; justify-content: center; align-items: center; color: #fff; z-index: 10; pointer-events: auto; text-align: center; padding: 20px; box-sizing: border-box; }
        h1 { font-size: 22px; color: #ff3333; margin-bottom: 10px; text-shadow: 0 0 12px #500; }
        p { font-size: 11px; color: #ccc; max-width: 380px; line-height: 1.4; margin-bottom: 15px; }
        .btn-main { background: #b30000; color: white; border: none; padding: 10px 20px; font-size: 13px; font-weight: bold; border-radius: 5px; cursor: pointer; box-shadow: 0 0 10px #f00; }
        .btn-main:hover { background: #ff1a1a; }
        #controls-hint { font-size: 10px; color: #aaa; margin-top: 10px; }
        #crosshair { position: absolute; top: 50%; left: 50%; width: 5px; height: 5px; background: white; border-radius: 50%; transform: translate(-50%, -50%); pointer-events: none; opacity: 0.6; }
        
        /* Kontrol Mobile / Layar Sentuh Mini */
        #mobile-controls { display: flex; justify-content: space-between; align-items: flex-end; width: 100%; pointer-events: none; padding-bottom: 5px; }
        .dpad { display: grid; grid-template-columns: repeat(3, 36px); grid-template-rows: repeat(2, 36px); gap: 4px; pointer-events: auto; opacity: 0.65; }
        .dpad-btn { background: rgba(40,40,40,0.8); color: #fff; border: 1px solid #666; border-radius: 6px; font-size: 14px; display: flex; justify-content: center; align-items: center; }
        .action-btns { display: flex; gap: 6px; pointer-events: auto; opacity: 0.75; }
        .act-btn { width: 44px; height: 44px; border-radius: 50%; background: rgba(120,0,0,0.75); border: 1px solid #ff4444; color: #fff; font-size: 10px; font-weight: bold; display: flex; justify-content: center; align-items: center; text-align: center; }
    </style>
</head>
<body>

    <div id="crosshair"></div>

    <div id="screen-start">
        <h1>HUTAN TERKUTUK 3D</h1>
        <p>Kumpulkan 5 Batu Bercahaya atau kalahkan Wendigo (200 HP). Kapak memberikan 10 damage! Saat darah Wendigo &le; 50, ia akan memanggil 3 minion (20 HP). Ketik <b>zzxvkio</b> atau masukkan di tas untuk instan Good Ending.</p>
        <button class="btn-main" onclick="startGame()">Mulai Bertahan Hidup</button>
        <div id="controls-hint">WASD / D-Pad: Gerak | Geser Layar / Mouse: Lihat | F: Senter | E / Tombol Kapak: Serang</div>
    </div>

    <div id="screen-end" style="display:none;">
        <h1 id="end-title">GAME OVER</h1>
        <p id="end-desc">Kamu gagal bertahan hidup di hutan.</p>
        <button class="btn-main" onclick="location.reload()">Main Lagi</button>
    </div>

    <div id="ui" style="display:none;">
        <div class="hud-top">
            <div class="bar-container">
                <div class="hud-text">HP: <span id="hp-val">100</span>/100</div>
                <div class="bar"><div id="hp-fill" class="fill"></div></div>
                <div class="hud-text" style="margin-top:4px;">Stamina: <span id="st-val">100</span>/100</div>
                <div class="bar"><div id="st-fill" class="fill"></div></div>
                
                <div id="boss-hud-box" class="boss-hud bar-container">
                    <div class="hud-text" style="color:#d9b3ff;">Wendigo HP: <span id="boss-hp-val">200</span>/200</div>
                    <div class="bar"><div id="boss-hp-fill" class="fill"></div></div>
                </div>
            </div>
            <div>
                <button class="btn-mini" onclick="toggleFlashlight()">🔦 Senter</button>
                <button class="btn-mini" onclick="openBag()">🎒 Batu (<span id="stone-count">0</span>/5)</button>
            </div>
        </div>

        <div id="mobile-controls">
            <div class="dpad">
                <div></div>
                <div class="dpad-btn" ontouchstart="keys['w']=true" ontouchend="keys['w']=false">▲</div>
                <div></div>
                <div class="dpad-btn" ontouchstart="keys['a']=true" ontouchend="keys['a']=false">◀</div>
                <div class="dpad-btn" ontouchstart="keys['s']=true" ontouchend="keys['s']=false">▼</div>
                <div class="dpad-btn" ontouchstart="keys['d']=true" ontouchend="keys['d']=false">▶</div>
            </div>
            <div class="action-btns">
                <div class="act-btn" style="background:rgba(0,80,150,0.75); border-color:#33ccff;" ontouchstart="keys['Shift']=true" ontouchend="keys['Shift']=false">LARI</div>
                <div class="act-btn" onclick="attackWithAxe()">🪓<br>SERANG</div>
            </div>
        </div>
    </div>

    <!-- Three.js Library -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <script>
        let scene, camera, renderer, flashlight;
        let hp = 100, stamina = 100, stonesCollected = 0;
        let gameActive = false, keys = {};
        let wendigo, wendigoHp = 200, minions = [];
        let minionSpawned = false;
        let stoneObjects = [];
        let cheatBuffer = "";
        let yaw = 0, pitch = 0,
