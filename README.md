<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Para mi Amor ❤️</title>
<style>
body{margin:0;font-family:Arial;background:#ffe6ec;text-align:center;color:#5b2a3a}
.pantalla{display:none;min-height:100vh;padding:30px 20px;box-sizing:border-box;flex-direction:column;justify-content:center;align-items:center}
.pantalla.activa{display:flex}
h1{font-size:32px} h2{font-size:26px}
img{width:90%;max-width:320px;border-radius:15px;margin:10px 0;border:5px solid white;box-shadow:0 5px 15px rgba(0,0,0,.2)}
.boton{background:#ff5c8a;color:white;border:none;padding:15px 30px;border-radius:30px;font-size:18px;margin-top:20px;cursor:pointer}
.nota{background:#fff89a;padding:15px;margin:8px;width:80%;max-width:280px;border-radius:5px;transform:rotate(-2deg);box-shadow:0 3px 8px rgba(0,0,0,.15);font-size:18px}
.carta{background:white;padding:20px;border-radius:15px;text-align:left;line-height:1.6;max-width:340px}
</style>
</head>
<body>

<!-- PARTE 1 -->
<div class="pantalla activa" id="p1">
<h1>Para mi Amor ❤️</h1>
<p>Tengo algo para vos...</p>
<img src="PHOTO-2026-12-02-21-15-33 (1).jpg">
<button class="boton" onclick="ir(2)">Toca acá ❤️</button>
</div>

<!-- PARTE 2 - TUS 5 FOTOS -->
<div class="pantalla" id="p2">
<h2>Nuestras Fotitos 📸</h2>
<img src="PHOTO-2026-12-02-21-15-33 (1).jpg">
<img src="PHOTO-2026-12-02-21-15-33 (2).jpg">
<img src="PHOTO-2026-12-02-21-15-33 (3).jpg">
<img src="PHOTO-2026-12-02-21-15-33 (4).jpg">
<img src="PHOTO-2026-12-02-21-15-33 (5).jpg">
<button class="boton" onclick="ir(3)">Siguiente ❤️</button>
</div>

<!-- PARTE 3 -->
<div class="pantalla" id="p3">
<h2>Detallitos que Amo de Ti 💕</h2>
<div class="nota">💛 Su sonrisa</div>
<div class="nota" style="background:#ffc2d1">🧡 Sus ojos marrones</div>
<div class="nota" style="background:#c3f0ca">🩷 Su personalidad</div>
<div class="nota" style="background:#c9e7ff">💚 Sus gestos</div>
<div class="nota" style="background:#e6ccff">💜 Todo de ella</div>
<button class="boton" onclick="ir(4)">Siguiente ❤️</button>
</div>

<!-- PARTE 4 - TU VIDEO -->
<div class="pantalla" id="p4">
<h2>Un videito para vos 🎥</h2>
<video controls style="width:90%;max-width:320px;border-radius:15px"><source src="VIDEO-2026-12-02-21-15-33 (1).mp4" type="video/mp4"></video>
<p>Este es de mis favoritos de nosotros</p>
<button class="boton" onclick="ir(5)">Última parte ❤️</button>
</div>

<!-- PARTE 5 -->
<div class="pantalla" id="p5">
<h2>Cartita para ti 💌</h2>
<div class="carta">
ACÁ VA TU CARTA LARGA - pegá tu texto acá
<br><br>
Te amo. - Agustín
</div>
<p>🎵 Until I Found You - Stephen Sanchez</p>
<a href="https://www.youtube.com/watch?v=GxldQ9eX2wo" target="_blank"><button class="boton">▶ Escuchar nuestra canción</button></a>
</div>

<script>
function ir(n){
document.querySelectorAll('.pantalla').forEach(p=>p.classList.remove('activa'));
document.getElementById('p'+n).classList.add('activa');
window.scrollTo(0,0);
}
</script>
</body>
</html>
