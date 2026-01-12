# racon-city-mobil
...
<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Racon City - Genişletilmiş Versiyon</title>
    <style>
        body { background: #0a0a0a; color: #eee; font-family: 'Segoe UI', sans-serif; margin: 0; padding-bottom: 50px; }
        .screen { display: none; padding: 20px; }
        .active { display: block; }
        
        /* Üst Bar */
        .stats-bar { background: #1a1a1a; padding: 10px; display: flex; justify-content: space-around; font-size: 11px; border-bottom: 2px solid #c0392b; position: sticky; top: 0; z-index: 100; }
        .stat { color: #f1c40f; font-weight: bold; }

        /* Menü Izgarası */
        .nav-menu { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 20px; }
        .btn { background: #222; border: 1px solid #444; color: white; padding: 12px 2px; cursor: pointer; text-align: center; border-radius: 5px; font-size: 12px; font-weight: bold; }
        .btn:active { background: #c0392b; }
        
        .action-btn { background: #c0392b; width: 100%; padding: 15px; margin-top: 10px; border: none; color: white; font-weight: bold; border-radius: 5px; cursor: pointer; }
        .panel { background: #1a1a1a; padding: 15px; border-radius: 10px; margin-top: 15px; border-left: 4px solid #c0392b; box-shadow: 0 4px 10px rgba(0,0,0,0.5); }
        
        .log { color: #ffeb3b; font-size: 13px; margin-top: 10px; background: rgba(0,0,0,0.3); padding: 8px; border-radius: 4px; min-height: 20px; }
        table { width: 100%; text-align: left; margin-top: 10px; border-collapse: collapse; }
        th, td { padding: 8px; border-bottom: 1px solid #333; }
        
        .cete-box { background: #252525; padding: 10px; margin-top: 10px; border-radius: 5px; border: 1px dashed #555; }
    </style>
</head>
<body>

    <div id="topBar" class="stats-bar" style="display:none">
        <div>💰 <span id="sPara" class="stat">0</span></div>
        <div>⚡ <span id="sEnerji" class="stat">100</span></div>
        <div>🔫 <span id="sMermi" class="stat">0</span></div>
        <div>⭐ <span id="sXp" class="stat">0</span></div>
    </div>

    <div id="loginScreen" class="screen active" style="text-align:center; margin-top:100px;">
        <h1 style="color:#c0392b; letter-spacing:5px;">RACON CITY</h1>
        <p>Yeraltı dünyasına hoş geldin.</p>
        <input type="text" id="usernameInput" placeholder="Karakter Adın..." style="padding:12px; width:70%; border-radius:5px; border:none; margin-bottom:10px;">
        <button class="action-btn" style="width:75%" onclick="login()">ŞEHRE GİR</button>
    </div>

    <div id="gameScreen" class="screen">
        <h3 id="welcomeMsg" style="margin-top:0; color:#c0392b">Reis</h3>

        <div class="nav-menu">
            <div class="btn" onclick="showPanel('suc')">SUÇ</div>
            <div class="btn" onclick="showPanel('siginak')">SIĞINAK</div>
            <div class="btn" onclick="showPanel('market')">MARKET</div>
            <div class="btn" onclick="showPanel('saldiri')">SALDIRI</div>
            <div class="btn" onclick="showPanel('cete')">ÇETE</div>
            <div class="btn" onclick="showPanel('kumar')">KUMAR</div>
            <div class="btn" onclick="showPanel('sirala')" style="grid-column: span 3; background:#333">SIRALAMA</div>
        </div>

        <div id="pSuc" class="panel">
            <h4>Sokak İşleri</h4>
            <button class="action-btn" onclick="doAction('soygun')">Market Soy (-10 Enerji)</button>
            <button class="action-btn" onclick="doAction('haraç')">Banka Nakil Aracı Soy (-40 Enerji)</button>
            <div id="sucLog" class="log">Görevin nedir?</div>
        </div>

        <div id="pCete" class="panel" style="display:none">
            <h4>Çete Merkezi</h4>
            <div id="ceteDurum" class="cete-box">Çeten yok.</div>
            <button id="ceteKurBtn" class="action-btn" style="background:#2ecc71" onclick="joinCete()">Çeteye Katıl (1000 TL)</button>
            <p style="font-size:11px; color:#888;">* Çeteye katılmak saldırı gücünü ve kazancını artırır.</p>
        </div>

        <div id="pKumar" class="panel" style="display:none">
            <h4>Yeraltı Kumarhanesi</h4>
            <p>Bahis: 200 TL</p>
            <button class="action-btn" style="background:#8e44ad" onclick="playDice()">Zar At (200 TL Yatır)</button>
            <div id="kumarLog" class="log">Zarlar dönsün...</div>
        </div>

        <div id="pSiginak" class="panel" style="display:none">
            <h4>Sığınak</h4>
            <button class="action-btn" style="background: #2980b9" onclick="rest()">Uyu / Dinlen (+40 Enerji)</button>
        </div>

        <div id="pMarket" class="panel" style="display:none">
            <h4>Kaçakçı</h4>
            <button class="action-btn" onclick="buyAmmo()">50 Mermi Al (300 TL)</button>
            <button class="action-btn" style="background:#d35400" onclick="buyEnergy()">Enerji İçeceği Al (150 TL)</button>
        </div>

        <div id="pSaldiri" class="panel" style="display:none">
            <h4>Baskın Yap</h4>
            <button class="action-btn" onclick="attackPlayer()">Rakip Çeteye Sık (-30 Mermi)</button>
            <div id="attackLog" class="log">Hazır ol!</div>
        </div>

        <div id="pSirala" class="panel" style="display:none">
            <h4>Şehrin Enleri</h4>
            <table id="rankTable"></table>
        </div>

        <button onclick="resetGame()" style="margin-top:30px; background:none; border:none; color:#444; width:100%; font-size:10px;">KARAKTERİ SİL</button>
    </div>

<script>
    let player = {
        name: "",
        para: 500,
        enerji: 100,
        mermi: 20,
        xp: 0,
        cete: false
    };

    function login() {
        let name = document.getElementById('usernameInput').value;
        if(name.length < 2) return alert("İsim gir!");
        player.name = name;
        document.getElementById('welcomeMsg').innerText = "Mekan Sahibi: " + name;
        document.getElementById('loginScreen').classList.remove('active');
        document.getElementById('gameScreen').classList.add('active');
        document.getElementById('topBar').style.display = "flex";
        loadGame();
        updateUI();
    }

    function showPanel(id) {
        const panels = ['pSuc', 'pSiginak', 'pMarket', 'pSaldiri', 'pSirala', 'pCete', 'pKumar'];
        panels.forEach(p => document.getElementById(p).style.display = "none");
        document.getElementById('p' + id.charAt(0).toUpperCase() + id.slice(1)).style.display = "block";
        if(id == 'sirala') updateLeaderboard();
        if(id == 'cete') checkCete();
    }

    // --- YENİ ÖZELLİKLER ---

    function playDice() {
        if(player.para >= 200) {
            player.para -= 200;
            let zar = Math.floor(Math.random() * 6) + 1;
            if(zar > 3) {
                let win = 500;
                player.para += win;
                document.getElementById('kumarLog').innerText = "Zar " + zar + " geldi! 500 TL KAZANDIN.";
            } else {
                document.getElementById('kumarLog').innerText = "Zar " + zar + " geldi. KAYBETTİN.";
            }
            updateUI(); saveGame();
        } else { alert("Kumara girecek paran yok!"); }
    }

    function checkCete() {
        const d = document.getElementById('ceteDurum');
        if(player.cete) {
            d.innerHTML = "🏁 <strong>KARA LİSTE</strong> Çetesindesin. <br> Bonus: İşlerden %20 daha fazla kazanırsın.";
            document.getElementById('ceteKurBtn').style.display = "none";
        }
    }

    function joinCete() {
        if(player.para >= 1000) {
            player.para -= 1000;
            player.cete = true;
            checkCete();
            updateUI(); saveGame();
            alert("Artık bir ailen var!");
        } else { alert("Çeteye giriş parası 1000 TL!"); }
    }

    // --- TEMEL MANTIK ---

    function doAction(type) {
        let cost = (type == 'soygun') ? 10 : 40;
        if(player.enerji >= cost) {
            player.enerji -= cost;
            let baseGain = (type == 'soygun') ? Math.floor(Math.random()*150)+50 : Math.floor(Math.random()*800)+400;
            if(player.cete) baseGain = Math.floor(baseGain * 1.2);
            player.para += baseGain;
            player.xp += (type == 'soygun') ? 10 : 40;
            document.getElementById('sucLog').innerText = baseGain + " TL kazandın!";
            updateUI(); saveGame();
        } else { alert("Enerjin yok!"); }
    }

    function buyAmmo() {
        if(player.para >= 300) { player.para -= 300; player.mermi += 50; updateUI(); saveGame(); }
    }

    function buyEnergy() {
        if(player.para >= 150) { player.para -= 150; player.enerji = Math.min(player.enerji + 50, 100); updateUI(); saveGame(); }
    }

    function rest() {
        player.enerji = Math.min(player.enerji + 40, 100);
        updateUI(); saveGame();
        alert("Sığınakta güç topladın.");
    }

    function attackPlayer() {
        if(player.mermi >= 30) {
            player.mermi -= 30;
            let winXp = player.cete ? 100 : 60;
            player.xp += winXp;
            document.getElementById('attackLog').innerText = "Baskın başarılı! +" + winXp + " XP";
            updateUI(); saveGame();
        } else { alert("Mermin yok!"); }
    }

    function updateUI() {
        document.getElementById('sPara').innerText = player.para;
        document.getElementById('sEnerji').innerText = player.enerji;
        document.getElementById('sMermi').innerText = player.mermi;
        document.getElementById('sXp').innerText = player.xp;
    }

    function updateLeaderboard() {
        let table = document.getElementById('rankTable');
        table.innerHTML = "<tr><th>Sıra</th><th>Oyuncu</th><th>XP</th></tr>";
        let bots = [
            {n: player.name + " (Sen)", x: player.xp},
            {n: "Polat", x: 2500}, {n: "Çakır", x: 1800}, {n: "Memati", x: 1200}, {n: "Gaddar", x: 500}
        ].sort((a,b) => b.x - a.x);
        bots.forEach((u, i) => {
            table.innerHTML += `<tr><td>${i+1}</td><td>${u.n}</td><td>${u.x}</td></tr>`;
        });
    }

    function saveGame() { localStorage.setItem('mafya_v2', JSON.stringify(player)); }
    function loadGame() {
        let d = localStorage.getItem('mafya_v2');
        if(d) {
            let s = JSON.parse(d);
            if(s.name == player.name) player = s;
        }
    }
    function resetGame() { if(confirm("Tüm karakter verileri silinecek!")) { localStorage.clear(); location.reload(); } }
</script>
</body>
</html>
