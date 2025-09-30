<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Día de los Hot Wheels 🚗</title>
  <style>
    body {
      margin: 0;
      font-family: "Times New Roman", serif;
      background-color: #000;
      color: #ff69b4;
      text-align: center;
      padding: 30px;
      overflow-x: hidden;
    }

    h1 {
      font-size: 2.5rem;
      margin-bottom: 15px;
      animation: aparecer 2s ease-in-out;
    }

    p {
      font-size: 1.2rem;
      margin-bottom: 25px;
      animation: aparecer 3s ease-in-out;
    }

    .gallery {
      margin: 20px auto;
      max-width: 400px;
      height: 100px;
      position: relative;
      overflow: hidden;
    }

    .car {
      font-size: 4rem;
      position: absolute;
      bottom: 0;
      animation: conducir 6s ease-in-out infinite alternate, latido 2s infinite;
      transition: transform 0.3s;
    }

    .car:hover {
      transform: scale(1.2) rotate(-5deg);
    }

    button {
      background-color: #ff69b4;
      color: #000;
      font-weight: bold;
      border: none;
      padding: 15px 30px;
      border-radius: 30px;
      font-size: 1rem;
      cursor: pointer;
      margin-top: 25px;
      animation: vibrar 1s infinite;
      transition: all 0.3s;
    }

    button:hover {
      background-color: #ff1493;
      transform: scale(1.1);
    }

    #mensaje {
      margin-top: 20px;
      font-size: 1.7rem;
      color: #ff69b4;
      animation: aparecer 2s ease-in-out;
      text-shadow: 0 0 10px #ff1493, 0 0 20px #ff69b4, 0 0 30px #ff69b4;
      font-weight: bold;
    }

    /* Animaciones */
    @keyframes aparecer {
      from { opacity: 0; transform: translateY(-20px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes latido {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }

    @keyframes vibrar {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-3px); }
      75% { transform: translateX(3px); }
    }

    @keyframes flotar {
      0% { transform: translateY(0) scale(1); opacity: 1; }
      100% { transform: translateY(-200px) scale(1.5); opacity: 0; }
    }

    @keyframes conducir {
      0% { left: 0; transform: translateY(0); }
      50% { left: 50%; transform: translateY(-10px); }
      100% { left: 80%; transform: translateY(0); }
    }

    .corazon {
      position: fixed;
      bottom: 20px;
      font-size: 2rem;
      color: #ff69b4;
      animation: flotar 3s linear forwards;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <h1>💖 Te amo, no serás espectador 💖</h1>
  <p>Feliz día de los Hot Wheels al mejor compañero de vida 🚗✨</p>

  <div class="gallery">
    <div class="car">🚗</div>
  </div>

  <button onclick="mostrarAmor()">Haz clic aquí 💝</button>

  <p id="mensaje"></p>

  <script>
    function mostrarAmor() {
      document.getElementById("mensaje").innerText = "💘 Te amo tiquitito 💘";

      // Crear corazones flotando
      for (let i = 0; i < 10; i++) {
        let corazon = document.createElement("div");
        corazon.classList.add("corazon");
        corazon.innerText = "💖";
        corazon.style.left = Math.random() * window.innerWidth + "px";
        document.body.appendChild(corazon);

        setTimeout(() => {
          corazon.remove();
        }, 3000);
      }
    }
  </script>
</body>
</html>

