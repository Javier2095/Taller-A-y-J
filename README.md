<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Taller A y J — Reparación y Repuestos</title>
  <meta name="description" content="Taller A y J - Reparación y mantenimiento de motosierras y desmalezadoras. Venta de repuestos y servicio técnico en Av Pozo de la Virgen." />
  <style>
    /* RESET simple */
    *{box-sizing:border-box;margin:0;padding:0;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;}
    body{background:#f6f7fb;color:#1f2937;line-height:1.5}
    header{background:#0b6b4f;color:white;padding:18px 16px;display:flex;align-items:center;justify-content:space-between;gap:12px}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:56px;height:56px;background:#fff;border-radius:8px;display:flex;align-items:center;justify-content:center;color:#0b6b4f;font-weight:700}
    nav a{color:white;margin-left:12px;text-decoration:none;font-weight:600}
    .container{max-width:1100px;margin:20px auto;padding:0 16px}
    .hero{background:linear-gradient(90deg,#e6f5ef,white);padding:20px;border-radius:10px;display:flex;gap:20px;align-items:center;flex-wrap:wrap}
    .hero .left{flex:1;min-width:260px}
    .hero h1{font-size:24px;margin-bottom:8px}
    .hero p{color:#334155}
    .cta{margin-top:12px;display:flex;gap:8px}
    .btn{background:#0b6b4f;color:white;padding:10px 14px;border-radius:8px;text-decoration:none;font-weight:700;cursor:pointer}
    .btn.secondary{background:#fff;color:#0b6b4f;border:2px solid #0b6b4f}
    section{margin-top:20px}
    .grid{display:grid;gap:16px}
    /* servicios */
    .services{grid-template-columns:repeat(auto-fit,minmax(220px,1fr));}
    .card{background:white;padding:14px;border-radius:8px;border:1px solid #e6e9ef}
    .card h3{margin-bottom:8px}
    /* productos */
    .products{grid-template-columns:repeat(auto-fit,minmax(200px,1fr));}
    .product .price{font-weight:800;color:#0b6b4f}
    .catalog .actions{margin-top:10px;display:flex;gap:8px}
    /* gallery */
    .gallery{display:flex;gap:10px;flex-wrap:wrap}
    .gallery img{width:160px;height:100px;object-fit:cover;border-radius:6px;cursor:pointer;box-shadow:0 2px 6px rgba(0,0,0,0.08)}
    /* contact */
    .contact-grid{display:grid;grid-template-columns:1fr 320px;gap:16px}
    iframe{width:100%;height:260px;border:0;border-radius:8px}
    footer{margin-top:28px;padding:18px;text-align:center;color:#6b7280;font-size:14px}
    /* cart bar */
    .cartbar{position:fixed;right:16px;bottom:16px;background:#0b6b4f;color:white;padding:12px;border-radius:10px;box-shadow:0 8px 20px rgba(11,107,79,0.18);display:flex;gap:10px;align-items:center;z-index:40;cursor:pointer}
    .cart-count{background:#fff;color:#0b6b4f;padding:4px 8px;border-radius:999px;font-weight:700}
    /* modal gallery */
    .modal{position:fixed;inset:0;background:rgba(0,0,0,0.6);display:none;align-items:center;justify-content:center;padding:20px;z-index:80}
    .modal img{max-width:100%;max-height:90vh;border-radius:8px}
    @media(max-width:720px){
      header{flex-direction:column;align-items:flex-start}
      .contact-grid{grid-template-columns:1fr}
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">
      <div class="logo">A&amp;J</div>
      <div>
        <div style="font-weight:800">Taller A y J</div>
        <div style="font-size:13px;color:#d6fff0">Reparación de motosierras y desmalezadoras</div>
      </div>
    </div>
    <nav>
      <a href="#servicios">Servicios</a>
      <a href="#repuestos">Repuestos</a>
      <a href="#galeria">Galería</a>
      <a href="#contacto">Contacto</a>
    </nav>
  </header>

  <main class="container">
    <section class="hero">
      <div class="left">
        <h1>Reparación y Venta de Repuestos para Motosierras y Desmalezadoras</h1>
        <p>Servicio técnico profesional, repuestos originales y accesorios. Atención rápida y envío local. Ubicados en <strong>Av Pozo de la Virgen</strong>.</p>
        <div class="cta">
          <a class="btn" href="#repuestos">Ver Repuestos</a>
          <a class="btn secondary" href="https://wa.me/595985672905?text=Hola%20Taller%20A%20y%20J%2C%20quiero%20consultar" target="_blank" rel="noopener">WhatsApp: 0985672905</a>
        </div>
      </div>
      <div style="min-width:260px">
        <div class="card">
          <h3>Horario</h3>
          <p><strong>Lunes - Viernes:</strong> 08:00 - 18:00<br><strong>Sábados:</strong> 08:00 - 12:00</p>
          <h3 style="margin-top:10px">Ubicación</h3>
          <p>Av Pozo de la Virgen c/ calle X — Asunción</p>
        </div>
      </div>
    </section>

    <!-- Servicios -->
    <section id="servicios">
      <h2 style="margin-bottom:12px">Servicios</h2>
      <div class="grid services">
        <div class="card"><h3>Mantenimiento Preventivo</h3><p>Revisión completa, limpieza, ajuste de cadena, afilado y lubricación.</p></div>
        <div class="card"><h3>Reparación de Motores</h3><p>Toma de compresión, cambio de bujía, carburador y piezas dañadas.</p></div>
        <div class="card"><h3>Repuestos y Accesorios</h3><p>Venta de cadenas, barras, bujías, filtros y accesorios.</p></div>
        <div class="card"><h3>Servicio a Domicilio</h3><p>Retiro y entrega (área limitada). Cotiza por WhatsApp.</p></div>
      </div>
    </section>

    <!-- Repuestos -->
    <section id="repuestos" style="margin-top:22px">
      <h2>Repuestos disponibles</h2>
      <p style="margin-bottom:12px;color:#374151">Añade al carrito y finaliza por WhatsApp.</p>
      <div class="grid products catalog">
        <div class="card product" data-id="p1" data-name="Cadena 3/8 72E" data-price="120000">
          <h3>Cadena 3/8" 72E</h3>
          <div class="price">Gs. 120.000</div>
          <div class="actions"><input type="number" min="1" value="1"><button class="btn add">Agregar</button></div>
        </div>
        <div class="card product" data-id="p2" data-name="Barra 18 pulgadas" data-price="180000">
          <h3>Barra 18"</h3>
          <div class="price">Gs. 180.000</div>
          <div class="actions"><input type="number" min="1" value="1"><button class="btn add">Agregar</button
