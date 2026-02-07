<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <title>Okul Bildirim Sistemi</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: orange;
      background-image: url("rttyr.jpg");
      background-size: cover;
      background-position: center;
      background-attachment: fixed;
      text-align: center;
      padding-top: 100px;
      margin: 0;
      min-height: 100vh;
      color: white;
    }

    .sol-ust-yazi { position: absolute; top: 15px; left: 15px; font-size: 14px; text-shadow: 1px 1px 2px black; }
    .sol-alt-yazi { position: fixed; bottom: 15px; left: 15px; font-size: 12px; text-shadow: 1px 1px 2px black; opacity: 0.8; }
    h1 { font-size: 40px; text-shadow: 2px 2px 5px black; }
    p { font-size: 20px; text-shadow: 1px 1px 4px black; }

    .ana-buton {
      background-color: #4CAF50; color: white; padding: 15px 30px;
      font-size: 18px; border: none; border-radius: 10px; cursor: pointer;
      box-shadow: 0 4px 6px rgba(0,0,0,0.3);
    }

    /* BİLDİRİM FORMU ŞABLONU */
    #bildirimAlani {
      display: none; /* Başlangıçta gizli */
      background: rgba(0, 0, 0, 0.7);
      padding: 30px;
      border-radius: 15px;
      display: inline-block;
    }

    input, textarea {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border-radius: 5px;
      border: none;
      display: block;
      box-sizing: border-box; /* Taşmayı önler */
    }

    .gonder-butonu {
      background-color: #2196F3;
      color: white;
      width: 100%;
      padding: 10px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="sol-ust-yazi">Sistem Girişi: Aktif</div>
  <div class="sol-alt-yazi">Resmi Seyhan Rotary Anadolu Lisesi Ürünüdür</div>

  <h1>Okul Bildirim Sistemi</h1>
  <p>Öğrenciler sorun bildirebilir.</p>

  <button id="acmaButonu" class="ana-buton" onclick="acKutuyu()">Bildirim Oluştur</button>

  <div id="bildirimAlani" style="display: none;">
    <form action="https://formspree.io/f/mjgevpyl" method="POST">
      
      <label>E-posta Adresiniz (Cevap için):</label>
      <input type="email" name="email" placeholder="ornek@okul.com" required>

      <label>Sorununuz:</label>
      <textarea name="message" rows="5" placeholder="Lütfen detaylıca yazın..." required></textarea>

      <button type="submit" class="gonder-butonu">Yönetime Gönder</button>
    </form>
  </div>

  <script>
    function acKutuyu() {
      // Form kutusunu göster
      document.getElementById("bildirimAlani").style.display = "inline-block";
      // Bildirim oluştur butonunu gizle
      document.getElementById("acmaButonu").style.display = "none";
    }
  </script>

</body>
</html>
