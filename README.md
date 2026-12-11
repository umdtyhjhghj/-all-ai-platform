
# ALL AI

Tek platformda yapay zekâ sistemleri.

## Modüller

- ALL AI – Yapay zekâ sohbet platformu
- ATATÜRK AI – Tarihî bilgi ve sesli sohbet
- BITCOIN AI – Gerçek piyasa analizi ve borsa bağlantısı
- Finans Merkezi – Gerçek finansal raporlar
- Araştırma Merkezi – Kaynak ve haber araştırması

## Geliştirme

Proje aşamalı olarak geliştirilecektir.
Henüz bağlanmamış özellikler çalışıyor gibi gösterilmeyecektir.

<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ALL AI | Yapay Zekâ Platformu</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: #080c16;
      color: white;
      font-family: Arial, sans-serif;
    }
    header {
      padding: 24px;
      border-bottom: 1px solid #25324a;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .logo { font-size: 27px; font-weight: bold; }
    .logo span { color: #7295ff; }
    .status { color: #e5bd68; font-size: 12px; }
    .layout { display: flex; min-height: calc(100vh - 80px); }
    nav {
      width: 240px;
      padding: 20px;
      background: #101827;
      border-right: 1px solid #25324a;
    }
    nav button {
      display: block;
      width: 100%;
      margin: 8px 0;
      padding: 14px;
      color: #dce5fa;
      background: #19253a;
      border: 1px solid #293954;
      border-radius: 10px;
      text-align: left;
      cursor: pointer;
    }
    nav button:hover { background: #304775; }
    main { flex: 1; padding: 30px; }
    .panel {
      max-width: 850px;
      margin: 35px auto;
      padding: 28px;
      background: #111b2b;
      border: 1px solid #2a3b58;
      border-radius: 18px;
    }
    h1 { color: #91aaff; }
    p { color: #b4c0d5; line-height: 1.7; }
    .notice {
      padding: 15px;
      margin-top: 20px;
      background: #292316;
      border: 1px solid #6a542c;
      border-radius: 10px;
      color: #f0dcae;
    }
    .hidden { display: none; }
    @media(max-width:650px) {
      .layout { flex-direction: column; }
      nav { width: 100%; }
      main { padding: 15px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">✦ ALL <span>AI</span></div>
    <div class="status">● Bağlantılar kurulacak</div>
  </header>

  <div class="layout">
    <nav>
      <button onclick="showPage('chat')">💬 ALL AI Sohbet</button>
      <button onclick="showPage('ataturk')">🔷 ATATÜRK AI</button>
      <button onclick="showPage('bitcoin')">₿ BITCOIN AI</button>
      <button onclick="showPage('finance')">📊 Finans Merkezi</button>
      <button onclick="showPage('research')">🌐 Araştırma Merkezi</button>
    </nav>

    <main>
      <section id="chat" class="panel">
        <h1>ALL AI Sohbet</h1>
        <p>Farklı yapay zekâ servislerini tek platformda buluşturma projesi.</p>
        <div class="notice">Gerçek API bağlantıları henüz kurulmadı.</div>
      </section>

      <section id="ataturk" class="panel hidden">
        <h1>ATATÜRK AI</h1>
        <p>Tarihî kaynaklar ve sesli yapay zekâ asistanı.</p>
        <div class="notice">Ses ve yapay zekâ bağlantısı henüz kurulmadı.</div>
      </section>

      <section id="bitcoin" class="panel hidden">
        <h1>BITCOIN AI</h1>
        <p>Gerçek piyasa verileri ve yetkilendirilmiş borsa işlemleri.</p>
        <div class="notice">Borsa bağlantısı henüz kurulmadı. Gerçek işlem yapılmıyor.</div>
      </section>

      <section id="finance" class="panel hidden">
        <h1>Finans Merkezi</h1>
        <p>Gerçek bakiye, kâr, zarar ve işlem raporları.</p>
        <div class="notice">Hesap bağlantısı bekleniyor.</div>
      </section>

      <section id="research" class="panel hidden">
        <h1>Araştırma Merkezi</h1>
        <p>Gerçek haber, piyasa ve araştırma kaynakları.</p>
        <div class="notice">Kaynak bağlantıları henüz kurulmadı.</div>
      </section>
    </main>
  </div>

  <script>
    function showPage(id) {
      document.querySelectorAll('main section').forEach(section => {
        section.classList.add('hidden');
      });
      document.getElementById(id).classList.remove('hidden');
    }
  </script>
</body>
</html>
