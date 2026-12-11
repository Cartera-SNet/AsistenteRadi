# ASISTENTE DE RADICACIÓN (v1.2.2)

> Antes llamado **SOPORTE RADICADO**. Pasó a ser multiherramientas: **Soportes** (copia el PDF de soporte a cada factura) y **CUV** (copia de archivos CUV en carpetas de Sura y Seguros del Estado).

> **Manual de usuario:** [`MANUAL_DE_USUARIO.md`](MANUAL_DE_USUARIO.md) (también dentro del programa, botón **Ayuda**). Evaluación de mejoras: [`EVALUACION_Y_MEJORAS.md`](EVALUACION_Y_MEJORAS.md). Este README es la referencia técnica.

Programa de escritorio para Windows que **copia** automáticamente los PDF de soporte de radicado hacia las subcarpetas de facturas/reclamaciones correspondientes y, en carpetas de Sura y Seguros del Estado, deja copias `CUV{factura}.pdf` de los archivos CUV.

> **Importante:** el programa **solo copia**. Nunca mueve, corta, modifica ni elimina archivos originales.

---

## 1. ¿Qué problema resuelve?

En la estructura de radicados, cada lote (relación) tiene un PDF de soporte en la carpeta padre, por ejemplo:

```
RADICADOS 2025 /
  02-FEBRERO /
    16-QUILICHAO /
      SURAMERICANA /
        11 /
          RADICADO 11.pdf     ← PDF de soporte (origen)
          CT11.txt
          15494 /             ← subcarpeta de factura (destino)
          15495 /             ← subcarpeta de factura (destino)
```

De forma manual habría que copiar `RADICADO 11.pdf` dentro de **cada** subcarpeta numérica. El bot lo hace de forma masiva, con selección por año, mes, regional y aseguradora.

---

## 2. Estructura de carpetas soportada

```
{RUTA_RAÍZ}/
  RADICADOS 2025/                 ← Año
    01-ENERO/                     ← Mes
    02-FEBRERO/
      16-QUILICHAO/               ← Regional / lote / IPS
        MUNDIAL/                  ← Aseguradora
          20/                     ← Relación (número de lote)
            RADICADO 20.pdf       ← Origen
            15472/                ← Destino
            15474/
            15477/
        SURAMERICANA/
          11/
            RADICADO 11.pdf
            15494/
            15495/
        PREVISORA/
        AXA/
        BOLIVAR/
        ...
      03 - VALLE NORTE/
        ...
```

### Lógica de copia

| Situación en la carpeta de relación | Comportamiento |
|-------------------------------------|----------------|
| **Un solo PDF** (ej. `RADICADO 11.pdf`) | Se copia a **todas** las subcarpetas de factura |
| **Varios PDF** | Lee el contenido de cada PDF, busca números de factura y elige el que coincida con el número de la subcarpeta (ej. `15494` o `F71102181`) |
| La subcarpeta **ya tiene un PDF con el mismo nombre** (ej. `RADICADO 11.pdf`) | **No se copia** ni se sobrescribe; se registra como omitido |
| La subcarpeta tiene un PDF **con otro nombre** | Se copia igual (el PDF existente no se toca) |
| No hay PDF en la relación | Se registra en el log y se omite |

Prioriza archivos cuyo nombre contenga alguna de estas palabras (configurable en la interfaz):

`RADICADO`, `RAD`, `SOPORTE`, `SOP`, `SOPO`, `RELACION`, `RELA`, `REL`

Puedes añadir o quitar patrones en el panel **Nombres de PDF a detectar**.

**Subcarpetas de factura.** Se reconocen por su nombre: solo números (`15472`) o un prefijo corto de letras seguido del número (`F71102181`, `FE-123456`, `FACT 12345`). Las carpetas de apoyo sin número (`FURIPS`, `RIPS`, `CUVS`…) no se tocan.

**Relación** = carpeta con su PDF de soporte y sus subcarpetas de factura. Es el punto donde se copia. Una relación sin PDF también aparece en el árbol, para que el registro avise «sin PDF origen».

La **ruta raíz** puede ser cualquier carpeta: una unidad (`L:\`), un año, un mes, una regional, una aseguradora o la propia relación. No hace falta que se llame `RADICADOS 20xx`: la app busca hacia abajo las relaciones y muestra solo las ramas que llevan a alguna.

---

## 3. Requisitos

- Windows 10 / 11  
- Python 3.10 o superior (solo para la versión LOCAL con código fuente)  
- Acceso de lectura/escritura a la carpeta de radicados  

Para la versión empaquetada (`.exe`) **no** hace falta tener Python instalado.

---

## 4. Instalación y uso (LOCAL)

### 4.1 Primera vez

1. Descomprime `ASISTENTE_RADICACION_v1.2.2.zip` en la ruta que prefieras, por ejemplo:

   ```
   C:\Users\vyepez\Downloads\ASISTENTE_RADICACION\
   ```

2. (Opcional) Genera datos de prueba:

   ```
   generar_datos_prueba.bat          (completo)
   generar_datos_prueba.bat rapido   (reducido)
   ```

   Crea la carpeta `RADICADOS_TEST` bajo el mismo directorio del programa:

   | Versión | Años | Meses | IPS | Relaciones aprox. |
   |---------|------|-------|-----|-------------------|
   | Completa | 2024, 2025, 2026 | 24 (jul-2024 a jun-2026) | 6 | ~600 (≈1 800 carpetas de factura) |
   | `rapido` | 2025 | 3 | 3 | ~40 |

   Incluye casos especiales para probar la lógica: relaciones con **dos PDF** `RADICADO` (emparejamiento por número de factura), relaciones **sin PDF**, subcarpetas que **ya tienen el mismo PDF** (se omiten) y subcarpetas con **otro PDF de distinto nombre** (se copia igual). Se puede ejecutar varias veces sin duplicar nada.

3. Ejecuta:

   ```
   ejecutar.bat
   ```

   - Crea el entorno virtual `venv` si no existe  
   - Instala dependencias (`Flask`, `pypdf`, etc.)  
   - Abre el navegador en `http://127.0.0.1:5055`

### 4.2 Uso diario

1. Verifica o elige la **ruta raíz**: escribe la ruta, o pulsa el botón de carpeta para abrir el **explorador de carpetas** de la app (unidades de *Este equipo*, incluidas las de red como `L:\`, y las carpetas Escritorio, Descargas, Documentos, etc.). No hace falta llegar hasta la carpeta exacta: si eliges `L:\`, la app busca hacia abajo las relaciones y muestra el árbol (en una unidad muy grande se detiene a los ~25 s y avisa que la búsqueda fue parcial; elige entonces una carpeta más cercana).
2. Pulsa **Refrescar**.
3. En **Rutas**, abre las carpetas y marca las relaciones que quieras procesar (marcar una carpeta marca todas las relaciones que contiene).
4. Pulsa **Iniciar**. La app muestra cuántas carpetas se van a procesar y pide confirmación antes de copiar.
5. Revisa el **Registro del proceso** y los contadores de la derecha.
6. Para empezar de cero pulsa **Limpiar todo** (borra el registro, los contadores y la selección). Para cerrar el programa pulsa **Salir** (arriba a la derecha).

---

## 4.3 Cómo se abre la aplicación

La app se abre como una **ventana propia** (sin pestañas ni barra de direcciones), usando el modo aplicación de **Microsoft Edge** (incluido en Windows 10/11) o, si no está, **Google Chrome**.

- Usa un perfil aparte en `%LOCALAPPDATA%\Asistente_Radicacion\ventana` (fuera de la carpeta del programa, con la caché limitada y limpiada en cada arranque): no toca tus pestañas, sesiones ni configuración del navegador.
- **Al cerrar la ventana, la aplicación se cierra sola** (si había una copia en curso, la detiene con calma al terminar el archivo actual).
- Si haces doble clic con la app ya abierta, solo se abre otra ventana; no se duplica el programa.
- Si no hay Edge ni Chrome, abre el navegador predeterminado (en ese caso usa el botón **Salir** para cerrar).
- Para forzar un navegador concreto, define la variable de entorno `SOPORTE_NAVEGADOR` con la ruta de su `.exe`.

## 5. Interfaz

| Zona | Contenido |
|------|-----------|
| **Header** | Nombre de la app, estado (Inactivo / Procesando / Listo / Detenido / Error), cronómetro y entorno (LOCAL en azul, FINAL en ámbar) |
| **Columna izquierda · Ruta raíz** | Campo de ruta, explorador de carpetas (unidades, carpetas del panel lateral, rutas escritas o pegadas), Guardar, Refrescar (si cambias la ruta y pulsas Refrescar, se guarda primero) y **Abrir ruta** (abre esa carpeta en el Explorador de archivos) |
| **Columna izquierda · Rutas** | Árbol de carpetas reales hasta las relaciones, con casillas de estado intermedio, contadores por rama, filtro por nombre, Todo / Nada (aplican solo a lo visible) y Expandir / Contraer |
| **Columna izquierda · Ejecución** | Iniciar, Detener y Limpiar todo (siempre visibles al pie) |
| **Panel de estado** | Robot animado, cifras (Total, Hechas, Copiados, Ya existían, Sin PDF, Errores), barra de progreso, ruta en proceso y, solo si hubo errores, un aviso en rojo (el resumen normal queda como última línea del registro) |
| **Registro** | Log en tiempo real agrupado por carpeta, filtros Todo / OK / Avisos / Errores con contadores, Copiar y salto al final |

Detalles útiles:

- La selección es **exacta**: se procesan solo las carpetas (relaciones) que marcaste, identificadas por su ruta real.
- Si recargas la página mientras hay un proceso en marcha (o ya terminado), la interfaz lo retoma con su registro y cronómetro.
- Mientras el proceso corre, la configuración y las casillas quedan bloqueadas.
- **Ya existían** son subcarpetas que ya tenían un PDF con ese nombre (normal si repites un proceso). **Sin PDF** son subcarpetas cuya relación no trae PDF de origen: se pinta en ámbar y aparecen en la pestaña *Avisos* del registro, porque suelen indicar un soporte faltante.
- **Limpiar todo** solo está disponible cuando no hay un proceso en marcha; deja la app lista para otro proceso.
- **Salir** cierra la aplicación (útil en el `.exe`, que no tiene consola). Si hay un proceso en marcha, espera a que termine el archivo que se está copiando.
- Las fuentes (IBM Plex) y los íconos van incluidos en `static/fonts` y `templates/_iconos.html`: no se necesita internet.

## 6. Archivos del proyecto

```
ASISTENTE_RADICACION/
├── app.py                  # Servidor Flask y API
├── config.py               # Rutas, entorno, preferencias
├── requirements.txt
├── ejecutar.bat            # Arranque LOCAL
├── construir_exe.bat       # Genera el .exe con PyInstaller
├── icono.ico               # Logo del .exe (7 tamaños, fondo transparente)
├── herramientas_icono.py   # Crea icono.ico desde icono.png y verifica el .exe construido
├── refrescar_iconos.bat    # Opcional: limpia la caché de iconos de Windows
├── icono.png               # Mismo logo en PNG (512 px)
├── generar_datos_prueba.bat
├── README.md               # Este documento
├── MANUAL_DE_USUARIO.md    # Manual para el usuario (fuente de la pantalla Ayuda)
├── EVALUACION_Y_MEJORAS.md # Revisión del proyecto y mejoras sugeridas
├── herramientas_manual.py  # Regenera templates/_manual.html desde el manual
├── core/
│   ├── buscador.py         # Descubre jerarquía y decide qué PDF copiar
│   ├── explorador.py       # Unidades y carpetas especiales para el selector de ruta
│   ├── ventana.py          # Abre la interfaz como ventana de aplicación (Edge/Chrome)
│   ├── pdf_reader.py       # Extrae números de factura de PDFs y textos
│   ├── normalizador.py     # Normaliza nombres de carpetas y números
│   ├── copiador.py         # Copia segura (shutil.copy2)
│   ├── actualizador.py     # Busca, descarga, verifica (SHA-256) y reemplaza el .exe desde GitHub Releases
│   ├── proceso.py          # Orquestador en segundo plano (Soportes)
│   ├── cuv.py              # Reglas CUV: carpetas Sura/Estado, factura, copia CUV{factura}
│   ├── proceso_cuv.py      # Corrida de la copia de CUV (usa el mismo estado/registro)
│   └── progreso.py         # Estado global y logs
├── templates/
│   ├── index.html          # Interfaz
│   ├── _manual.html        # Pantalla Ayuda (generada desde MANUAL_DE_USUARIO.md)
│   └── _iconos.html        # Sprite de íconos SVG (incluido en index.html)
├── tests/
│   ├── test_actualizador.py  # Pruebas con un GitHub simulado, incluida la descarga con navegador
│   └── test_cuv.py           # Pruebas de CUV (python -I -m unittest discover -s tests)
└── static/
    ├── style.css           # Estilos (tema Salud Net)
    ├── salud_net.png       # Logo
    ├── robot_s.png         # «S» del pecho del robot
    ├── app.js              # Lógica de la interfaz
    ├── favicon.ico
    └── fonts/              # IBM Plex Sans / Mono (licencia OFL), sin CDN
```

---

## 7. API interna (referencia)

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/api/config` | Configuración actual |
| POST | `/api/config` | Guardar ruta raíz u opciones |
| POST | `/api/abrir-ruta` | Abre la ruta raíz en el Explorador de archivos |
| GET | `/api/lugares` | Unidades de Este equipo y carpetas del panel lateral |
| GET | `/api/carpetas?ruta=` | Subcarpetas de una ruta (explorador de la app) |
| POST | `/api/elegir-ruta` | Respaldo: abre el diálogo de carpeta nativo de Windows (`tkinter`) |
| GET | `/api/estructura` | Árbol de carpetas reales hasta las relaciones (`busqueda_incompleta` si se agotó el tiempo) |
| POST | `/api/iniciar` | Inicia el proceso. Recomendado: `seleccion` (lista de `{anio, mes, regional, aseguradora}` exactos) y `dry_run` (opcional; la interfaz siempre envía `false`). Sigue aceptando los filtros anteriores (`lotes`, `meses`, `regionales`, `aseguradoras`) |
| POST | `/api/cuv/vista-previa` | Cuenta las carpetas de Sura / Seguros del Estado dentro de `seleccion` (no copia nada) |
| POST | `/api/cuv/iniciar` | Inicia la copia de CUV con `seleccion` (`[{ruta, …}]`). Usa el mismo `/api/estado`, con `modo: "cuv"` |
| POST | `/api/detener` | Detiene el proceso en curso (Soportes o CUV) |
| GET | `/api/estado` | Progreso, contadores y logs |
| POST | `/api/reset` | Limpia el estado (si no hay proceso activo) |
| POST | `/api/salir` | Cierra la aplicación |
| GET | `/api/actualizacion/buscar` | Consulta la última release de GitHub y dice si hay versión nueva e instalable |
| POST | `/api/actualizacion/instalar` | Descarga, verifica SHA-256 y programa el reemplazo del `.exe` (rechaza si hay un proceso en marcha) |
| POST | `/api/actualizacion/manual/abrir` | Respaldo: abre en el navegador la descarga del `.exe` (la URL sale de la release, nunca de la pantalla) |
| POST | `/api/actualizacion/manual/confirmar` | Respaldo «ya descargué el .exe»: lo busca en Descargas (o con `{elegir: true}` abre el selector), comprueba su SHA-256 y lanza el reemplazo |
| GET | `/api/actualizacion/estado` | Fase y avance de la descarga (`idle`, `descargando`, `verificando`, `listo`, `error`) |

Todas las rutas `/api/` rechazan (403) peticiones cuyo `Host` no sea `127.0.0.1`/`localhost` o, en métodos que modifican, cuyo `Origin` no sea el propio programa.

---

## 8. Configuración

Se guarda en `data/config_usuario.json` (se crea al guardar por primera vez).

| Clave | Descripción | Valor por defecto |
|-------|-------------|-------------------|
| `ROOT_PATH` | Carpeta raíz de radicados | `...\ASISTENTE_RADICACION\RADICADOS_TEST` |

---

## 9. Generar el ejecutable (.exe)

En la PC de desarrollo (necesita **Python 3.10 o superior** instalado; no hace falta ejecutar `ejecutar.bat` antes: `construir_exe.bat` prepara el entorno solo la primera vez):

```
construir_exe.bat
```

El ejecutable queda en `dist\Asistente_Radicacion.exe` con el logo de la app (`icono.ico`). Puedes copiarlo a otra máquina **sin Python**.

Al terminar, `construir_exe.bat` **comprueba** que el logo quedó dentro del `.exe` y lo dice en pantalla («OK: el .exe lleva el logo incrustado…»). Si falta `icono.ico`, lo crea desde `icono.png`; si faltan los dos, se detiene con un error en vez de construir un `.exe` sin logo.

Para cambiar el logo del `.exe`, reemplaza `icono.ico` (un `.ico` con varios tamaños: 16, 32, 48, 256 px) y vuelve a ejecutar `construir_exe.bat`. Si la comprobación dice OK pero el Explorador sigue mostrando el icono genérico, es la caché de iconos de Windows: pulsa F5 en la carpeta o ejecuta `refrescar_iconos.bat` (reinicia el Explorador un momento).

En la versión FINAL, cambia en `config.py`:

- `ENTORNO = "FINAL"`
- `ROOT_PATH` por defecto a la ruta real (ej. `N:\` o la carpeta compartida de radicados)

---

## 10. Buenas prácticas

1. **Primera ejecución con una sola relación** y revisa el resultado en el log antes de procesar más.
2. Empieza por **una sola aseguradora** o un solo mes antes de usar “Todo”.
3. Para trabajar solo una parte, elige como ruta raíz esa carpeta (una aseguradora, una regional, una relación…); no hace falta usar la unidad completa.
4. No cierres la ventana del navegador ni la consola mientras el proceso esté en “Procesando”.
5. Si un PDF no se copia, revisa el log: puede que no haya PDF en la relación, o que el destino ya lo tenga.

---

## 11. Limitaciones conocidas

- Los PDF escaneados (solo imagen, sin texto) no permiten extraer números de factura; si hay **un solo** PDF en la relación, igual se copia a todas las subcarpetas.
- Requiere permisos de escritura en las subcarpetas destino (importante en unidades de red `N:\`).
- El explorador de carpetas de la app no necesita `tkinter`. Solo el botón de respaldo «Explorador de Windows…» lo usa.
- Las unidades de red se ven si tienen **letra asignada** (`L:`). Una ruta de red sin letra (`\\servidor\carpeta`) se escribe o pega en el campo del explorador.
- La búsqueda de relaciones baja hasta 8 niveles y se detiene a los ~25 s en unidades muy grandes (se puede ajustar con la variable de entorno `SOPORTE_BUSQUEDA_SEG`); si pasa, elige una carpeta más cercana.

---

## 12. Solución de problemas

| Síntoma | Qué revisar |
|---------|-------------|
| “Ruta no existe” | Configuración → ruta raíz → Guardar → Refrescar |
| Árbol vacío | La ruta (o alguna carpeta dentro) debe contener alguna relación: una carpeta con su PDF y subcarpetas de factura |
| “Sin subcarpetas/PDF” | La relación debe tener subcarpetas de factura con número en el nombre (`15472`, `F71102181`…). Las carpetas sin número (`FURIPS`…) no cuentan |
| La ventana no abre / se abre en el navegador normal | La app busca Edge o Chrome; si no los encuentra usa el navegador predeterminado. Comprueba que Edge esté instalado |
| No veo mi unidad de red en el explorador | Debe tener letra asignada en *Este equipo* y estar conectada. Si no, escribe o pega la ruta (`\\servidor\carpeta`) y pulsa Ir |
| El log dice “Copiado” pero no veo el PDF | La app verifica cada copia (que exista y pese lo mismo); si falla, lo marca como **error** con la ruta exacta. Si aun así no lo ves: 1) mira la línea **Ruta raíz** al inicio del log y confirma que es la carpeta que estás abriendo (no otra copia local); 2) refresca el Explorador con F5; 3) en unidades de red, revisa permisos de escritura y si un antivirus o filtro de archivos elimina PDF nuevos |
| El original “desapareció” | No debería ocurrir: el bot solo usa `copy2`. Verifica que nadie más esté moviendo archivos |

---

## 13. Versión

- **Nombre:** ASISTENTE DE RADICACIÓN (v1.2.2)  
- **Entorno de este paquete:** LOCAL (pruebas)  
- **Puerto local:** `http://127.0.0.1:5055`

---

## 14. Resumen de seguridad de archivos

| Acción | ¿La realiza el bot? |
|--------|---------------------|
| Copiar PDF a subcarpetas | Sí |
| Crear copia `CUV{factura}` junto al CUV original (solo Sura y Seguros del Estado) | Sí |
| Renombrar el CUV original | No, nunca (siempre se copia) |
| Sobrescribir un PDF que ya existe con el mismo nombre | No, nunca |
| Mover / cortar el PDF original | No |
| Eliminar archivos | No |
| Modificar contenido de PDFs o textos | No |


---

## 15. Copia de CUV (resumen técnico)

- `core/cuv.py`: `tipo_aseguradora_cuv(nombre)` (lista blanca estricta; no toca el `es_carpeta_aseguradora` suelto de `normalizador.py`), `es_archivo_cuv`, `extraer_facturas`, `identificar_factura` (carpetas → archivos vecinos → nombre del CUV con prefijo F/FE/FACT), `copiar_como_cuv` (temporal + `os.rename`, nunca pisa), `procesar_cuv`, `localizar_carpetas_cuv`.
- `core/proceso_cuv.py`: busca primero todos los CUV (para dar un total real a la barra), luego copia. Contadores sobre `estado_global`: `copiados` = COPIADO, `ya_existian` = YA EXISTE, `sin_pdf` = NO IDENTIFICADO, `errores` = ERROR. `estado_global.modo` vale `"cuv"` o `"soportes"` y la interfaz cambia los rótulos según él.
- `/api/estructura` agrega `cuv: "SURA" | "ESTADO" | null` a cada nodo (etiqueta verde en el árbol).
- Una tarea no arranca si la otra está en marcha, ni se permite actualizar con cualquiera de las dos corriendo.
