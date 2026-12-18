# Monitor Antifraude BPM — Caso Banco Pichincha (Demo)

Aplicación web **SPA (Single Page Application)** desarrollada en **HTML, CSS y JavaScript modular** sin backend ni paso de compilación requerido. Lista para ejecutarse localmente o publicarse directamente en **GitHub Pages** o **Netlify**.

> **Aviso académico:** Este es un prototipo demostrativo con **datos 100% ficticios**, **simulación de roles** (no es autenticación productiva) y **persistencia local en `localStorage`**. No ingrese credenciales, tarjetas ni datos personales reales. No posee relación oficial con Banco Pichincha.

---

## Características principales

### 1. Roles simulados con bloqueo real de acciones
El selector superior permite cambiar el perfil activo. Las acciones fuera de permiso se deshabilitan en la interfaz con un mensaje claro **y** se bloquean en el motor de reglas (`js/rules.js`):

1. **Cliente / Canal Digital**: registra transacciones, corrige envíos devueltos y consulta estado/bitácora.
2. **Sistema de Monitoreo**: ejecuta evaluación automática/simulada de riesgo (RN02/RN03) y devuelve a corrección (RN07).
3. **Analista de Prevención de Fraude**: revisa alertas (RN04), descarta falsos positivos con justificación obligatoria (RN05) o escala a Seguridad Bancaria (RN06).
4. **Área de Seguridad Bancaria**: aplica bloqueo preventivo, registra validación de identidad, levanta bloqueo o remite a Atención al Cliente.
5. **Atención al Cliente**: registra contacto, gestiona reclamo/reposición o recomendaciones de seguridad y cierra el caso (RN08).

### 2. Estados oficiales del flujo BPM (7 estados)
- **Borrador / En corrección** (datos incompletos/inválidos o pendiente de evaluación por Monitoreo)
- **Autorizada / Operación Exitosa** (Happy Path: sin riesgo sobre el umbral)
- **Alerta Generada** (en revisión por Analista)
- **Descartada / Falsa Alerta** (cierre por Analista con justificación en bitácora)
- **Bloqueada / En Verificación** (escalada a Seguridad Bancaria / remitida a Atención)
- **Restablecida / Operación Cerrada** (identidad confirmada y bloqueo levantado)
- **Caso Gestionado** (cierre en Atención al Cliente con clasificación RN08)

Incluye una vista dedicada (**Flujo BPM y reglas**) con diagrama SVG por carriles, los **ajustes justificados respecto al diagrama original**, tabla de reglas **RN01–RN08** y matriz interactiva de permisos por rol.

### 3. Pantallas y utilidades
- **Tablero y KPIs**: búsqueda libre, filtros por estado/canal/riesgo, gráficos clicables y **3 KPIs calculados dinámicamente** desde `localStorage`:
  1. **% de alertas confirmadas / escaladas**
  2. **% de casos documentados / cerrados**
  3. **Tiempo promedio de revisión / resolución** (calculado con timestamps reales ISO-8601)
- **Bandeja operativa**: filtrada por rol activo + pestaña para ver todos los casos con botones bloqueados y mensajes de restricción.
- **Nueva transacción**: **3 plantillas ficticias rápidas** (Normal, Alerta/Fraude, Incompleta RN01/RN07), checklist de validación en vivo y vista previa de puntaje de riesgo.
- **Detalle del caso**: stepper BPM visual, señales detectadas, panel de acciones según permisos y **línea de tiempo / bitácora completa**.
- **Exportar JSON**: descarga snapshot de casos y KPIs sin secretos ni datos reales.
- **Restaurar demo**: restablece los 11 casos ficticios iniciales (cubriendo todos los estados y todos los roles).

---

## Estructura del proyecto

```text
monitor-antifraude-bpm/
├── index.html          # Shell SPA, cabecera con aviso académico y carga de módulos
├── css/
│   └── styles.css      # Estilos responsivos inspirados en banca corporativa
├── js/
│   ├── constants.js    # Roles, 7 estados, sub-etapas, reglas RN01-RN08 y permisos
│   ├── rules.js        # Validación RN01/RN07, motor de riesgo RN02/RN03 y guardias
│   ├── seedData.js     # 11 casos ficticios semilla + 3 plantillas rápidas
│   ├── storage.js      # Persistencia en localStorage, reinicio y exportación JSON
│   ├── kpis.js         # Cálculo dinámico de KPIs con marcas de tiempo reales
│   ├── ui-helpers.js   # Escape XSS, formateo, badges, iconos SVG, toasts y modales
│   ├── views-bpm.js    # Diagrama SVG BPM, ajustes justificados y matrices
│   ├── views-app.js    # Vistas de Tablero, Bandeja, Nueva Transacción y Detalle
│   └── app.js          # Controlador SPA, navegación y modales de transición
├── .nojekyll           # Evita procesamiento Jekyll en GitHub Pages
└── README.md
```

---

## Cómo ejecutarlo localmente

No requiere instalar dependencias ni Node.js.

### Opción A — Apertura directa
1. Abre la carpeta `monitor-antifraude-bpm`.
2. Haz doble clic en `index.html`.
   *(Los scripts están organizados con carga clásica `defer` y rutas relativas, por lo que funcionan incluso bajo el protocolo `file://`.)*

### Opción B — Servidor local (recomendado)
Con Python 3:
```bash
cd monitor-antifraude-bpm
python -m http.server 8080
```
Abre `http://localhost:8080` en tu navegador.

Con la extensión **Live Server** de VS Code: clic derecho sobre `index.html` → **Open with Live Server**.

---

## Cómo desplegarlo gratis en la web

### GitHub Pages
1. Crea un repositorio en GitHub (por ejemplo `monitor-antifraude-bpm`).
2. Sube todo el contenido de esta carpeta a la rama `main`:
   ```bash
   git init
   git add .
   git commit -m "Deploy inicial Monitor Antifraude BPM Demo"
   git branch -M main
   git remote add origin https://github.com/TU-USUARIO/monitor-antifraude-bpm.git
   git push -u origin main
   ```
3. En GitHub, ve a **Settings → Pages**.
4. En **Source**, selecciona **Deploy from a branch**, rama **`main`** y carpeta **`/ (root)`**, luego guarda.
5. En ~1 minuto estará publicado en `https://TU-USUARIO.github.io/monitor-antifraude-bpm/`.

### Netlify
#### Opción 1: Arrastrar y soltar (más rápida)
1. Ingresa a [app.netlify.com/drop](https://app.netlify.com/drop).
2. Arrastra la carpeta `monitor-antifraude-bpm` completa.
3. Netlify te dará una URL pública HTTPS al instante.

#### Opción 2: Conectado a GitHub
1. En Netlify selecciona **Add new site → Import an existing project**.
2. Elige tu repositorio `monitor-antifraude-bpm`.
3. Deja **Build command** vacío y **Publish directory** como `.` (raíz).
4. Haz clic en **Deploy site**.

---

## Recorrido sugerido para demostración
1. En **Tablero y KPIs**, observa los 3 KPIs dinámicos y usa los filtros o haz clic en las barras de estado/canal.
2. En **Nueva transacción**, carga el caso **3. Incompleta (RN01/RN07)**, guárdalo y luego corrígelo desde el rol **Cliente / Canal Digital**.
3. Cambia a **Sistema de Monitoreo**, abre la **Bandeja operativa** y ejecuta la evaluación de `TX-2026-1004` (puedes probar bajar señales para ver Happy Path o mantenerlas para generar Alerta).
4. Cambia a **Analista de Prevención de Fraude**, revisa `TX-2026-1005` y descarta con justificación (RN05) o escala a Seguridad Bancaria (RN06).
5. Cambia a **Área de Seguridad Bancaria**, aplica bloqueo preventivo en `TX-2026-1007` y resuelve `TX-2026-1008` (confirmar identidad → Restablecida, o no reconocer → remitir a Atención).
6. Cambia a **Atención al Cliente**, documenta el cierre RN08 de `TX-2026-1011` y verifica cómo se actualizan automáticamente los KPIs y la bitácora.
7. Usa **Exportar JSON** o **Restaurar demo** en la cabecera en cualquier momento.
