<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Agrinho 2026</title>
    <style>
        body { font-family: sans-serif; text-align: center; background: #f0f7f4; padding: 50px; }
        .card { background: white; padding: 30px; border-radius: 10px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); max-width: 400px; margin: 0 auto; }
        button { background: #27ae60; color: white; border: none; padding: 10px 20px; border-radius: 5px; cursor: pointer; }
        #msg { display: none; margin-top: 15px; color: #27ae60; font-weight: bold; }
    </style>
</head>
<body>

    <div class="card">
        <h2>Agrinho 2026 🌾</h2>
        <p>Tecnologia e Sustentabilidade no Campo.</p>
        <button onclick="clicou()">Ver Ideia</button>
        <p id="msg">Inovação para proteger o meio ambiente!</p>
    </div>

    <script>
        function clicou() {
            var m = document.getElementById("msg");
            m.style.display = m.style.display === "block" ? "none" : "block";
        }
    </script>

</body>
</html>
