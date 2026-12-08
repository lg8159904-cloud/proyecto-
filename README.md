!DOCTYPE html>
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
        return Math.ceil((venc.getTime() - hoy.getTime()) / (1000 * 60 * 60 * 24));
      }

      static verificarStock(producto, cantidadSolicitada) {
        if (this.estaVencido(producto.fechaVencimiento)) {
          return {
            ok: false,
            motivo: `El lote ${producto.lote} está vencido (${producto.fechaVencimiento}) y fue bloqueado.`
          };
        }
        if (cantidadSolicitada <= 0) {
          return { ok: false, motivo: "La cantidad debe ser mayor a cero." };
        }
        if (producto.stock < cantidadSolicitada) {
          return {
            ok: false,
            motivo: `Stock insuficiente para ${producto.nombre}. Disponible: ${producto.stock}.`
          };
        }
        return { ok: true };
      }

      static calcularSubtotalItem(item) {
        if (item.modoLinea === "donacion_unidad" && item.producto.esDonativo) {
          return 0;
        }
        return Number((item.producto.precio * item.cantidad).toFixed(2));
      }

      static calcularTotales(carrito, aporteExtra) {
        const subtotalProductos = Number(
          carrito.reduce((acc, item) => acc + this.calcularSubtotalItem(item), 0).toFixed(2)
        );
        const aporte = Math.max(0, Number(aporteExtra || 0));
        const total = Number((subtotalProductos + aporte).toFixed(2));
        return { subtotalProductos, aporte, total };
      }
    }

    class ControladorSalud {
      constructor() {
        this.STORAGE_KEY = "salud_solidaria_html_v4";
        this.tabActual = "catalogo";
        this.filtroModalidad = "todos";
        this.busqueda = "";
        this.beneficiarioSeleccionado = "Ambulatorio Comunitario Los Robles";
        this.modoAuth = "login";
        this.productoSolicitarId = null;

        this.simProductoId = 1;
        this.simCantidad = 2;
        this.simModo = "compra";
        this.simCompradorNombre = "Carlos Pérez";
        this.simRespetarTope = true;

        const guardado = this.cargarEstado();
        this.estado = guardado || this.estadoInicial();
      }

      estadoInicial() {
        const usuarioBase = {
          id: 1,
          nombre: "Valeria Méndez",
          email: "valeria@saludsolidaria.org",
          clave: "1234",
          cedula: "V-24.810.332",
          telefono: "+58 412-555-0192",
          contactoExtra: "WhatsApp disponible de 8:00 am a 5:00 pm",
          tope: 150.0,
          gastoAcumulado: 0.0,
          rol: "usuario"
        };

        return {
          usuario: { ...usuarioBase },
          usuariosRegistrados: [
            { ...usuarioBase },
            {
              id: 2,
              nombre: "Mateo Silva",
              email: "mateo@saludsolidaria.org",
              clave: "abcd",
              cedula: "V-19.442.901",
              telefono: "+58 414-555-0148",
              contactoExtra: "Coordinación clínica / WhatsApp",
              tope: 250.0,
              gastoAcumulado: 0.0,
              rol: "proveedor"
            }
          ],
          productos: [
            {
              id: 1,
              nombre: "Botiquín Comunitario Completo (45 piezas)",
              categoria: "Botiquines",
              descripcion: "Gasas estériles, vendas, antiséptico, guantes y termómetro digital.",
              precio: 24.5,
              stock: 25,
              esDonativo: true,
              modalidad: "ambos",
              lote: "LOT-BOT-2026-A1",
              fechaVencimiento: ModeloSalud.fechaFutura(320),
              proveedorNombre: "BioSalud Aliados",
              donanteCedula: "J-40123987-1",
              donanteTelefono: "+58 412-780-4411",
              donanteContactoExtra: "WhatsApp / Entrega en sede comunitaria",
              emoji: "🩹"
            },
            {
              id: 2,
              nombre: "Tensiómetro Digital de Brazo Clínico",
              categoria: "Diagnóstico",
              descripcion: "Medición precisa de presión arterial y pulso con pantalla LCD.",
              precio: 38.0,
              stock: 18,
              esDonativo: false,
              modalidad: "venta",
              lote: "LOT-TEN-2026-B4",
              fechaVencimiento: ModeloSalud.fechaFutura(600),
              proveedorNombre: "MedEquip Proveedores",
              donanteCedula: "J-30987654-0",
              donanteTelefono: "+58 424-612-8890",
              donanteContactoExtra: "Ventas y soporte técnico",
              emoji: "🩺"
            },
            {
              id: 3,
              nombre: "Kit de Higiene y Prevención Familiar",
              categoria: "Higiene y Cuidado",
              descripcion: "Gel antibacterial, mascarillas quirúrgicas y jabón antiséptico.",
              precio: 9.0,
              stock: 40,
              esDonativo: true,
              modalidad: "ambos",
              lote: "LOT-HIG-2026-C9",
              fechaVencimiento: ModeloSalud.fechaFutura(180),
              proveedorNombre: "Fundación VidaSana",
              donanteCedula: "V-18.902.115",
              donanteTelefono: "+58 416-339-7720",
              donanteContactoExtra: "Disponible vía llamada o WhatsApp",
              emoji: "🧼"
            },
            {
              id: 4,
              nombre: "Sales de Rehidratación Oral (Caja x20)",
              categoria: "Suplementos",
              descripcion: "Fórmula balanceada de electrolitos para prevención comunitaria.",
              precio: 11.2,
              stock: 30,
              esDonativo: true,
              modalidad: "donativo",
              lote: "LOT-SRO-2026-D2",
              fechaVencimiento: ModeloSalud.fechaFutura(30),
              proveedorNombre: "Clínica Solidaria Central",
              donanteCedula: "V-22.309.764",
              donanteTelefono: "+58 412-901-3345",
              donanteContactoExtra: "Entrega directa previa coordinación",
              emoji: "💧"
            }
          ],
          solicitudesDonativos: [],
          carrito: [],
          aporteSolidarioExtra: 0,
          facturas: [],
          simulaciones: [
            {
              id: "SIM-101",
              comprador: "Sofía Rojas",
              productoNombre: "Botiquín Comunitario Completo (45 piezas)",
              cantidad: 2,
              modo: "compra",
              monto: 49.0,
              fecha: new Date().toLocaleTimeString("es-VE")
            },
            {
              id: "SIM-102",
              comprador: "Andrés Torres",
              productoNombre: "Kit de Higiene y Prevención Familiar",
              cantidad: 3,
              modo: "donativo",
              monto: 0,
              fecha: new Date().toLocaleTimeString("es-VE")
            },
            {
              id: "SIM-103",
              comprador: "Elena Castro",
              productoNombre: "Tensiómetro Digital de Brazo Clínico",
              cantidad: 1,
              modo: "compra",
              monto: 38.0,
              fecha: new Date().toLocaleTimeString("es-VE")
            }
          ]
        };
      }

      cargarEstado() {
        try {
          const raw = localStorage.getItem(this.STORAGE_KEY);
          return raw ? JSON.parse(raw) : null;
        } catch {
          return null;
        }
      }

      guardarEstado() {
        try {
          localStorage.setItem(this.STORAGE_KEY, JSON.stringify(this.estado));
        } catch {}
      }

      mostrarToast(mensaje, tipo = "success") {
        const el = document.getElementById("toast");
        el.textContent = mensaje;
        el.className = `toast show ${tipo}`;
        clearTimeout(this._toastTimer);
        this._toastTimer = setTimeout(() => {
          el.className = "toast";
        }, 3000);
      }

      cambiarTab(tab) {
        this.tabActual = tab;
        document.querySelectorAll(".ion-tab-btn").forEach((b) => {
          b.classList.remove("active", "active-sim");
        });
        const activeBtn = document.getElementById(`tab-${tab}`);
        if (activeBtn) {
          activeBtn.classList.add(tab === "simulacion" ? "active-sim" : "active");
        }
        this.render();
      }

      abrirModalProyecto() {
        document.getElementById("modal-proyecto").classList.add("open");
      }

      cerrarModalProyecto() {
        document.getElementById("modal-proyecto").classList.remove("open");
      }

      copiarTexto(texto, etiqueta = "Contacto") {
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(texto).then(
            () => this.mostrarToast(`${etiqueta} copiado al portapapeles.`, "success"),
            () => this.mostrarToast(`${etiqueta}: ${texto}`, "primary")
          );
        } else {
          this.mostrarToast(`${etiqueta}: ${texto}`, "primary");
        }
      }

      registrarUsuario(event) {
        event.preventDefault();
        const nombre = document.getElementById("reg-nombre").value.trim();
        const email = document.getElementById("reg-email").value.trim().toLowerCase();
        const clave = document.getElementById("reg-clave").value;
        const cedula = document.getElementById("reg-cedula").value.trim();
        const telefono = document.getElementById("reg-telefono").value.trim();
        const contactoExtra = document.getElementById("reg-contacto-extra").value.trim();
        const tope = Math.max(1, parseFloat(document.getElementById("reg-tope").value) || 100);
        const rol = document.getElementById("reg-rol").value;

        if (!nombre || !email.includes("@") || clave.length < 3) {
          this.mostrarToast("Completa nombre, correo válido y clave (mín. 3 caracteres).", "danger");
          return;
        }

        const existe = this.estado.usuariosRegistrados.find((u) => u.email === email);
        if (existe) {
          this.mostrarToast("Ese correo ya está registrado. Inicia sesión o usa otro.", "warning");
          return;
        }

        const nuevoUsuario = {
          id: Date.now(),
          nombre,
          email,
          clave,
          cedula: cedula || "No registrada",
          telefono: telefono || "No registrado",
          contactoExtra: contactoExtra || "Contacto directo por plataforma",
          tope,
          gastoAcumulado: 0,
          rol
        };

        this.estado.usuariosRegistrados.push(nuevoUsuario);
        this.estado.usuario = { ...nuevoUsuario };
        this.guardarEstado();
        this.mostrarToast(`Registrado e ingresado como ${nombre} (Tope: $${tope.toFixed(2)}).`, "success");
        this.render();
      }

      iniciarSesion(event) {
        event.preventDefault();
        const email = document.getElementById("log-email").value.trim().toLowerCase();
        const clave = document.getElementById("log-clave").value;

        const encontrado = this.estado.usuariosRegistrados.find(
          (u) => u.email === email && u.clave === clave
        );

        if (!encontrado) {
          this.mostrarToast("Correo o clave incorrectos.", "danger");
          return;
        }

        this.estado.usuario = { ...encontrado };
        this.guardarEstado();
        this.mostrarToast(`Sesión iniciada: ${encontrado.nombre}.`, "success");
        this.render();
      }

      actualizarTopeUsuario(nuevoTope) {
        const topeVal = Math.max(0, parseFloat(nuevoTope) || 0);
        this.estado.usuario.tope = topeVal;
        const idx = this.estado.usuariosRegistrados.findIndex((u) => u.id === this.estado.usuario.id);
        if (idx >= 0) {
          this.estado.usuariosRegistrados[idx].tope = topeVal;
        }
        this.guardarEstado();
        this.mostrarToast(`Tope actualizado a $${topeVal.toFixed(2)}.`, "success");
        this.render();
      }

      sincronizarGastoUsuario(montoSumado) {
        if (montoSumado <= 0) return;
        this.estado.usuario.gastoAcumulado = Number(
          (this.estado.usuario.gastoAcumulado + montoSumado).toFixed(2)
        );
        const idx = this.estado.usuariosRegistrados.findIndex((u) => u.id === this.estado.usuario.id);
        if (idx >= 0) {
          this.estado.usuariosRegistrados[idx].gastoAcumulado = this.estado.usuario.gastoAcumulado;
        }
      }

      abrirModalPublicar(modalidadPorDefecto = "ambos") {
        const vencInput = document.getElementById("pub-vencimiento");
        if (vencInput && !vencInput.value) {
          vencInput.value = ModeloSalud.fechaFutura(180);
        }
        document.getElementById("pub-modalidad").value = modalidadPorDefecto;
        document.getElementById("pub-cedula").value = this.estado.usuario.cedula || "";
        document.getElementById("pub-telefono").value = this.estado.usuario.telefono || "";
        document.getElementById("pub-contacto-extra").value = this.estado.usuario.contactoExtra || "";
        this.togglePrecioInput();
        document.getElementById("modal-publicar").classList.add("open");
      }

      cerrarModalPublicar() {
        document.getElementById("modal-publicar").classList.remove("open");
      }

      togglePrecioInput() {
        const mod = document.getElementById("pub-modalidad").value;
        document.getElementById("grupo-precio").style.display = mod === "donativo" ? "none" : "block";
      }

      guardarNuevoProducto(event) {
        event.preventDefault();
        const nombre = document.getElementById("pub-nombre").value.trim();
        const categoria = document.getElementById("pub-categoria").value;
        const modalidad = document.getElementById("pub-modalidad").value;
        const precio = modalidad === "donativo" ? 0 : parseFloat(document.getElementById("pub-precio").value) || 0;
        const stock = parseInt(document.getElementById("pub-stock").value, 10) || 1;
        const lote = document.getElementById("pub-lote").value.trim().toUpperCase();
        const fechaVencimiento = document.getElementById("pub-vencimiento").value;
        const donanteCedula = document.getElementById("pub-cedula").value.trim();
        const donanteTelefono = document.getElementById("pub-telefono").value.trim();
        const donanteContactoExtra =
          document.getElementById("pub-contacto-extra").value.trim() || "Contacto directo disponible";
        const descripcion =
          document.getElementById("pub-desc").value.trim() ||
          "Insumo de salud verificado para venta o donación solidaria.";

        if (ModeloSalud.estaVencido(fechaVencimiento)) {
          this.mostrarToast("No se permiten insumos de salud vencidos.", "danger");
          return;
        }

        const maxId = this.estado.productos.reduce((m, p) => Math.max(m, p.id), 0);
        this.estado.productos.unshift({
          id: maxId + 1,
          nombre,
          categoria,
          descripcion,
          precio,
          stock,
          esDonativo: modalidad === "donativo" || modalidad === "ambos",
          modalidad,
          lote,
          fechaVencimiento,
          proveedorNombre: this.estado.usuario.nombre,
          donanteCedula,
          donanteTelefono,
          donanteContactoExtra,
          emoji: modalidad === "donativo" ? "💚" : "🏥"
        });

        this.guardarEstado();
        this.cerrarModalPublicar();
        document.getElementById("pub-nombre").value = "";
        document.getElementById("pub-desc").value = "";
        this.mostrarToast(`Insumo "${nombre}" publicado con contacto del donante.`, "success");
        this.render();
      }

      abrirModalSolicitar(productoId) {
        const prod = this.estado.productos.find((p) => p.id === productoId);
        if (!prod) return;

        this.productoSolicitarId = productoId;
        document.getElementById("info-donante-modal").innerHTML = `
          <div><strong>Donante / Aliado:</strong> ${prod.proveedorNombre}</div>
          <div><strong>Cédula:</strong> ${prod.donanteCedula || "No especificada"} · <strong>Teléfono:</strong> ${prod.donanteTelefono || "No especificado"}</div>
          <div><strong>Contacto adicional:</strong> ${prod.donanteContactoExtra || "Coordinación directa"}</div>
          <div style="margin-top:4px;"><strong>Insumo:</strong> ${prod.nombre} (Stock: ${prod.stock})</div>
        `;

        document.getElementById("sol-nombre").value = this.estado.usuario.nombre || "";
        document.getElementById("sol-cedula").value = this.estado.usuario.cedula || "";
        document.getElementById("sol-telefono").value = this.estado.usuario.telefono || "";
        document.getElementById("sol-cantidad").max = String(prod.stock);
        document.getElementById("sol-cantidad").value = "1";
        document.getElementById("sol-motivo").value = "";
        document.getElementById("modal-solicitar").classList.add("open");
      }

      cerrarModalSolicitar() {
        this.productoSolicitarId = null;
        document.getElementById("modal-solicitar").classList.remove("open");
      }

      confirmarSolicitudDonativo(event) {
        event.preventDefault();
        const prod = this.estado.productos.find((p) => p.id === this.productoSolicitarId);
        if (!prod) return;

        const solicitanteNombre = document.getElementById("sol-nombre").value.trim();
        const solicitanteCedula = document.getElementById("sol-cedula").value.trim();
        const solicitanteTelefono = document.getElementById("sol-telefono").value.trim();
        const cantidad = Math.max(1, parseInt(document.getElementById("sol-cantidad").value, 10) || 1);
        const motivo = document.getElementById("sol-motivo").value.trim();

        const check = ModeloSalud.verificarStock(prod, cantidad);
        if (!check.ok) {
          this.mostrarToast(check.motivo, "danger");
          return;
        }

        prod.stock = Math.max(0, prod.stock - cantidad);

        this.estado.solicitudesDonativos.unshift({
          id: "SOL-" + Date.now().toString().slice(-5),
          fecha: new Date().toLocaleString("es-VE"),
          productoNombre: prod.nombre,
          lote: prod.lote,
          cantidad,
          motivo,
          solicitanteNombre,
          solicitanteCedula,
          solicitanteTelefono,
          donanteNombre: prod.proveedorNombre,
          donanteCedula: prod.donanteCedula,
          donanteTelefono: prod.donanteTelefono,
          donanteContactoExtra: prod.donanteContactoExtra,
          estado: "contacto_habilitado"
        });

        this.guardarEstado();
        this.cerrarModalSolicitar();
        this.mostrarToast(
          `Solicitud registrada. Ya puedes contactar a ${prod.proveedorNombre} (${prod.donanteTelefono}).`,
          "success"
        );
        this.render();
      }

      agregarAlCarrito(productoId, modoLinea = "compra", destino = null) {
        const prod = this.estado.productos.find((p) => p.id === productoId);
        if (!prod) return;

        const existente = this.estado.carrito.find(
          (i) => i.producto.id === productoId && i.modoLinea === modoLinea
        );
        const nuevaCant = (existente ? existente.cantidad : 0) + 1;

        const check = ModeloSalud.verificarStock(prod, nuevaCant);
        if (!check.ok) {
          this.mostrarToast(check.motivo, "danger");
          return;
        }

        if (existente) {
          existente.cantidad = nuevaCant;
          if (destino) existente.beneficiarioDestino = destino;
        } else {
          this.estado.carrito.push({
            producto: prod,
            cantidad: 1,
            modoLinea,
            beneficiarioDestino: destino || this.beneficiarioSeleccionado
          });
        }

        this.guardarEstado();
        this.mostrarToast(
          modoLinea === "donacion_unidad"
            ? `Donativo agregado: ${prod.nombre}`
            : `Agregado al carrito: ${prod.nombre}`,
          "success"
        );
        this.render();
      }

      cambiarCantidad(index, delta) {
        const item = this.estado.carrito[index];
        if (!item) return;

        const nuevaCant = item.cantidad + delta;
        if (nuevaCant <= 0) {
          this.estado.carrito.splice(index, 1);
          this.guardarEstado();
          this.render();
          return;
        }

        const check = ModeloSalud.verificarStock(item.producto, nuevaCant);
        if (!check.ok) {
          this.mostrarToast(check.motivo, "danger");
          return;
        }

        item.cantidad = nuevaCant;
        this.guardarEstado();
        this.render();
      }

      sumarAporteFondo() {
        const input = document.getElementById("monto-fondo");
        const valor = parseFloat(input ? input.value : "0");
        if (isNaN(valor) || valor <= 0) {
          this.mostrarToast("Ingresa un monto solidario válido.", "warning");
          return;
        }
        this.estado.aporteSolidarioExtra = Number((this.estado.aporteSolidarioExtra + valor).toFixed(2));
        this.guardarEstado();
        this.mostrarToast(`+$${valor.toFixed(2)} sumados al aporte solidario.`, "success");
        this.render();
      }

      actualizarAporteCarrito(val) {
        this.estado.aporteSolidarioExtra = Math.max(0, parseFloat(val || "0") || 0);
        this.guardarEstado();
        this.render();
      }

      procesarCheckout() {
        const { subtotalProductos, aporte, total } = ModeloSalud.calcularTotales(
          this.estado.carrito,
          this.estado.aporteSolidarioExtra
        );

        if (this.estado.carrito.length === 0 && total <= 0) {
          this.mostrarToast("El carrito está vacío.", "warning");
          return;
        }

        const proyectado = this.estado.usuario.gastoAcumulado + total;
        if (total > 0 && proyectado > this.estado.usuario.tope) {
          this.mostrarToast(
            `Supera tu tope de $${this.estado.usuario.tope.toFixed(2)} (Acumulado: $${this.estado.usuario.gastoAcumulado.toFixed(2)} + $${total.toFixed(2)}). Ajústalo en Ingreso/Tope.`,
            "danger"
          );
          return;
        }

        const metodoEl = document.querySelector('input[name="metodoPago"]:checked');
        const metodoPago = metodoEl ? metodoEl.value : "tarjeta";
        const simularError = metodoPago === "tarjeta" && document.getElementById("simular-error")?.checked;
        const ultimos4 = document.getElementById("tarjeta-4")?.value || "4242";

        const detalles = this.estado.carrito.map((item) => ({
          nombreProducto: item.producto.nombre,
          lote: item.producto.lote,
          cantidad: item.cantidad,
          subtotal: ModeloSalud.calcularSubtotalItem(item),
          modoLinea: item.modoLinea,
          beneficiarioDestino: item.beneficiarioDestino
        }));

        const tieneCompra = detalles.some((d) => d.modoLinea === "compra" && d.subtotal > 0) || aporte > 0;
        const tieneDonativo = detalles.some((d) => d.modoLinea === "donacion_unidad") || aporte > 0;
        const tipoOperacion = tieneCompra && tieneDonativo ? "mixta" : tieneDonativo ? "donativo" : "compra";

        const facturaId = "FAC-" + Date.now().toString().slice(-6);
        const fecha = new Date().toLocaleString("es-VE");

        for (const item of this.estado.carrito) {
          const prodActual = this.estado.productos.find((p) => p.id === item.producto.id);
          const check = ModeloSalud.verificarStock(prodActual, item.cantidad);
          if (!check.ok) {
            this.estado.facturas.unshift({
              id: facturaId,
              fecha,
              comprador: this.estado.usuario.nombre,
              tipoOperacion,
              metodoPago,
              aporteSolidarioExtra: aporte,
              total,
              estado: "error_pago",
              mensajeEstado: check.motivo,
              detalles
            });
            this.guardarEstado();
            this.mostrarToast(check.motivo, "danger");
            this.render();
            return;
          }
        }

        if (simularError) {
          this.estado.facturas.unshift({
            id: facturaId,
            fecha,
            comprador: this.estado.usuario.nombre,
            tipoOperacion,
            metodoPago,
            aporteSolidarioExtra: aporte,
            total,
            estado: "error_pago",
            mensajeEstado: "Error de pago: transacción rechazada en validación de tarjeta.",
            detalles
          });
          this.guardarEstado();
          this.mostrarToast("Pago fallido. Revisa el historial en Ingreso/Tope.", "danger");
          this.render();
          return;
        }

        for (const item of this.estado.carrito) {
          const prodActual = this.estado.productos.find((p) => p.id === item.producto.id);
          if (prodActual) {
            prodActual.stock = Math.max(0, prodActual.stock - item.cantidad);
          }
        }

        this.sincronizarGastoUsuario(total);

        this.estado.facturas.unshift({
          id: facturaId,
          fecha,
          comprador: this.estado.usuario.nombre,
          tipoOperacion,
          metodoPago,
          aporteSolidarioExtra: aporte,
          total,
          estado: "confirmada",
          mensajeEstado:
            metodoPago === "paypal"
              ? "Pago validado vía PayPal y comprobante emitido."
              : `Tarjeta (*${ultimos4}) validada e inventario actualizado.`,
          detalles
        });

        this.estado.carrito = [];
        this.estado.aporteSolidarioExtra = 0;
        this.guardarEstado();
        this.mostrarToast(`Comprobante ${facturaId} confirmado.`, "success");
        this.cambiarTab("simulacion");
      }

      ejecutarSimulacionManual(event) {
        event.preventDefault();
        const prod = this.estado.productos.find((p) => p.id === Number(this.simProductoId)) || this.estado.productos[0];
        const cant = Math.max(1, parseInt(this.simCantidad, 10) || 1);
        const modo = this.simModo;
        const comprador = (this.simCompradorNombre || "Comprador Simulado").trim();

        if (!prod) return;
        if (ModeloSalud.estaVencido(prod.fechaVencimiento)) {
          this.mostrarToast(`Lote ${prod.lote} vencido; no se puede simular.`, "danger");
          return;
        }

        const monto = modo === "donativo" ? 0 : Number((prod.precio * cant).toFixed(2));

        if (this.simRespetarTope && monto > 0) {
          if (this.estado.usuario.gastoAcumulado + monto > this.estado.usuario.tope) {
            this.mostrarToast(
              `Simulación detenida: excede el tope de $${this.estado.usuario.tope.toFixed(2)} del usuario actual.`,
              "warning"
            );
            return;
          }
          this.sincronizarGastoUsuario(monto);
        }

        this.estado.simulaciones.unshift({
          id: "SIM-" + Math.floor(100 + Math.random() * 899),
          comprador,
          productoNombre: prod.nombre,
          cantidad: cant,
          modo,
          monto,
          fecha: new Date().toLocaleTimeString("es-VE")
        });

        this.guardarEstado();
        this.mostrarToast(`Simulación (${modo}) registrada para ${comprador}.`, "success");
        this.render();
      }

      simularLoteInteractivo(cantidadEventos = 5) {
        const nombres = ["Lucía Gómez", "Diego Herrera", "Camila Ortiz", "Sebastián Ruiz", "Natalia Paredes", "Javier León"];
        let agregados = 0;

        for (let i = 0; i < cantidadEventos; i++) {
          const vigentes = this.estado.productos.filter((p) => !ModeloSalud.estaVencido(p.fechaVencimiento));
          if (vigentes.length === 0) break;
          const prod = vigentes[Math.floor(Math.random() * vigentes.length)];
          const cant = Math.floor(Math.random() * 3) + 1;
          const esDon = prod.modalidad === "donativo" ? true : prod.modalidad === "venta" ? false : Math.random() > 0.5;
          const modo = esDon ? "donativo" : "compra";
          const monto = modo === "donativo" ? 0 : Number((prod.precio * cant).toFixed(2));

          if (this.simRespetarTope && monto > 0 && this.estado.usuario.gastoAcumulado + monto > this.estado.usuario.tope) {
            continue;
          }
          if (this.simRespetarTope && monto > 0) {
            this.sincronizarGastoUsuario(monto);
          }

          this.estado.simulaciones.unshift({
            id: "SIM-" + Math.floor(100 + Math.random() * 899),
            comprador: nombres[Math.floor(Math.random() * nombres.length)],
            productoNombre: prod.nombre,
            cantidad: cant,
            modo,
            monto,
            fecha: new Date().toLocaleTimeString("es-VE")
          });
          agregados++;
        }

        this.guardarEstado();
        this.mostrarToast(
          agregados > 0
            ? `Se generaron ${agregados} eventos simulados y se actualizó la gráfica.`
            : "No se añadieron compras por el límite del tope del usuario.",
          agregados > 0 ? "success" : "warning"
        );
        this.render();
      }

      limpiarSimulaciones() {
        this.estado.simulaciones = [];
        this.guardarEstado();
        this.mostrarToast("Listado de simulación limpiado.", "warning");
        this.render();
      }

      obtenerMetricasGlobales() {
        const compradoresSet = new Set();
        this.estado.simulaciones.forEach((s) => {
          if (s.modo === "compra") compradoresSet.add(s.comprador.toLowerCase());
        });
        this.estado.facturas.forEach((f) => {
          if (f.estado === "confirmada" && (f.tipoOperacion === "compra" || f.tipoOperacion === "mixta")) {
            compradoresSet.add((f.comprador || this.estado.usuario.nombre).toLowerCase());
          }
        });

        let unidadesDonadas = 0;
        this.estado.simulaciones.forEach((s) => {
          if (s.modo === "donativo") unidadesDonadas += s.cantidad;
        });
        this.estado.solicitudesDonativos.forEach((sol) => {
          unidadesDonadas += sol.cantidad;
        });
        this.estado.facturas.forEach((f) => {
          if (f.estado === "confirmada") {
            f.detalles.forEach((d) => {
              if (d.modoLinea === "donacion_unidad") unidadesDonadas += d.cantidad;
            });
            if (f.aporteSolidarioExtra > 0) unidadesDonadas += 1;
          }
        });

        const totalInsumosStock = this.estado.productos
          .filter((p) => !ModeloSalud.estaVencido(p.fechaVencimiento))
          .reduce((acc, p) => acc + p.stock, 0);

        const insumosSimulados = this.estado.simulaciones.reduce((acc, s) => acc + s.cantidad, 0);

        return {
          personasCompraron: compradoresSet.size,
          totalDonativos: unidadesDonadas,
          totalInsumosStock,
          insumosSimulados,
          totalSimulaciones: this.estado.simulaciones.length
        };
      }

      dibujarGrafica() {
        const canvas = document.getElementById("grafica-metricas");
        if (!canvas) return;
        const ctx = canvas.getContext("2d");
        const dpr = window.devicePixelRatio || 1;
        const rect = canvas.getBoundingClientRect();
        canvas.width = rect.width * dpr;
        canvas.height = rect.height * dpr;
        ctx.scale(dpr, dpr);

        const m = this.obtenerMetricasGlobales();
        const barras = [
          { etiqueta: "Compradores", valor: m.personasCompraron, color: "#0b6e99" },
          { etiqueta: "Donativos", valor: m.totalDonativos, color: "#1b8a5a" },
          { etiqueta: "Insumos (Stock)", valor: m.totalInsumosStock, color: "#6d28d9" },
          { etiqueta: "Simulaciones", valor: m.totalSimulaciones, color: "#d97706" }
        ];

        const w = rect.width;
        const h = rect.height;
        ctx.clearRect(0, 0, w, h);

        const maxVal = Math.max(5, ...barras.map((b) => b.valor));
        const paddingTop = 28;
        const paddingBottom = 38;
        const chartH = h - paddingTop - paddingBottom;
        const slotW = w / barras.length;
        const barW = Math.min(64, slotW * 0.46);

        ctx.strokeStyle = "#cbd5e1";
        ctx.lineWidth = 1.5;
        ctx.beginPath();
        ctx.moveTo(16, h - paddingBottom);
        ctx.lineTo(w - 16, h - paddingBottom);
        ctx.stroke();

        barras.forEach((b, idx) => {
          const barH = (b.valor / maxVal) * (chartH - 12);
          const x = idx * slotW + (slotW - barW) / 2;
          const y = h - paddingBottom - barH;

          ctx.fillStyle = b.color;
          ctx.beginPath();
          ctx.roundRect(x, y, barW, Math.max(4, barH), [8, 8, 0, 0]);
          ctx.fill();

          ctx.fillStyle = "#111827";
          ctx.font = "bold 13px sans-serif";
          ctx.textAlign = "center";
          ctx.fillText(String(b.valor), x + barW / 2, y - 7);

          ctx.fillStyle = "#4b5563";
          ctx.font = "600 11px sans-serif";
          ctx.fillText(b.etiqueta, x + barW / 2, h - 16);
        });
      }

      marcarEntregado(facturaId) {
        const fac = this.estado.facturas.find((f) => f.id === facturaId);
        if (!fac) return;
        fac.estado = "entregada";
        fac.mensajeEstado = "Donativo/pedido entregado y verificado en destino.";
        this.guardarEstado();
        this.mostrarToast(`${facturaId} marcado como entregado.`, "success");
        this.render();
      }

      restaurarDemo() {
        localStorage.removeItem(this.STORAGE_KEY);
        this.estado = this.estadoInicial();
        this.guardarEstado();
        this.mostrarToast("Datos iniciales restaurados.", "warning");
        this.render();
      }

      render() {
        const badge = document.getElementById("badge-carrito");
        const totalItems = this.estado.carrito.reduce((s, i) => s + i.cantidad, 0);
        if (badge) {
          badge.textContent = totalItems;
          badge.style.display = totalItems > 0 ? "inline-block" : "none";
        }

        const app = document.getElementById("app");
        if (this.tabActual === "catalogo") app.innerHTML = this.vistaCatalogo();
        else if (this.tabActual === "donativos") app.innerHTML = this.vistaDonativos();
        else if (this.tabActual === "simulacion") {
          app.innerHTML = this.vistaSimulacion();
          requestAnimationFrame(() => this.dibujarGrafica());
        } else if (this.tabActual === "carrito") app.innerHTML = this.vistaCarrito();
        else app.innerHTML = this.vistaActividad();
      }

      barraUsuarioTopeHtml() {
        const u = this.estado.usuario;
        const pct = u.tope > 0 ? Math.min(100, (u.gastoAcumulado / u.tope) * 100) : 0;
        const cls = pct >= 100 ? "over" : pct >= 75 ? "warn" : "";
        return `
          <div class="card" style="padding:12px 14px;">
            <div class="actions-row">
              <div>
                <strong>👤 ${u.nombre}</strong> <span class="badge badge-primary">${u.rol}</span>
                <div class="subtitle" style="margin-top:2px;">
                  Cédula: <strong>${u.cedula || "—"}</strong> · Tel: <strong>${u.telefono || "—"}</strong><br/>
                  Tope: <strong>$${u.tope.toFixed(2)}</strong> · Usado: <strong>$${u.gastoAcumulado.toFixed(2)}</strong> · Disponible: <strong>$${Math.max(0, u.tope - u.gastoAcumulado).toFixed(2)}</strong>
                </div>
              </div>
              <button class="btn btn-outline-primary btn-sm" onclick="controlador.cambiarTab('actividad')">Ingreso / Tope</button>
            </div>
            <div class="progress-bar-wrap">
              <div class="progress-bar-fill ${cls}" style="width:${pct}%"></div>
            </div>
          </div>
        `;
      }

      contactoDonanteHtml(prod) {
        const telLimpio = (prod.donanteTelefono || "").replace(/[^0-9+]/g, "");
        const resumenCopia = `Donante: ${prod.proveedorNombre} | Cédula: ${prod.donanteCedula || "N/A"} | Tel: ${prod.donanteTelefono || "N/A"} | Extra: ${prod.donanteContactoExtra || ""}`;
        return `
          <div class="donor-box">
            <div class="actions-row">
              <div>
                <strong>Contacto del donante:</strong> ${prod.proveedorNombre}<br/>
                Cédula: <strong>${prod.donanteCedula || "No registrada"}</strong> · Teléfono: <strong>${prod.donanteTelefono || "No registrado"}</strong><br/>
                <span class="subtitle" style="color:#166534; margin:0;">${prod.donanteContactoExtra || "Disponible para contacto directo"}</span>
              </div>
              <div class="btn-group">
                ${
                  telLimpio
                    ? `<a class="btn btn-outline-success btn-sm" href="tel:${telLimpio}">📞 Llamar</a>`
                    : ""
                }
                <button class="btn btn-outline-success btn-sm" onclick="controlador.copiarTexto('${resumenCopia.replace(/'/g, "\\'")}', 'Contacto del donante')">📋 Copiar</button>
              </div>
            </div>
          </div>
        `;
      }

      vistaCatalogo() {
        const filtrados = this.estado.productos.filter((p) => {
          const texto = this.busqueda.toLowerCase();
          const matchTexto =
            p.nombre.toLowerCase().includes(texto) ||
            p.categoria.toLowerCase().includes(texto) ||
            p.lote.toLowerCase().includes(texto) ||
            p.proveedorNombre.toLowerCase().includes(texto);
          if (!matchTexto) return false;
          if (this.filtroModalidad === "venta") return p.modalidad === "venta" || p.modalidad === "ambos";
          if (this.filtroModalidad === "donativo") return p.esDonativo || p.modalidad === "donativo";
          return true;
        });

        const cardsHtml = filtrados
          .map((p) => {
            const vencido = ModeloSalud.estaVencido(p.fechaVencimiento);
            const dias = ModeloSalud.diasParaVencer(p.fechaVencimiento);
            const bloqueado = vencido || p.stock <= 0;

            return `
              <div class="card">
                <div class="card-header-flex">
                  <div>
                    <div class="subtitle">${p.emoji} ${p.categoria} · Lote: <strong>${p.lote}</strong></div>
                    <h3 class="card-title">${p.nombre}</h3>
                  </div>
                  <span class="badge ${vencido ? "badge-danger" : p.stock > 0 ? "badge-success" : "badge-warning"}">
                    ${vencido ? "Vencido" : `Stock: ${p.stock}`}
                  </span>
                </div>
                <p class="desc">${p.descripcion}</p>
                <div class="meta-line">
                  <span class="${vencido ? "text-danger" : dias <= 45 ? "text-warning" : ""}">
                    Vence: ${p.fechaVencimiento} (${vencido ? "Bloqueado" : `${dias} días`})
                  </span>
                  <span>·</span>
                  <span>Aliado/Donante: ${p.proveedorNombre}</span>
                </div>

                ${p.esDonativo ? this.contactoDonanteHtml(p) : ""}

                <div class="actions-row">
                  <div>
                    ${
                      p.modalidad !== "donativo"
                        ? `<strong style="font-size:1.1rem;">$${p.precio.toFixed(2)}</strong>`
                        : `<span class="badge badge-success">Solo Donativo</span>`
                    }
                  </div>
                  <div class="btn-group">
                    ${
                      p.modalidad !== "donativo"
                        ? `<button class="btn btn-primary btn-sm" ${bloqueado ? "disabled" : ""} onclick="controlador.agregarAlCarrito(${p.id}, 'compra')">🛒 Comprar</button>`
                        : ""
                    }
                    ${
                      p.esDonativo
                        ? `<button class="btn btn-success btn-sm" ${bloqueado ? "disabled" : ""} onclick="controlador.abrirModalSolicitar(${p.id})">🤝 Solicitar / Contactar</button>`
                        : ""
                    }
                  </div>
                </div>
              </div>
            `;
          })
          .join("");

        return `
          <header class="ion-header">
            <div class="ion-toolbar">
              <h1 class="ion-title">S.I.C.S.S. / SaludSolidaria</h1>
              <div class="btn-group">
                <button class="btn btn-light-ghost" onclick="controlador.abrirModalProyecto()">📘 Alcance</button>
                <button class="btn btn-light-ghost" onclick="controlador.abrirModalPublicar('ambos')">+ Publicar</button>
              </div>
            </div>
            <div class="search-bar-wrap">
              <div class="search-inner">
                <input
                  class="search-input"
                  placeholder="Buscar producto, donante, categoría o lote..."
                  value="${this.busqueda}"
                  oninput="controlador.busqueda = this.value; controlador.render()"
                />
              </div>
            </div>
            <div class="chips-row">
              <div class="chips-inner">
                <button class="chip ${this.filtroModalidad === "todos" ? "active-primary" : ""}" onclick="controlador.filtroModalidad='todos'; controlador.render()">Todos (${this.estado.productos.length})</button>
                <button class="chip ${this.filtroModalidad === "venta" ? "active-primary" : ""}" onclick="controlador.filtroModalidad='venta'; controlador.render()">En venta</button>
                <button class="chip ${this.filtroModalidad === "donativo" ? "active-success" : ""}" onclick="controlador.filtroModalidad='donativo'; controlador.render()">Donativos</button>
              </div>
            </div>
          </header>
          <main class="container">
            ${this.barraUsuarioTopeHtml()}
            ${cardsHtml || `<div class="card"><p class="desc">No se encontraron productos con ese filtro.</p></div>`}
          </main>
        `;
      }

      vistaDonativos() {
        const donables = this.estado.productos.filter((p) => p.esDonativo);

        return `
          <header class="ion-header success-header">
            <div class="ion-toolbar">
              <h1 class="ion-title">Red de Donativos y Contacto Directo</h1>
              <button class="btn btn-light-ghost" onclick="controlador.abrirModalPublicar('donativo')">+ Donar Insumo</button>
            </div>
          </header>
          <main class="container">
            <div class="card">
              <h3 class="card-title">Destino y Fondo Solidario</h3>
              <div class="form-group">
                <label>Centro o beneficiario receptor</label>
                <select class="form-control" onchange="controlador.beneficiarioSeleccionado = this.value">
                  <option value="Ambulatorio Comunitario Los Robles" ${this.beneficiarioSeleccionado === "Ambulatorio Comunitario Los Robles" ? "selected" : ""}>Ambulatorio Comunitario Los Robles</option>
                  <option value="Refugio Infantil Esperanza" ${this.beneficiarioSeleccionado === "Refugio Infantil Esperanza" ? "selected" : ""}>Refugio Infantil Esperanza</option>
                  <option value="Brigada Médica Rural" ${this.beneficiarioSeleccionado === "Brigada Médica Rural" ? "selected" : ""}>Brigada Médica Rural</option>
                </select>
              </div>
              <div class="btn-group">
                <input id="monto-fondo" type="number" min="1" value="5" class="form-control" style="max-width:130px;" />
                <button class="btn btn-success" onclick="controlador.sumarAporteFondo()">Sumar aporte al fondo</button>
              </div>
              ${
                this.estado.aporteSolidarioExtra > 0
                  ? `<p style="margin-top:10px; margin-bottom:0;"><span class="badge badge-success">Aporte activo: $${this.estado.aporteSolidarioExtra.toFixed(2)}</span></p>`
                  : ""
              }
            </div>

            ${donables
              .map((p) => {
                const vencido = ModeloSalud.estaVencido(p.fechaVencimiento);
                const bloqueado = vencido || p.stock <= 0;
                return `
                  <div class="card">
                    <div class="card-header-flex">
                      <h3 class="card-title">${p.emoji} ${p.nombre}</h3>
                      <span class="badge ${vencido ? "badge-danger" : "badge-success"}">
                        ${vencido ? "Vencido" : `Stock: ${p.stock}`}
                      </span>
                    </div>
                    <p class="desc">${p.descripcion}</p>
                    <div class="meta-line">
                      <span>Lote: <strong>${p.lote}</strong></span>
                      <span>·</span>
                      <span>Vence: <strong>${p.fechaVencimiento}</strong></span>
                    </div>
                    ${this.contactoDonanteHtml(p)}
                    <div class="btn-group">
                      <button
                        class="btn btn-success"
                        style="flex:1;"
                        ${bloqueado ? "disabled" : ""}
                        onclick="controlador.abrirModalSolicitar(${p.id})"
                      >
                        ${vencido ? "Lote vencido (bloqueado)" : "🤝 Solicitar este donativo y ver contacto"}
                      </button>
                      <button
                        class="btn btn-outline-success"
                        ${bloqueado ? "disabled" : ""}
                        onclick="controlador.agregarAlCarrito(${p.id}, 'donacion_unidad', controlador.beneficiarioSeleccionado)"
                      >
                        + Bolsa
                      </button>
                    </div>
                  </div>
                `;
              })
              .join("")}

            <div class="card">
              <h3 class="card-title">Solicitudes de Donativos y Contactos Habilitados (${this.estado.solicitudesDonativos.length})</h3>
              ${
                this.estado.solicitudesDonativos.length === 0
                  ? `<p class="desc">Aún no se han realizado solicitudes de donativos.</p>`
                  : this.estado.solicitudesDonativos
                      .map(
                        (s) => `
                    <div class="list-row">
                      <div>
                        <strong>${s.id}</strong> · <span class="subtitle">${s.fecha}</span>
                        <div style="font-size:0.9rem;"><strong>${s.cantidad}x ${s.productoNombre}</strong></div>
                        <div class="subtitle">Solicitante: ${s.solicitanteNombre} (${s.solicitanteCedula} · ${s.solicitanteTelefono}) — Motivo: ${s.motivo}</div>
                        <div style="font-size:0.84rem; color:#166534; margin-top:3px;">
                          Donante: <strong>${s.donanteNombre}</strong> · Cédula: <strong>${s.donanteCedula || "—"}</strong> · Tel: <strong>${s.donanteTelefono || "—"}</strong> (${s.donanteContactoExtra || ""})
                        </div>
                      </div>
                      <span class="badge badge-success">Contactable</span>
                    </div>
                  `
                      )
                      .join("")
              }
            </div>
          </main>
        `;
      }

      vistaSimulacion() {
        const m = this.obtenerMetricasGlobales();

        return `
          <header class="ion-header sim-header">
            <div class="ion-toolbar">
              <h1 class="ion-title">Simulación de Compra y Gráfica</h1>
              <span class="sub-pill">Módulo Interactivo</span>
            </div>
          </header>
          <main class="container">
            <div class="kpi-grid">
              <div class="kpi-box">
                <div class="kpi-num">${m.personasCompraron}</div>
                <div class="kpi-label">Personas que compraron</div>
              </div>
              <div class="kpi-box">
                <div class="kpi-num green">${m.totalDonativos}</div>
                <div class="kpi-label">Donativos registrados</div>
              </div>
              <div class="kpi-box">
                <div class="kpi-num purple">${m.totalInsumosStock}</div>
                <div class="kpi-label">Insumos en stock</div>
              </div>
              <div class="kpi-box">
                <div class="kpi-num" style="color:var(--warning);">${m.insumosSimulados}</div>
                <div class="kpi-label">Insumos simulados</div>
              </div>
            </div>

            <div class="card">
              <div class="card-header-flex">
                <h3 class="card-title">Gráfica de Compradores, Donativos e Insumos</h3>
                <button class="btn btn-outline-muted btn-sm" onclick="controlador.dibujarGrafica()">Refrescar</button>
              </div>
              <canvas id="grafica-metricas"></canvas>
            </div>

            <div class="card">
              <h3 class="card-title">Simulador Interactivo de Compra / Donativo</h3>
              <form onsubmit="controlador.ejecutarSimulacionManual(event)">
                <div class="form-grid">
                  <div class="form-group">
                    <label>Nombre del comprador / participante</label>
                    <input
                      class="form-control"
                      value="${this.simCompradorNombre}"
                      oninput="controlador.simCompradorNombre = this.value"
                      required
                    />
                  </div>
                  <div class="form-group">
                    <label>Insumo de salud</label>
                    <select class="form-control" onchange="controlador.simProductoId = Number(this.value)">
                      ${this.estado.productos
                        .map(
                          (p) =>
                            `<option value="${p.id}" ${Number(this.simProductoId) === p.id ? "selected" : ""}>${p.nombre} ($${p.precio.toFixed(2)})</option>`
                        )
                        .join("")}
                    </select>
                  </div>
                  <div class="form-group">
                    <label>Cantidad de insumos</label>
                    <input
                      type="number"
                      min="1"
                      class="form-control"
                      value="${this.simCantidad}"
                      oninput="controlador.simCantidad = Number(this.value)"
                    />
                  </div>
                  <div class="form-group">
                    <label>Tipo de operación</label>
                    <select class="form-control" onchange="controlador.simModo = this.value">
                      <option value="compra" ${this.simModo === "compra" ? "selected" : ""}>Simular Compra</option>
                      <option value="donativo" ${this.simModo === "donativo" ? "selected" : ""}>Simular Donativo</option>
                    </select>
                  </div>
                </div>

                <div class="form-group">
                  <label>
                    <input
                      type="checkbox"
                      ${this.simRespetarTope ? "checked" : ""}
                      onchange="controlador.simRespetarTope = this.checked"
                    />
                    Validar contra el tope ($${this.estado.usuario.tope.toFixed(2)}) del usuario ingresado
                  </label>
                </div>

                <div class="btn-group">
                  <button type="submit" class="btn btn-purple">▶ Ejecutar Simulación</button>
                  <button type="button" class="btn btn-success" onclick="controlador.simularLoteInteractivo(5)">⚡ Simular 5 eventos rápidos</button>
                  <button type="button" class="btn btn-outline-muted" onclick="controlador.limpiarSimulaciones()">Limpiar listado</button>
                </div>
              </form>
            </div>

            <div class="card">
              <h3 class="card-title">Listado de Simulaciones (${this.estado.simulaciones.length})</h3>
              ${
                this.estado.simulaciones.length === 0
                  ? `<p class="desc">No hay simulaciones en el listado. Usa los botones de arriba para probar.</p>`
                  : this.estado.simulaciones
                      .map(
                        (s) => `
                    <div class="list-row">
                      <div>
                        <strong>${s.comprador}</strong> · <span class="subtitle">${s.id} (${s.fecha})</span>
                        <div style="font-size:0.88rem;">${s.cantidad}x ${s.productoNombre}</div>
                      </div>
                      <div style="text-align:right;">
                        <span class="badge ${s.modo === "donativo" ? "badge-success" : "badge-primary"}">
                          ${s.modo.toUpperCase()}
                        </span>
                        <div style="font-weight:700; font-size:0.88rem; margin-top:3px;">
                          ${s.modo === "donativo" ? "Donativo" : `$${s.monto.toFixed(2)}`}
                        </div>
                      </div>
                    </div>
                  `
                      )
                      .join("")
              }
            </div>
          </main>
        `;
      }

      vistaCarrito() {
        const { subtotalProductos, aporte, total } = ModeloSalud.calcularTotales(
          this.estado.carrito,
          this.estado.aporteSolidarioExtra
        );

        return `
          <header class="ion-header">
            <div class="ion-toolbar">
              <h1 class="ion-title">Carrito y Checkout Solidario</h1>
            </div>
          </header>
          <main class="container">
            ${this.barraUsuarioTopeHtml()}
            <div class="card">
              <h3 class="card-title">Ítems seleccionados</h3>
              ${
                this.estado.carrito.length === 0
                  ? `<p class="desc">No hay productos ni donativos agregados todavía.</p>`
                  : this.estado.carrito
                      .map((item, idx) => {
                        const sub = ModeloSalud.calcularSubtotalItem(item);
                        return `
                          <div class="cart-item">
                            <div>
                              <strong>${item.producto.emoji} ${item.producto.nombre}</strong>
                              <div class="subtitle">
                                <span class="badge ${item.modoLinea === "donacion_unidad" ? "badge-success" : "badge-primary"}">
                                  ${item.modoLinea === "donacion_unidad" ? "Donativo" : "Compra"}
                                </span>
                                · Lote ${item.producto.lote}
                              </div>
                              ${
                                item.modoLinea === "donacion_unidad"
                                  ? `<div class="subtitle">Destino: ${item.beneficiarioDestino}</div>`
                                  : ""
                              }
                              <div><strong>Subtotal: $${sub.toFixed(2)}</strong></div>
                            </div>
                            <div class="qty-box">
                              <button class="btn btn-outline-muted btn-sm" onclick="controlador.cambiarCantidad(${idx}, -1)">-</button>
                              <strong>${item.cantidad}</strong>
                              <button class="btn btn-outline-muted btn-sm" onclick="controlador.cambiarCantidad(${idx}, 1)">+</button>
                            </div>
                          </div>
                        `;
                      })
                      .join("")
              }

              <div class="form-group" style="margin-top:12px;">
                <label>Aporte solidario extra (USD)</label>
                <input
                  type="number"
                  min="0"
                  step="1"
                  class="form-control"
                  value="${this.estado.aporteSolidarioExtra}"
                  onchange="controlador.actualizarAporteCarrito(this.value)"
                />
              </div>
            </div>

            <div class="card">
              <h3 class="card-title">Método de Pago y Validación de Tope</h3>
              <div class="form-group">
                <label><input type="radio" name="metodoPago" value="tarjeta" checked onchange="controlador.render()" /> Tarjeta de Crédito / Débito</label>
                <label><input type="radio" name="metodoPago" value="paypal" onchange="controlador.render()" /> Redirigir a PayPal</label>
              </div>

              <div class="form-group">
                <label>Últimos 4 dígitos de tarjeta</label>
                <input id="tarjeta-4" maxlength="4" value="4242" class="form-control" />
              </div>

              <div class="form-group">
                <label>
                  <input id="simular-error" type="checkbox" />
                  Simular error de pago (para probar rama de fallo del diagrama)
                </label>
              </div>

              <div class="summary-row">
                <span>Subtotal productos:</span>
                <strong>$${subtotalProductos.toFixed(2)}</strong>
              </div>
              <div class="summary-row">
                <span>Aporte solidario:</span>
                <strong>$${aporte.toFixed(2)}</strong>
              </div>
              <div class="summary-total">
                <span>Total:</span>
                <span>$${total.toFixed(2)}</span>
              </div>

              <button class="btn btn-primary btn-block" style="margin-top:14px;" onclick="controlador.procesarCheckout()">
                ✅ Validar Tope y Confirmar Pedido
              </button>
            </div>
          </main>
        `;
      }

      vistaActividad() {
        const u = this.estado.usuario;

        return `
          <header class="ion-header">
            <div class="ion-toolbar">
              <h1 class="ion-title">Ingreso, Registro y Tope de Usuario</h1>
              <button class="btn btn-light-ghost" onclick="controlador.restaurarDemo()">Restaurar</button>
            </div>
          </header>
          <main class="container">
            <div class="card">
              <div class="btn-group" style="margin-bottom:14px;">
                <button class="chip ${this.modoAuth === "login" ? "active-primary" : ""}" onclick="controlador.modoAuth='login'; controlador.render()">Iniciar Sesión</button>
                <button class="chip ${this.modoAuth === "registro" ? "active-success" : ""}" onclick="controlador.modoAuth='registro'; controlador.render()">Registrarse con Clave y Tope</button>
              </div>

              ${
                this.modoAuth === "login"
                  ? `
                <h3 class="card-title">Ingreso de Usuario</h3>
                <form onsubmit="controlador.iniciarSesion(event)">
                  <div class="form-grid">
                    <div class="form-group">
                      <label>Correo electrónico</label>
                      <input id="log-email" type="email" class="form-control" value="${u.email}" required />
                    </div>
                    <div class="form-group">
                      <label>Clave</label>
                      <input id="log-clave" type="password" class="form-control" placeholder="Ej. 1234" required />
                    </div>
                  </div>
                  <button type="submit" class="btn btn-primary">Ingresar</button>
                </form>
              `
                  : `
                <h3 class="card-title">Registro de Nuevo Usuario (Clave + Tope + Contacto)</h3>
                <form onsubmit="controlador.registrarUsuario(event)">
                  <div class="form-grid">
                    <div class="form-group">
                      <label>Nombre completo *</label>
                      <input id="reg-nombre" class="form-control" placeholder="Ej. Sofía Mendoza" required />
                    </div>
                    <div class="form-group">
                      <label>Correo electrónico *</label>
                      <input id="reg-email" type="email" class="form-control" placeholder="sofia@salud.org" required />
                    </div>
                    <div class="form-group">
                      <label>Clave de acceso *</label>
                      <input id="reg-clave" type="password" class="form-control" placeholder="Mínimo 3 caracteres" required />
                    </div>
                    <div class="form-group">
                      <label>Cédula</label>
                      <input id="reg-cedula" class="form-control" placeholder="Ej. V-25.111.222" />
                    </div>
                    <div class="form-group">
                      <label>Teléfono / WhatsApp</label>
                      <input id="reg-telefono" class="form-control" placeholder="Ej. +58 412-555-9988" />
                    </div>
                    <div class="form-group">
                      <label>Contacto adicional</label>
                      <input id="reg-contacto-extra" class="form-control" placeholder="Ej. Disponible tardes" />
                    </div>
                    <div class="form-group">
                      <label>Tope máximo de compra/aporte (USD) *</label>
                      <input id="reg-tope" type="number" min="1" step="0.01" class="form-control" value="120" required />
                    </div>
                    <div class="form-group">
                      <label>Rol</label>
                      <select id="reg-rol" class="form-control">
                        <option value="usuario">Usuario / Donante</option>
                        <option value="proveedor">Proveedor / Aliado</option>
                        <option value="administrador">Administrador</option>
                      </select>
                    </div>
                  </div>
                  <button type="submit" class="btn btn-success">Registrar e Ingresar</button>
                </form>
              `
              }
            </div>

            <div class="card">
              <h3 class="card-title">Sesión Activa, Contacto y Ajuste de Tope</h3>
              <p class="desc">
                Usuario: <strong>${u.nombre}</strong> (${u.email}) · Rol: <strong>${u.rol}</strong><br/>
                Cédula: <strong>${u.cedula || "—"}</strong> · Teléfono: <strong>${u.telefono || "—"}</strong> · Extra: <strong>${u.contactoExtra || "—"}</strong><br/>
                Gasto acumulado: <strong>$${u.gastoAcumulado.toFixed(2)}</strong> / Tope actual: <strong>$${u.tope.toFixed(2)}</strong>
              </p>
              <div class="btn-group">
                <input id="ajuste-tope" type="number" min="0" step="1" class="form-control" style="max-width:150px;" value="${u.tope}" />
                <button class="btn btn-outline-primary" onclick="controlador.actualizarTopeUsuario(document.getElementById('ajuste-tope').value)">Actualizar Tope</button>
              </div>
              <div class="subtitle" style="margin-top:10px;">
                Cuentas demo: <code>valeria@saludsolidaria.org</code> (clave: <code>1234</code>) o <code>mateo@saludsolidaria.org</code> (clave: <code>abcd</code>).
              </div>
            </div>

            <h3 style="margin: 14px 4px 10px;">Historial de Facturas y Donativos (${this.estado.facturas.length})</h3>
            ${
              this.estado.facturas.length === 0
                ? `<div class="card"><p class="desc">Aún no hay compras o donativos confirmados en el historial.</p></div>`
                : this.estado.facturas
                    .map(
                      (f) => `
                  <div class="card">
                    <div class="card-header-flex">
                      <div>
                        <div class="subtitle">${f.fecha} · ${f.tipoOperacion.toUpperCase()} · ${f.comprador || ""}</div>
                        <h3 class="card-title">${f.id}</h3>
                      </div>
                      <span class="badge ${
                        f.estado === "error_pago"
                          ? "badge-danger"
                          : f.estado === "entregada"
                          ? "badge-success"
                          : "badge-primary"
                      }">${f.estado}</span>
                    </div>
                    <p class="desc">${f.mensajeEstado}</p>
                    <ul style="margin: 8px 0 12px; padding-left: 18px; font-size: 0.88rem;">
                      ${f.detalles
                        .map(
                          (d) => `
                        <li>
                          ${d.cantidad}x ${d.nombreProducto} (Lote ${d.lote}) —
                          <strong>${d.modoLinea === "donacion_unidad" ? "DONATIVO" : `$${d.subtotal.toFixed(2)}`}</strong>
                          ${d.beneficiarioDestino ? ` → ${d.beneficiarioDestino}` : ""}
                        </li>
                      `
                        )
                        .join("")}
                    </ul>
                    <div class="actions-row">
                      <strong>Total: $${f.total.toFixed(2)}</strong>
                      ${
                        f.estado !== "error_pago" && f.estado !== "entregada"
                          ? `<button class="btn btn-outline-success btn-sm" onclick="controlador.marcarEntregado('${f.id}')">Marcar entregado</button>`
                          : ""
                      }
                    </div>
                  </div>
                `
                    )
                    .join("")
            }
          </main>
        `;
      }
    }

    const controlador = new ControladorSalud();
    controlador.render();
    window.addEventListener("resize", () => {
      if (controlador.tabActual === "simulacion") controlador.dibujarGrafica();
    });
  </script>
</body>
</html>
