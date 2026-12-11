[code (1).html](https://github.com/user-attachments/files/36237161/code.1.html)
<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Portafolio de Metodología de la Enseñanza de la Física</title>
<style>
  :root{--fondo:#f7f5f0;--papel:#fff;--tinta:#1d2433;--suave:#5b6475;--azul:#1f3a68;--acento:#a8572a;--linea:#e2ddd2}
  *{box-sizing:border-box;margin:0;padding:0}
  html{scroll-behavior:smooth}
  body{font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;background:var(--fondo);color:var(--tinta);line-height:1.65}
  h1,h2,h3{font-family:Georgia,"Times New Roman",serif;line-height:1.25}
  nav{position:sticky;top:0;background:var(--azul);z-index:5;display:flex;flex-wrap:wrap;justify-content:center;gap:4px 22px;padding:12px 16px}
  nav a{color:#fff;text-decoration:none;font-size:.92rem}
  nav a:hover,nav a:focus-visible{text-decoration:underline}
  header{text-align:center;padding:72px 16px 56px;border-bottom:1px solid var(--linea)}
  header h1{font-size:clamp(1.8rem,5vw,3rem);color:var(--azul);max-width:760px;margin:0 auto 18px}
  header p{color:var(--suave)}
  .formula{font-family:Georgia,serif;font-style:italic;color:var(--acento);font-size:1.3rem;margin-bottom:14px}
  main{max-width:880px;margin:0 auto;padding:0 16px}
  section{padding:52px 0 8px;scroll-margin-top:50px}
  h2{font-size:1.6rem;color:var(--azul);border-bottom:3px solid var(--acento);display:inline-block;padding-bottom:4px;margin-bottom:22px}
  .rejilla{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:16px}
  .tarjeta{background:var(--papel);border:1px solid var(--linea);border-radius:8px;padding:20px}
  .tarjeta h3{font-size:1.1rem;margin-bottom:8px}
  .tarjeta p{color:var(--suave);font-size:.95rem}
  .tarjeta a{display:inline-block;margin-top:12px;color:var(--acento);font-weight:600}
  .pendiente{display:inline-block;margin-top:12px;color:var(--suave);font-size:.85rem;font-style:italic}
  footer{text-align:center;color:var(--suave);padding:48px 16px 28px;font-size:.9rem}
  #foto,.sinfoto{width:140px;height:140px;border-radius:50%;object-fit:cover;margin:0 auto 20px;display:block;border:4px solid var(--acento)}
  .sinfoto{display:grid;place-items:center;color:var(--suave);background:var(--papel)}
  .sub{margin:20px 0 8px}
  dl{display:grid;grid-template-columns:auto 1fr;gap:4px 16px}
  dt{font-weight:600}
  ul{padding-left:18px;margin-bottom:8px}
  .boton{display:inline-block;margin:16px 0;background:var(--azul);color:#fff;padding:10px 20px;border-radius:6px;text-decoration:none}
  .tarjeta a.boton{color:#fff}
  #cifras{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:12px;text-align:center}
  #cifras strong{display:block;font:700 2rem Georgia,serif;color:var(--acento)}
  .tabla{overflow-x:auto}
  table{width:100%;border-collapse:collapse;background:var(--papel)}
  th,td{border:1px solid var(--linea);padding:10px 12px;text-align:left}
  th{background:var(--azul);color:#fff}
  #invertida{margin-bottom:16px}
  .momento{border-top:3px solid var(--acento);padding-top:10px}
  .momento h4{color:var(--azul);font:700 1.05rem Georgia,serif;margin-bottom:6px}
  .momento p{margin-bottom:8px}
  .tarjeta .momento p.meta{color:var(--tinta);background:var(--fondo);border-radius:6px;padding:8px 10px}
</style>
</head>
<body>
<nav>
  <a href="#presentacion">Presentación</a>
  <a href="#metodologias">Metodologías activas</a>
  <a href="#proyecto">Proyecto web</a>
  <a href="#recursos">Recursos</a>
  <a href="#tic">TIC</a>
  <a href="#trabajos">Trabajos</a>
  <a href="#reflexion">Reflexión</a>
</nav>
<header>
  <img id="foto" src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/2wBDAAMCAgMCAgMDAwMEAwMEBQgFBQQEBQoHBwYIDAoMDAsKCwsNDhIQDQ4RDgsLEBYQERMUFRUVDA8XGBYUGBIUFRT/2wBDAQMEBAUEBQkFBQkUDQsNFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBQUFBT/wAARCAEgASADASIAAhEBAxEB/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6/9oADAMBAAIRAxEAPwD9U6KKKACiiigAooooAKKKKACiiigAooooAKKKrmRt7J8vbbz+eaALFRuf92vPPHvx/wDh58L7eafxV4z0fR4Y/vLNdKzjBwcopLdfavjT4hf8Flvh14f1S4tfDPhrVvEsULFUvJGW3ilI43LnJ2/UUAfoWH8z/wCK7U4HP91q/F/4g/8ABY/4p65qDP4X0LQ/DVp2W6RryT25yuD+FcNN/wAFYv2gJemsaLF/1z03H/s1AH7s/wCrT/7GliPyf/WxX4haJ/wWB+OGmfLe2/hnVV/vSae8bfmHr0bwX/wWp8W2d4n/AAlHgTTdQtNvzNp900D59QCCCKAP17or4D8F/wDBYz4SaxsTxBpXiDw/K38X2VZoh9SGz+lfWfwq+PvgT42aWt74M8VabrqMMmG3l/fR+oKHDAj6UgPSMilqsjMf93+f496sA5pgLRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABTKfTH70CY1Xp+6olFPbpQTsJJJ5f8NN87O3/aXIbtSSn92/+NeI/tf/AB1tP2e/gX4l8US3H2fUPJ+y6aq8vJcuMLge3Jz2xTsx3Yz46/tp/Cn9neX7J4r8Rx/2rtLrpdgvn3OB0yqnjPvX51/tYf8ABWbVfiRoV34X+F9jdeF9PvEMV1rVw4+1undYwP8AVg+v3vSvz68SeILvxJrd7qd7d3F7d3UzTy3F1IZJZHJJLMx6nmst2qmii3qGp3ep3DXF5cSXdxJy00zs7tyeSScnv1qmTSnGflptKwATmiiilYBd1BakoosAu+t/wd46174f+ILbW/Dmq3Wi6rbuHS6s5SjcEHBwfmHHIPB71z9FOwH6V/s/f8Fh/EehyW+n/FPRI/EFjwn9rabiG6TkAs8f3XAHZcGv09+EPxs8I/HHwfb+JfB+qw6rpkgG7y2/exMeqSJ1Rh6Gv5mVevY/2bv2l/F37OfjRdY8P6rNb28hH2uwY5trtR0WRP6jmqUQP6PDcf7H8W2pVNeO/s1ftF+Hf2lPh5ZeI9CuI0n2lL3T94MttKDhgRnIX0NevpJUNW0YEtFMR/MFKzUgHUU3dRuoAdRTd1
