<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>S.I.C.S.S. / SaludSolidaria | Compra, Donativos, Simulación y Tope (MVC)</title>
  <style>
    :root {
      --primary: #0b6e99;
      --primary-dark: #085171;
      --success: #1b8a5a;
      --success-dark: #136742;
      --purple: #6d28d9;
      --warning: #d97706;
      --danger: #dc2626;
      --bg: #f3f6f9;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --border: #e5e7eb;
      --shadow: 0 2px 10px rgba(0, 0, 0, 0.06);
      --radius: 14px;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding-bottom: 92px;
    }

    .ion-header {
      position: sticky;
      top: 0;
      z-index: 30;
      background: var(--primary);
      color: #fff;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.12);
    }

    .ion-header.success-header { background: var(--success); }
    .ion-header.sim-header { background: var(--purple); }

    .ion-toolbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 12px 16px;
      gap: 8px;
      max-width: 980px;
      margin: 0 auto;
    }

    .ion-title {
      font-size: 1.02rem;
      font-weight: 700;
      margin: 0;
    }

    .sub-pill {
      font-size: 0.74rem;
      background: rgba(255, 255, 255, 0.18);
      padding: 4px 9px;
      border-radius: 999px;
      white-space: nowrap;
    }

    .search-bar-wrap, .chips-row {
      background: #fff;
      padding: 8px 16px;
      border-bottom: 1px solid var(--border);
    }

    .search-inner, .chips-inner {
      max-width: 980px;
      margin: 0 auto;
      display: flex;
      gap: 8px;
      overflow-x: auto;
    }

    .search-input {
      width: 100%;
      padding: 10px 14px;
      border-radius: 10px;
      border: 1px solid #d1d5db;
      background: #f9fafb;
      font-size: 0.92rem;
    }

    .chip {
      border: none;
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
      background: #e5e7eb;
      color: #374151;
      white-space: nowrap;
    }

    .chip.active-primary { background: var(--primary); color: #fff; }
    .chip.active-success { background: var(--success); color: #fff; }
    .chip.active-purple { background: var(--purple); color: #fff; }

    .container {
      max-width: 980px;
      margin: 0 auto;
      padding: 14px;
    }

    .card {
      background: var(--card);
      border-radius: var(--radius);
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: var(--shadow);
      border: 1px solid var(--border);
    }

    .donor-box {
      background: #f0fdf4;
      border: 1px solid #bbf7d0;
      border-radius: 10px;
      padding: 10px 12px;
      margin-bottom: 12px;
      font-size: 0.83rem;
      color: #14532d;
    }

    .info-box {
      background: #eff6ff;
      border: 1px solid #bfdbfe;
      border-radius: 10px;
      padding: 12px;
      margin-bottom: 12px;
      font-size: 0.86rem;
      color: #1e3a8a;
      line-height: 1.45;
    }

    .card-header-flex {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 10px;
    }

    .subtitle { font-size: 0.8rem; color: var(--muted); margin-bottom: 4px; }
    .card-title { font-size: 1.05rem; font-weight: 700; margin: 0 0 8px; }
    .desc { margin: 0 0 10px; font-size: 0.9rem; color: #374151; line-height: 1.4; }

    .meta-line {
      font-size: 0.82rem;
      color: var(--muted);
      margin-bottom: 12px;
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
      gap: 10px;
      margin-bottom: 14px;
    }

    .kpi-box {
      background: #f8fafc;
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px;
      text-align: center;
    }

    .kpi-num { font-size: 1.4rem; font-weight: 800; color: var(--primary); }
    .kpi-num.green { color: var(--success); }
    .kpi-num.purple { color: var(--purple); }
    .kpi-label { font-size: 0.78rem; color: var(--muted); margin-top: 2px; font-weight: 600; }

    .badge {
      display: inline-block;
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.74rem;
      font-weight: 700;
      color: #fff;
    }

    .badge-success { background: var(--success); }
    .badge-primary { background: var(--primary); }
    .badge-purple { background: var(--purple); }
    .badge-warning { background: var(--warning); }
    .badge-danger { background: var(--danger); }

    .btn {
      border: none;
      border-radius: 10px;
      padding: 9px 13px;
      font-size: 0.86rem;
      font-weight: 600;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 6px;
      text-decoration: none;
    }

    .btn:disabled { opacity: 0.45; cursor: not-allowed; }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-success { background: var(--success); color: #fff; }
    .btn-purple { background: var(--purple); color: #fff; }
    .btn-outline-primary { background: transparent; color: var(--primary); border: 1.5px solid var(--primary); }
    .btn-outline-success { background: transparent; color: var(--success); border: 1.5px solid var(--success); }
    .btn-outline-muted { background: transparent; color: #4b5563; border: 1px solid #d1d5db; }
    .btn-light-ghost { background: rgba(255, 255, 255, 0.18); color: #fff; padding: 7px 10px; font-size: 0.78rem; }
    .btn-block { width: 100%; }
    .btn-sm { padding: 6px 10px; font-size: 0.78rem; }

    .actions-row { display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 8px; }
    .btn-group { display: flex; gap: 8px; flex-wrap: wrap; }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 10px;
    }

    .form-group { margin-bottom: 12px; }
    .form-group label { display: block; font-size: 0.8rem; font-weight: 600; color: #374151; margin-bottom: 4px; }
    .form-control {
      width: 100%;
      padding: 9px 12px;
      border-radius: 10px;
      border: 1px solid #cbd5e1;
      font-size: 0.9rem;
      background: #fff;
    }

    .cart-item, .list-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 10px;
      padding: 10px 0;
      border-bottom: 1px solid var(--border);
    }

    .cart-item:last-child, .list-row:last-child { border-bottom: none; }
    .qty-box { display: flex; align-items: center; gap: 6px; }

    .summary-row { display: flex; justify-content: space-between; margin-bottom: 6px; font-size: 0.93rem; }
    .summary-total {
      display: flex;
      justify-content: space-between;
      font-size: 1.12rem;
      font-weight: 800;
      padding-top: 10px;
      border-top: 1px solid var(--border);
      margin-top: 8px;
    }

    .progress-bar-wrap {
      width: 100%;
      height: 10px;
      background: #e5e7eb;
      border-radius: 999px;
      overflow: hidden;
      margin-top: 6px;
    }

    .progress-bar-fill {
      height: 100%;
      background: var(--success);
      transition: width 0.25s ease;
    }

    .progress-bar-fill.warn { background: var(--warning); }
    .progress-bar-fill.over { background: var(--danger); }

    canvas {
      width: 100%;
      max-width: 100%;
      height: 240px;
      background: #f9fafb;
      border: 1px solid var(--border);
      border-radius: 12px;
      display: block;
    }

    .ion-tab-bar {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      height: 66px;
      background: #fff;
      border-top: 1px solid var(--border);
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      z-index: 40;
      box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.06);
    }

    .ion-tab-btn {
      background: none;
      border: none;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 2px;
      font-size: 0.68rem;
      font-weight: 600;
      color: var(--muted);
      cursor: pointer;
      position: relative;
      padding: 4px 2px;
    }

    .ion-tab-btn.active { color: var(--primary); }
    .ion-tab-btn.active-sim { color: var(--purple); }

    .tab-badge {
      position: absolute;
      top: 5px;
      right: calc(50% - 18px);
      background: var(--danger);
      color: #fff;
      font-size: 0.66rem;
      font-weight: 700;
      padding: 1px 5px;
      border-radius: 999px;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.48);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
      z-index: 60;
    }

    .modal-backdrop.open { display: flex; }

    .modal-box {
      background: #fff;
      border-radius: var(--radius);
      width: 100%;
      max-width: 560px;
      max-height: 90vh;
      overflow-y: auto;
      padding: 18px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.22);
    }

    .toast {
      position: fixed;
      top: 74px;
      left: 50%;
      transform: translateX(-50%);
      background: #111827;
      color: #fff;
      padding: 10px 16px;
      border-radius: 10px;
      font-size: 0.86rem;
      font-weight: 600;
      z-index: 80;
      display: none;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.25);
      max-width: 92vw;
      text-align: center;
    }

    .toast.show { display: block; }
    .toast.success { background: var(--success-dark); }
    .toast.warning { background: var(--warning); }
    .toast.danger { background: var(--danger); }

    .text-danger { color: var(--danger); font-weight: 700; }
    .text-warning { color: var(--warning); font-weight: 700; }
  </style>
</head>
<body>
  <div id="toast" class="toast"></div>
  <div id="app"></div>

  <!-- Modal Ficha del Proyecto (Nombre, Alcance, Público Objetivo, MVC y Normas ISO) -->
  <div id="modal-proyecto" class="modal-backdrop">
    <div class="modal-box">
      <div class="card-header-flex" style="margin-bottom: 10px;">
        <h3 style="margin: 0;">Ficha Técnica del Proyecto</h3>
        <button class="btn btn-outline-muted btn-sm" onclick="controlador.cerrarModalProyecto()">Cerrar</button>
      </div>

      <div class="info-box">
        <div><strong>Nombre del proyecto:</strong> S.I.C.S.S. — Sistema Integrado de Comercialización, Donativos y Trazabilidad de Insumos de Salud (<em>SaludSolidaria</em>).</div>
        <div style="margin-top:4px;"><strong>Arquitectura y estándares:</strong> Patrón MVC (Modelo-Vista-Controlador), estilo híbrido Ionic, alineado con ISO 42010, ISO 27001, ISO 25010 y ISO 12207.</div>
      </div>

      <h4 style="margin: 10px 0 6px;">Alcance del Sistema</h4>
      <ul style="margin: 0 0 12px; padding-left: 18px; font-size: 0.88rem; line-height: 1.45;">
        <li>Gestión de catálogo de insumos de salud (venta y donativos) con control de lote, stock y bloqueo automático de productos vencidos.</li>
        <li>Carrito y checkout con aportes solidarios, validación de método de pago (tarjeta/PayPal), simulación de error de pago y comprobantes.</li>
        <li>Contacto directo del donante (cédula, teléfono y contacto adicional) y registro de solicitudes de donativos.</li>
        <li>Ingreso y registro de usuarios con clave, rol y tope máximo de gasto/aporte.</li>
        <li>Módulo independiente de simulación de compras/donativos con gráfica en tiempo real y métricas.</li>
        <li><strong>Fuera del alcance:</strong> Citas médicas, recetas o diagnósticos clínicos y cobros bancarios reales en producción.</li>
      </ul>

      <h4 style="margin: 10px 0 6px;">A Quién Va Dirigido</h4>
      <ul style="margin: 0; padding-left: 18px; font-size: 0.88rem; line-height: 1.45;">
        <li><strong>Compradores y ciudadanos:</strong> Adquieren insumos de salud y aportan al fondo solidario respetando su tope.</li>
        <li><strong>Donantes y aliados de salud:</strong> Publican insumos y comparten su contacto para coordinar entregas.</li>
        <li><strong>Solicitantes y centros comunitarios:</strong> Solicitan insumos donados y contactan directamente al donante.</li>
        <li><strong>Administradores / moderadores:</strong> Supervisan inventario, comprobantes y reglas del sistema.</li>
      </ul>
    </div>
  </div>

  <!-- Modal para registrar nuevo producto de salud o donativo con datos del donante -->
  <div id="modal-publicar" class="modal-backdrop">
    <div class="modal-box">
      <div class="card-header-flex" style="margin-bottom: 12px;">
        <h3 style="margin: 0;">Registrar Insumo o Donativo</h3>
        <button class="btn btn-outline-muted btn-sm" onclick="controlador.cerrarModalPublicar()">Cerrar</button>
      </div>
      <form onsubmit="controlador.guardarNuevoProducto(event)">
        <div class="form-group">
          <label>Nombre del producto de salud *</label>
          <input id="pub-nombre" class="form-control" placeholder="Ej. Termómetro infrarrojo" required />
        </div>
        <div class="form-grid">
          <div class="form-group">
            <label>Categoría</label>
            <select id="pub-categoria" class="form-control">
              <option value="Botiquines">Botiquines</option>
              <option value="Diagnóstico">Diagnóstico</option>
              <option value="Higiene y Cuidado">Higiene y Cuidado</option>
              <option value="Suplementos">Suplementos</option>
              <option value="Insumos Médicos">Insumos Médicos</option>
            </select>
          </div>
          <div class="form-group">
            <label>Modalidad</label>
            <select id="pub-modalidad" class="form-control" onchange="controlador.togglePrecioInput()">
              <option value="ambos">Venta y Donativo</option>
              <option value="venta">Solo Venta</option>
              <option value="donativo">Solo Donativo</option>
            </select>
          </div>
        </div>
        <div class="form-grid">
          <div class="form-group" id="grupo-precio">
            <label>Precio unitario (USD)</label>
            <input id="pub-precio" type="number" step="0.01" min="0" value="15.00" class="form-control" />
          </div>
          <div class="form-group">
            <label>Cantidad / Stock *</label>
            <input id="pub-stock" type="number" min="1" value="10" class="form-control" required />
          </div>
        </div>
        <div class="form-grid">
          <div class="form-group">
            <label>Código de lote *</label>
            <input id="pub-lote" value="LOT-SALUD-2026" class="form-control" required />
          </div>
          <div class="form-group">
            <label>Fecha de vencimiento *</label>
            <input id="pub-vencimiento" type="date" class="form-control" required />
          </div>
        </div>

        <hr style="border:none; border-top:1px solid var(--border); margin:12px 0;" />
        <div class="subtitle" style="font-weight:700; color:var(--success); margin-bottom:8px;">
          Datos de contacto del donante / aliado (para que el solicitante lo contacte)
        </div>
        <div class="form-grid">
          <div class="form-group">
            <label>Cédula del donante *</label>
            <input id="pub-cedula" class="form-control" placeholder="Ej. V-24.567.890" required />
          </div>
          <div class="form-group">
            <label>Teléfono del donante *</label>
            <input id="pub-telefono" class="form-control" placeholder="Ej. +58 412-555-0192" required />
          </div>
        </div>
        <div class="form-group">
          <label>Contacto alternativo (WhatsApp / correo / horario)</label>
          <input id="pub-contacto-extra" class="form-control" placeholder="Ej. WhatsApp disponible de 8am a 6pm" />
        </div>

        <div class="form-group">
          <label>Descripción</label>
          <input id="pub-desc" class="form-control" placeholder="Condiciones de uso o entrega" />
        </div>
        <button type="submit" class="btn btn-success btn-block">Guardar y verificar en inventario</button>
      </form>
    </div>
  </div>

  <!-- Modal para que el solicitante solicite un donativo y vea/contacte al donante -->
  <div id="modal-solicitar" class="modal-backdrop">
    <div class="modal-box">
      <div class="card-header-flex" style="margin-bottom: 10px;">
        <h3 style="margin: 0;">Solicitar Donativo y Contactar Donante</h3>
        <button class="btn btn-outline-muted btn-sm" onclick="controlador.cerrarModalSolicitar()">Cerrar</button>
      </div>
      <div id="info-donante-modal" class="donor-box"></div>
      <form onsubmit="controlador.confirmarSolicitudDonativo(event)">
        <div class="form-grid">
          <div class="form-group">
            <label>Tu nombre (solicitante) *</label>
            <input id="sol-nombre" class="form-control" placeholder="Ej. Laura Rodríguez" required />
          </div>
          <div class="form-group">
            <label>Tu cédula *</label>
            <input id="sol-cedula" class="form-control" placeholder="Ej. V-27.123.456" required />
          </div>
        </div>
        <div class="form-grid">
          <div class="form-group">
            <label>Tu teléfono de contacto *</label>
            <input id="sol-telefono" class="form-control" placeholder="Ej. +58 414-000-1122" required />
          </div>
          <div class="form-group">
            <label>Cantidad solicitada *</label>
            <input id="sol-cantidad" type="number" min="1" value="1" class="form-control" required />
          </div>
        </div>
        <div class="form-group">
          <label>Motivo o necesidad de salud *</label>
          <input id="sol-motivo" class="form-control" placeholder="Ej. Atención en casa o centro comunitario" required />
        </div>
        <button type="submit" class="btn btn-success btn-block">Enviar solicitud y habilitar contacto</button>
      </form>
    </div>
  </div>

  <!-- Barra de navegación inferior Ionic (5 pestañas) -->
  <nav class="ion-tab-bar">
    <button id="tab-catalogo" class="ion-tab-btn active" onclick="controlador.cambiarTab('catalogo')">
      <span>🩺</span>
      <span>Catálogo</span>
    </button>
    <button id="tab-donativos" class="ion-tab-btn" onclick="controlador.cambiarTab('donativos')">
      <span>💚</span>
      <span>Donativos</span>
    </button>
    <button id="tab-simulacion" class="ion-tab-btn" onclick="controlador.cambiarTab('simulacion')">
      <span>📊</span>
      <span>Simulación</span>
    </button>
    <button id="tab-carrito" class="ion-tab-btn" onclick="controlador.cambiarTab('carrito')">
      <span>🛒</span>
      <span>Carrito</span>
      <span id="badge-carrito" class="tab-badge" style="display: none;">0</span>
    </button>
    <button id="tab-actividad" class="ion-tab-btn" onclick="controlador.cambiarTab('actividad')">
      <span>👤</span>
      <span>Ingreso/Tope</span>
    </button>
  </nav>

  <script>
    class ModeloSalud {
      static fechaFutura(dias) {
        const d = new Date();
        d.setDate(d.getDate() + dias);
        return d.toISOString().split("T")[0];
      }

      static estaVencido(fechaVencimiento) {
        const hoy = new Date();
        hoy.setHours(0, 0, 0, 0);
        const venc = new Date(fechaVencimiento + "T00:00:00");
        return venc < hoy;
      }

      static diasParaVencer(fechaVencimiento) {
        const hoy = new Date();
        hoy.setHours(0, 0, 0, 0);
        const venc = new Date(fechaVencimiento + "T00:00:00");
        return Math.ceil(
