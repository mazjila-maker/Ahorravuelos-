<!doctype html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="AhorraVuelos: encuentra opciones para organizar tus viajes, vuelos, hoteles, coches, trenes, autobuses y conectividad móvil.">
<title>AhorraVuelos | Tu viaje empieza aquí</title>
<style>
:root{--navy:#10233f;--blue:#1769e0;--cyan:#eaf5ff;--ink:#17243a;--muted:#607087;--line:#e4eaf2;--bg:#f6f9fd;--white:#fff;--green:#14865c}
*{box-sizing:border-box}body{margin:0;font-family:Arial,Helvetica,sans-serif;background:var(--bg);color:var(--ink)}
header{background:var(--navy);color:white;padding:18px 5%;display:flex;align-items:center;justify-content:space-between;gap:14px;flex-wrap:wrap}
.logo{font-size:23px;font-weight:800;letter-spacing:-.5px}.logo span{color:#65c5ff}
nav{display:flex;gap:18px;flex-wrap:wrap}nav a{color:#eaf3ff;text-decoration:none;font-size:14px}
.hero{padding:62px 5% 48px;background:linear-gradient(125deg,#10233f,#1769e0);color:white}
.hero-inner{max-width:1100px;margin:auto}.eyebrow{font-size:12px;font-weight:700;letter-spacing:1.6px;color:#a8ddff;text-transform:uppercase}
h1{font-size:clamp(34px,6vw,58px);line-height:1.04;max-width:720px;margin:12px 0}
.hero p{font-size:17px;line-height:1.6;max-width:650px;color:#e3efff}
.search{margin-top:28px;background:white;color:var(--ink);padding:18px;border-radius:16px;max-width:850px;box-shadow:0 12px 35px #06152c55}
.search h2{font-size:18px;margin:0 0 14px}.fields{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:10px}
label{font-size:12px;color:var(--muted);display:block;margin-bottom:6px}input,select{width:100%;padding:12px;border:1px solid var(--line);border-radius:9px;font-size:14px;background:white}
button,.btn{border:0;border-radius:10px;padding:13px 17px;background:var(--blue);color:white;font-weight:700;text-decoration:none;display:inline-block;text-align:center;cursor:pointer}
.search button{width:100%;margin-top:12px}
section{padding:44px 5%;max-width:1200px;margin:auto}.section-head{margin-bottom:22px}.section-head h2{font-size:27px;margin:0 0 8px}.section-head p{margin:0;color:var(--muted);line-height:1.5}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
.card{background:white;border:1px solid var(--line);border-radius:15px;padding:21px;display:flex;flex-direction:column;min-height:220px}
.icon{font-size:30px}.card h3{margin:12px 0 7px}.card p{color:var(--muted);font-size:14px;line-height:1.5;flex:1}
.card .btn{width:100%}.btn.secondary{background:#eaf2ff;color:#1455ae}
.feature{background:var(--cyan);border:1px solid #d5eaff;border-radius:18px;padding:24px;display:flex;align-items:center;justify-content:space-between;gap:20px;flex-wrap:wrap}
.feature h2{margin:0 0 8px}.feature p{margin:0;color:#435b77;line-height:1.5;max-width:650px}
.note{font-size:12px;color:var(--muted);line-height:1.5;margin-top:18px}
footer{background:var(--navy);color:#dbe8f8;padding:28px 5%;font-size:13px;line-height:1.6}
footer a{color:#9ed8ff}
@media(max-width:600px){header{align-items:flex-start}.hero{padding-top:42px}nav{gap:12px}.feature .btn{width:100%}}
</style>
</head>
<body>
<header>
  <div class="logo">Ahorra<span>Vuelos</span></div>
  <nav aria-label="Navegación">
    <a href="#servicios">Servicios</a><a href="#conectividad">Internet para viajar</a><a href="#como-funciona">Cómo funciona</a>
  </nav>
</header>
<main>
<section class="hero">
  <div class="hero-inner">
    <div class="eyebrow">Viajes por todo el mundo</div>
    <h1>Tu próximo viaje empieza aquí.</h1>
    <p>Compara opciones para organizar tu viaje: vuelos, alojamiento, alquiler de coches, trenes, autobuses y conexión móvil.</p>
    <div class="search">
      <h2>¿Qué estás buscando?</h2>
      <div class="fields">
        <div><label for="tipo">Servicio</label><select id="tipo"><option>Vuelos</option><option>Hoteles</option><option>Alquiler de coches</option><option>Trenes y autobuses</option></select></div>
        <div><label for="origen">Origen</label><input id="origen" placeholder="Ciudad de salida"></div>
        <div><label for="destino">Destino</label><input id="destino" placeholder="¿Adónde quieres ir?"></div>
        <div><label for="fecha">Fecha aproximada</label><input id="fecha" type="date"></div>
      </div>
      <button type="button" onclick="alert('Estamos preparando la conexión de búsqueda para este servicio. Próximamente podrás consultar ofertas aquí.')">Buscar opciones</button>
    </div>
  </div>
</section>
<section id="servicios">
  <div class="section-head"><h2>Organiza todo tu viaje</h2><p>Elige el servicio que necesitas. Iremos activando las búsquedas y reservas a medida que conectemos cada proveedor.</p></div>
  <div class="cards">
    <article class="card"><div class="icon">✈️</div><h3>Vuelos</h3><p>Encuentra opciones de vuelos para tu próximo destino.</p><a class="btn secondary" href="#servicios" onclick="alert('La búsqueda de vuelos se activará al conectar un proveedor de vuelos.')">Buscar vuelos</a></article>
    <article class="card"><div class="icon">🏨</div><h3>Hoteles</h3><p>Busca alojamiento para escapadas, vacaciones y viajes de trabajo.</p><a class="btn secondary" href="#servicios" onclick="alert('La búsqueda de hoteles se activará al conectar un proveedor.')">Buscar hoteles</a></article>
    <article class="card"><div class="icon">🚗</div><h3>Alquiler de coches</h3><p>Explora opciones de movilidad para recorrer tu destino.</p><a class="btn secondary" href="#servicios" onclick="alert('El alquiler de coches se activará al conectar un proveedor.')">Ver coches</a></article>
    <article class="card"><div class="icon">🚆</div><h3>Trenes y autobuses</h3><p>Prepara trayectos por ciudad, país o entre destinos.</p><a class="btn secondary" href="#servicios" onclick="alert('Los trenes y autobuses se activarán al conectar proveedores.')">Buscar trayectos</a></article>
  </div>
</section>
<section id="conectividad">
  <div class="feature">
    <div><div class="eyebrow" style="color:#1769e0">Conectividad internacional</div><h2>Internet para viajar con Drimsim</h2><p>Consulta las opciones de SIM y eSIM de Drimsim para mantenerte conectado durante tus viajes.</p><p class="note">Al acceder mediante este enlace, la compra puede generar una comisión para AhorraVuelos, sin coste adicional para ti según las condiciones del programa.</p></div>
    <a class="btn" href="https://drimsim.tpo.lv/yWE7zejP" target="_blank" rel="noopener noreferrer">Ver SIM / eSIM Drimsim</a>
  </div>
</section>
<section id="como-funciona">
  <div class="section-head"><h2>Cómo funciona AhorraVuelos</h2><p>Una plataforma para descubrir servicios de viaje y acceder a los proveedores asociados.</p></div>
  <div class="cards">
    <article class="card"><div class="icon">🔎</div><h3>1. Elige</h3><p>Selecciona el servicio que necesitas para tu viaje.</p></article>
    <article class="card"><div class="icon">🌍</div><h3>2. Consulta</h3><p>Accede a las opciones del proveedor cuando su conexión esté activada.</p></article>
    <article class="card"><div class="icon">🤝</div><h3>3. Reserva</h3><p>Completa la reserva directamente en la web del proveedor y revisa sus condiciones.</p></article>
  </div>
  <p class="note">Aviso: esta versión es una demostración web. Salvo el enlace de Drimsim, los botones de búsqueda aún no consultan inventario, no realizan reservas ni procesan pagos. Las reservas se completan en las plataformas de los proveedores cuando se conecten sus programas. AhorraVuelos puede recibir comisiones por enlaces de afiliación.</p>
</section>
</main>
<footer>
  <strong>AhorraVuelos</strong> · Tu viaje empieza aquí.<br>
  Las marcas y servicios pertenecen a sus respectivos titulares. Consulta precios, disponibilidad, equipaje, cancelaciones y demás condiciones en la web del proveedor antes de reservar.
</footer>
</body>
</html>
