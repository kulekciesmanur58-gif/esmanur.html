<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Esmanur | Digital Workspace</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="dashboard">
    <aside class="sidebar">
        <div class="bot-section">
            <div class="avatar">🤖</div>
            <h3>Rehber Bot</h3>
            <div id="bot-bubble" class="bubble">Yükleniyor...</div>
        </div>
        <nav>
            <button class="nav-btn active" onclick="showPage('ajanda')">📅 Günlük Ajanda</button>
            <button class="nav-btn" onclick="showPage('analiz')">📊 Net Analizi</button>
            <button class="nav-btn" onclick="showPage('kaynaklar')">📚 Kaynak Rehberi</button>
            <button class="nav-btn" onclick="showPage('hedefler')">🎯 Gezi & Hedefler</button>
        </nav>
        <div class="motivasyon-card">
            <p id="quote-text">"Gelecek bugün hazırlananlarındır."</p>
        </div>
    </aside>

    <main class="content">
        <section id="ajanda" class="page active">
            <h2>Günlük Plan ve Çalışma Saati</h2>
            <div class="input-group">
                <input type="text" id="todo-input" placeholder="Yeni görev ekle...">
                <button onclick="addItem('todo-input', 'todo-list')">Ekle</button>
            </div>
            <ul id="todo-list" class="list"></ul>
            <hr>
            <div class="work-hour">
                <input type="number" id="hour-input" placeholder="Bugün kaç saat çalıştın?">
                <button onclick="saveHours()">Saati Kaydet</button>
                <div id="hour-stat"></div>
            </div>
        </section>

        <section id="analiz" class="page">
            <h2>Deneme Net Analiz Sistemi</h2>
            <p>Son deneme sonucunu gir, botun yorumunu al.</p>
            <div class="input-group">
                <input type="number" id="net-input" placeholder="Net Sayısı (0-120)">
                <button onclick="analyzeNets()">Analiz Et</button>
            </div>
            <div id="analysis-report" class="report-box"></div>
        </section>

        <section id="kaynaklar" class="page">
            <h2>Mühendislik Yolunda Kaynaklarım</h2>
            <div class="grid">
                <div class="card">
                    <h4>Matematik</h4>
                    <p>📺 Rehber Matematik</p>
                    <a href="https://www.youtube.com" target="_blank">Derse Git</a>
                </div>
                <div class="card">
                    <h4>Fizik</h4>
                    <p>📺 VIP Fizik</p>
                    <a href="https://www.youtube.com" target="_blank">Derse Git</a>
                </div>
            </div>
        </section>

        <section id="hedefler" class="page">
            <h2>Kişisel Keşif Listesi</h2>
            <div class="tabs-inner">
                <div class="sub-column">
                    <h3>🎬 İzlenecekler</h3>
                    <input type="text" id="film-input" placeholder="Film/Dizi..."><button onclick="addItem('film-input', 'film-list')">+</button>
                    <ul id="film-list" class="list"></ul>
                </div>
                <div class="sub-column">
                    <h3>🌍 Gezilecekler</h3>
                    <input type="text" id="gezi-input" placeholder="Yer..."><button onclick="addItem('gezi-input', 'gezi-list')">+</button>
                    <ul id="gezi-list" class="list"></ul>
                </div>
            </div>
        </section>
    </main>
</div>

<script src="script.js"></script>
</body>
</html>
