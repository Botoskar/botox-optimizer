# Revisión completa de Botox Optimizer v2.4.0 — 2026-11-29

Prueba exhaustiva de la app: tests automatizados, modos CLI, capturas de las 8 pantallas y sesión interactiva de GUI (clic real en botones) con el build debug en modo solo lectura. **La PC no quedó con cambios aplicados por estas pruebas.**

## Qué se probó y resultado

| Área | Prueba | Resultado |
|---|---|---|
| Tests de Rust | `cargo test` (63 tests) | ✅ 63/63 pasan (2 corridas) |
| Catálogo | `export-catalog.js` al día con tweaks.js/scan.js | ✅ sin cambios |
| Scripts PS | `parse-ps.ps1`: sintaxis de los 113 scripts | ✅ 0 errores |
| Chequeo de estado | `--check` (18 corridas) | ❌→✅ **bug crítico encontrado y corregido** (ver abajo) |
| Paridad de motores | `parity.js` (Rust vs PowerShell) | ✅ 96/96 tras el fix (1 diff cosmética: `na` vs `false`) |
| Escáner | `--scan` nativo vs `--scan ps` | ✅ equivalentes (solo fecha de BIOS y orden de campos difieren) |
| Rendimiento | `time-checks.js`, tiempos de `--check` | ✅ chequeo completo en ~2,5 s |
| Actualizador | Revisión de código (hash, firma, pin, rollback) | ✅ diseño sólido |
| Respaldos | Revisión de código (reparse points, permisos, guard) | ✅ diseño sólido |
| Capturas | 8 pantallas + confirmación de lote + toast Deshacer + "Qué cambia" + zoom 130 % + modo seguro | ✅ todas renderizan bien |
| GUI interactiva | Navegación por las 8 secciones (clic y Ctrl+1..8) | ✅ |
| GUI: buscador | Escribir, X para borrar, "Limpiar búsqueda", Esc | ✅ con 1 detalle menor (Esc con foco, ver abajo) |
| GUI: pestañas | Todas 95 / Recomendadas / Activas / categorías / Red y ping | ✅ |
| GUI: panel "Qué cambia" | Abrir, "Copiar detalle" (verificado en portapapeles), Cerrar, Esc | ✅ |
| GUI: consola | Abrir/cerrar (barra y Ctrl+J), "Copiar diagnóstico" (verificado en portapapeles) | ✅ |
| GUI: modo solo lectura | Toggle de tweak, Arranque, "Aplicar" de Solucionar, Revertir todo (Ctrl+Shift+R) | ✅ todos bloqueados con aviso, sin cambios en la PC |
| GUI: menú del logo | Imagen propia, volver a la original, zoom 100↔115↔130 % | ✅ |
| GUI: stats en vivo | CPU 30 % · GPU 44 % · RAM 21 % (nvidia-smi) | ✅ |
| GUI: re-escanear (Escáner) | Botón, spinner, datos frescos | ✅ |
| GUI: diálogos | Modal bloquea clics del fondo; Cancelar/Esc | ✅ |
| CLI: `--version` | Devuelve 2.4.0 | ✅ |
| Modo seguro | `--safe` abre solo Backups y avisa | ✅ (captura) |

## No se pudo probar (requiere la sesión elevada; quedó pendiente el clic en el aviso UAC)

- Aplicar/revertir tweaks de verdad (lote, "Optimizar para juegos", punto de restauración y continuar).
- `--revert-all --yes` real y la lista de puntos de restauración.
- Exportar/Importar perfil (diálogos de archivo nativos).
- Instalación de una actualización.
- Toggles reales de Arranque y limpiezas de Boost-Up sobre el sistema.

## Hallazgos

### 1. CRÍTICO — corregido en `rust/src/engine.rs`
Los 4 grupos de chequeo de PowerShell corren a la vez y nombraban su script temporal `botox-{pid}-{nanos}.ps1`. Como los 4 salen en el mismo proceso y el reloj de Windows tiene resolución gruesa (~1 ms), dos grupos podían generar **el mismo nombre**: el segundo no podía crear su archivo (`os error 80`), quedaba con salida vacía y `check_all_ps` **reportaba todo el grupo como "no aplicado" silenciosamente**. Reproducido: en 10 corridas de `--check` flipaban 23 tweaks (usbpower, sysmain, diagtrack, db*, dns, classicmenu, widgets…) y en cada corrida fallaba un grupo distinto. En la GUI esto significa interruptores que a veces muestran el estado equivocado y el conteo "Activas 77" que puede variar entre aperturas.

**Fix:** número de secuencia atómico en el nombre del archivo (`botox-{pid}-{nanos}-{seq}.ps1`) + un reintento del grupo si falla. Verificado: 8 corridas de `--check` idénticas, valores correctos contra el registro real, 63/63 tests y paridad 96/96.

### 2. MEDIO — ventana restaurada puede quedar fuera de la pantalla
La app reabre en la posición/tamaño guardados sin ajustarlos al área de trabajo visible. En esta PC la ventana quedó con el borde inferior 53 px debajo de la pantalla (quizá cambió la resolución o se desconectó un monitor): la barra de la consola quedaba inaccesible (ni clic ni sus botones) hasta tocar Ctrl+J a ciegas. Sugerencia: al abrir, recortar `saved.win` al área de trabajo (y si `alto > área`, reubicar).

### 3. MENOR — Esc no limpia la búsqueda si el campo tiene foco
El texto de ayuda del botón X dice "Borrar (Esc)", pero mientras se está escribiendo (foco en el TextEdit) Esc no borra; recién funciona después de hacer clic afuera. Sugerencia: consumir la tecla en el buscador o usar `consume_key` de egui.

### 4. MENOR — `tools/parity.js` cuenta `na` como diferencia
Un tweak "no aplica" (el motor de PS devuelve la cadena `na`) se compara contra `false` del nativo y da `DISTINTO`, así que el script termina con `HAY DIFERENCIAS` aunque los motores coincidan. Sugerencia: normalizar `na`→`false` antes de comparar.

### 5. Entorno — corregido: rutas viejas del toolchain (M: → C:)
El toolchain se movió a `C:\Github Things\botox-optimizer-rust` y quedaron rotas: `cargo.cmd` (hacía `subst R:` contra M:), `tools/parity.js` (default `M:\...`) y `tools/shots.ps1`. Todos apuntan ahora a la ruta nueva. `cargo.cmd --version` verificado.

### 6. Mejora futura — stats de GPU solo con NVIDIA
El uso de GPU sale de `nvidia-smi`; en PCs con Radeon la tarjeta de GPU de Inicio muestra "Sin datos" para siempre (el escáner sí la detecta). Se podría leer el sensor de AMD (ADLX/ADL) o mostrar un texto más claro ("No disponible para esta placa").

## Estado del código modificado

- `rust/src/engine.rs`: fix del bug crítico (secuencia atómica + reintento de grupo).
- `rust/cargo.cmd`, `rust/tools/parity.js`, `rust/tools/shots.ps1`, `rust/tools/parity-scan.js` (comentario): rutas del toolchain.
- Todo lo demás quedó como estaba. Los 63 tests siguen pasando.
