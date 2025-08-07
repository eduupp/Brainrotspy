<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Venta - Mascotas Brainrots</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;700&display=swap');

  body {
    font-family: 'Nunito', sans-serif;
    margin: 0;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    color: #f0f0f0;
    overflow-x: hidden;
  }
  .container {
    max-width: 960px;
    margin: 30px auto;
    padding: 20px;
    background: rgba(0,0,0,0.3);
    border-radius: 15px;
    box-shadow: 0 0 15px rgba(255,255,255,0.2);
  }
  header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }
  h1 {
    font-size: 2.2rem;
    margin: 0;
    text-shadow: 0 2px 6px rgba(0,0,0,0.5);
  }
  .subtitle {
    font-size: 1rem;
    color: #d1c4e9;
    margin-top: 4px;
    font-weight: 600;
    text-shadow: 0 1px 4px rgba(0,0,0,0.4);
  }
  .seller {
    font-size: 1.1rem;
    text-align: right;
  }
  .phone {
    display: inline-block;
    margin-top: 8px;
    padding: 10px 18px;
    border-radius: 30px;
    background: #ff4081;
    color: #fff;
    text-decoration: none;
    font-weight: 700;
    box-shadow: 0 4px 10px #ff4081aa;
    transition: background 0.3s ease, box-shadow 0.3s ease;
  }
  .phone:hover,
  .phone:focus {
    background: #f50057;
    box-shadow: 0 6px 15px #f50057cc;
  }
  .gallery {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 20px;
    margin-top: 28px;
  }
  .card {
    background: rgba(255,255,255,0.1);
    border-radius: 15px;
    padding: 20px 15px;
    box-shadow: 0 4px 10px rgba(0,0,0,0.25);
    display: flex;
    flex-direction: column;
    align-items: center;
    text-align: center;
    font-size: 1.2rem;
    color: #fff;
    cursor: pointer;
    user-select: none;
    transform-style: preserve-3d;
    perspective: 800px;
    transition: transform 0.4s ease, box-shadow 0.4s ease;
  }
  .card:hover,
  .card:focus {
    transform: rotateY(15deg) scale(1.05);
    box-shadow: 0 8px 20px #ff4081cc;
  }
  .emoji {
    font-size: 5rem;
    margin-bottom: 12px;
    animation: bounce 2.5s infinite ease-in-out;
  }
  .caption {
    font-weight: 700;
    text-shadow: 0 1px 3px rgba(0,0,0,0.5);
  }
  #message {
    margin-top: 30px;
    padding: 18px 25px;
    background: #ff4081;
    color: #fff;
    border-radius: 30px;
    font-weight: 700;
    text-align: center;
    box-shadow: 0 4px 15px #ff4081cc;
    opacity: 0;
    transform: translateY(20px);
    transition: opacity 0.6s ease, transform 0.6s ease;
    pointer-events: none;
  }
  #message.show {
    opacity: 1;
    transform: translateY(0);
    pointer-events: auto;
  }
  #message a {
    color: #fff;
    text-decoration: underline;
  }
  footer {
    margin-top: 40px;
    text-align: center;
    font-size: 1rem;
    color: #ddd;
    user-select: none;
  }

  @keyframes bounce {
    0%, 100% { transform: translateY(0); }
    50% { transform: translateY(-15px); }
  }

  @media (max-width: 480px) {
    h1 {
      font-size: 1.8rem;
    }
    .gallery {
      grid-template-columns: repeat(auto-fill, minmax(130px, 1fr));
      gap: 15px;
    }
    .card {
      font-size: 1rem;
      padding: 15px 10px;
    }
    .emoji {
      font-size: 4rem;
      margin-bottom: 10px;
    }
  }
</style>
</head>
<body>
  <div class="container" role="main">
    <header>
      <div>
        <h1>Mascotas y Secretos de Brainrots</h1>
        <div class="subtitle">Venta de mascotas raras y objetos especiales.</div>
      </div>
      <div class="seller" aria-label="Información del vendedor">
        <div id="seller-name">Vendedor de Juegos</div>
        <a id="phone-link" class="phone" href="tel:+595982023030" aria-label="Llamar al número +595982023030">+595982023030</a>
      </div>
    </header>

    <section class="gallery" id="gallery" aria-label="Lista de mascotas en venta">
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Vaca Saturnita — 5.000 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Vaca Saturnita — 5.000 Gs')}">
        <div class="emoji" aria-hidden="true">🐄</div>
        <div class="caption">Vaca Saturnita — 5.000 Gs</div>
      </div>
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Orcalero — 2.500 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Orcalero — 2.500 Gs')}">
        <div class="emoji" aria-hidden="true">🐋</div>
        <div class="caption">Orcalero — 2.500 Gs</div>
      </div>
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Tralalero Tralala — 1.000 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Tralalero Tralala — 1.000 Gs')}">
        <div class="emoji" aria-hidden="true">🎭</div>
        <div class="caption">Tralalero Tralala — 1.000 Gs</div>
      </div>
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Matteo — 2.500 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Matteo — 2.500 Gs')}">
        <div class="emoji" aria-hidden="true">🐾</div>
        <div class="caption">Matteo — 2.500 Gs</div>
      </div>
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Tresnotuzzo Turbo 3000 — 2.000 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Tresnotuzzo Turbo 3000 — 2.000 Gs')}">
        <div class="emoji" aria-hidden="true">🚀</div>
        <div class="caption">Tresnotuzzo Turbo 3000 — 2.000 Gs</div>
      </div>
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Graippus Medussi 5m/sg — 10.000 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Graippus Medussi 5m/sg — 10.000 Gs')}">
        <div class="emoji" aria-hidden="true">⚡</div>
        <div class="caption">Graippus Medussi 5m/sg — 10.000 Gs</div>
      </div>
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Mascotas especiales (+1M) — 5.000 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Mascotas especiales (+1M) — 5.000 Gs')}">
        <div class="emoji" aria-hidden="true">⭐</div>
        <div class="caption">Mascotas especiales (+1M) — 5.000 Gs</div>
      </div>
      <div class="card" tabindex="0" role="button" aria-pressed="false" onclick="showMessage('Mascotas especiales (-1M) — 2.500 Gs')" onkeypress="if(event.key==='Enter'){showMessage('Mascotas especiales (-1M) — 2.500 Gs')}">
        <div class="emoji" aria-hidden="true">⭐</div>
        <div class="caption">Mascotas especiales (-1M) — 2.500 Gs</div>
      </div>
    </section>

    <div id="message" role="alert" aria-live="polite"></div>

    <footer>
      <div>Esta página no necesita conexión ni archivos extras.</div>
      <div style="margin-top: 6px;">Número de contacto: <strong>+595982023030</strong></div>
    </footer>
  </div>

  <script>
    function showMessage(item) {
      const messageDiv = document.getElementById('message');
      messageDiv.classList.remove('show');
      // For animation restart
      void messageDiv.offsetWidth;
      messageDiv.innerHTML = `
        Has seleccionado: <strong>${item}</strong>.<br/>
        Para hacer la compra, por favor escribí al número: <a href="tel:+595982023030" style="color:#fff; text-decoration: underline;">+595982023030</a>
      `;
      messageDiv.classList.add('show');
      messageDiv.scrollIntoView({ behavior: 'smooth' });
    }
  </script>
</body>
</html>
