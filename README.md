# Vent-website
<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8">
  <title>Vent – Lucht je hart</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600&family=Inter&display=swap" rel="stylesheet">
  <style>
    body {
      margin: 0;
      font-family: 'Inter', sans-serif;
      background-color: #F5F1EC;
      color: #1F3D36;
      line-height: 1.6;
    }
    header {
      padding: 80px 20px;
      text-align: center;
    }
    h1 {
      font-family: 'Playfair Display', serif;
      font-size: 3rem;
      margin-bottom: 10px;
    }
    img.logo {
      width: 180px;
      margin-bottom: 20px;
    }
    section {
      max-width: 900px;
      margin: auto;
      padding: 60px 20px;
    }
    .button {
      display: inline-block;
      margin: 10px 5px 10px 0;
      padding: 14px 28px;
      background: #1F3D36;
      color: #fff;
      text-decoration: none;
      border-radius: 30px;
      transition: 0.3s;
    }
    .button:hover {
      background: #2e563e;
    }
    .box {
      background: #fff;
      padding: 30px;
      border-radius: 16px;
      margin: 20px 0;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 20px 0;
    }
    th, td {
      padding: 14px;
      text-align: center;
      border: 1px solid #C2A878;
      font-size: 1.1rem;
    }
    th {
      background-color: #1F3D36;
      color: #fff;
    }
    form textarea {
      width: 100%;
      padding: 10px;
      margin-top: 10px;
      border-radius: 8px;
      border: 1px solid #C2A878;
      resize: vertical;
    }
    form button {
      margin-top: 10px;
    }
    footer {
      text-align: center;
      padding: 40px;
      font-size: 0.9rem;
      color: #6E6E6E;
    }
    @media(max-width:600px){
      h1 { font-size:2rem; }
      .button { padding:12px 24px; font-size:0.9rem; }
      img.logo { width: 140px; }
    }
  </style>
</head>
<body>

<header>
  <img src="logo.png" alt="Vent Logo" class="logo">
  <h1>Vent.</h1>
  <p>Lucht je hart. Anoniem en zonder oordeel.</p>
  <a class="button" href="#anoniem">Start anoniem gesprek</a>
  <a class="button" href="#sessie">Boek een sessie</a>
</header>

<section>
  <div class="box">
    <h2>Wat is Vent?</h2>
    <p>Vent is een veilige plek waar je anoniem kunt praten over alles wat jou bezighoudt. Zonder oordeel. Zonder verplichtingen.</p>
  </div>

  <div class="box" id="hoe">
    <h2>Hoe werkt het?</h2>
    <p>Start een gesprek. Vertel wat je voelt. Ontvang een eerlijke en respectvolle reactie.</p>
  </div>

  <div class="box">
    <h2>Voor wie is Vent?</h2>
    <p>Voor iedereen. Als je iets kwijt wilt, ben je hier welkom. Jong of oud. Man of vrouw. Alles mag, niets is te klein.</p>
  </div>

  <!-- Anoniem bericht -->
  <div class="box" id="anoniem">
    <h2>Start een anoniem gesprek</h2>
    <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
      <label for="message">Vertel wat je voelt:</label><br>
      <textarea id="message" name="message" rows="6" required></textarea><br>
      <button type="submit" class="button">Verstuur anoniem</button>
    </form>
    <p style="margin-top:10px; font-size:0.9rem; color:#6E6E6E;">Je gegevens worden nooit gedeeld. Alles blijft anoniem.</p>
  </div>

  <!-- Persoonlijke sessies -->
  <div class="box" id="sessie">
    <h2>Persoonlijke sessies</h2>
    <p>Soms wil je meer dan een standaard reactie. Boek een persoonlijk gesprek met een luisterend oor, volledig anoniem en vertrouwelijk.</p>
    <table>
      <tr>
        <th>Duur</th>
        <th>Prijs</th>
      </tr>
      <tr>
        <td>30 minuten</td>
        <td>€28</td>
      </tr>
      <tr>
        <td>60 minuten</td>
        <td>€55</td>
      </tr>
    </table>
    <p>Kies je sessie en betaal direct:</p>
    
    <!-- 30 minuten betalingen -->
    <a class="button" href="YOUR_TIKKIE_LINK_30" target="_blank">➡️ 30 min - Betaal met Tikkie</a>
    <a class="button" href="YOUR_IDEAL_LINK_30" target="_blank">➡️ 30 min - Betaal met iDEAL</a>
    
    <!-- 60 minuten betalingen -->
    <a class="button" href="YOUR_TIKKIE_LINK_60" target="_blank">➡️ 60 min - Betaal met Tikkie</a>
    <a class="button" href="YOUR_IDEAL_LINK_60" target="_blank">➡️ 60 min - Betaal met iDEAL</a>

    <p style="margin-top:10px; font-size:0.9rem; color:#6E6E6E;">
      Na betaling plannen we samen je sessie. Alles volledig vertrouwelijk.
    </p>
  </div>
</section>

<footer>
  © Vent — Anoniem • Veilig • Vertrouwelijk
</footer>

</body>
</html>