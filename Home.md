<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Generador de Link WhatsApp</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f5f5f5;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .box {
      background: white;
      padding: 25px;
      border-radius: 12px;
      width: 100%;
      max-width: 400px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    }
    h2 {
      text-align: center;
      margin-bottom: 15px;
    }
    input, textarea, button {
      width: 100%;
      margin-bottom: 12px;
      padding: 10px;
      border-radius: 8px;
      border: 1px solid #ccc;
      font-size: 14px;
    }
    button {
      background: #25D366;
      color: white;
      border: none;
      cursor: pointer;
      font-weight: bold;
    }
    .link {
      word-break: break-all;
      background: #f1f1f1;
      padding: 10px;
      border-radius: 8px;
      font-size: 13px;
    }
  </style>
</head>
<body>

<div class="box">
  <h2>Generador de Link WhatsApp</h2>

  <input type="text" id="phone" placeholder="Número (Ej: 573002573965)" value="573002573965">

  <textarea id="message" rows="4" placeholder="Escribe el mensaje..."></textarea>

  <button onclick="generateLink()">Generar link</button>

  <div id="result" class="link" style="display:none;"></div>
</div>

<script>
  function generateLink() {
    const phone = document.getElementById("phone").value;
    const message = encodeURIComponent(document.getElementById("message").value);
    const link = `https://wa.me/${phone}?text=${message}`;
    
    const result = document.getElementById("result");
    result.style.display = "block";
    result.innerHTML = `<a href="${link}" target="_blank">${link}</a>`;
  }
</script>

</body>
</html>
