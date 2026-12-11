# Guía paso a paso — Taller MITRE ATT&CK (Sector Gobierno / AMSC Ecuador)

Duración objetivo: 15–20 minutos. Trabajo en parejas (2 integrantes).

## Roles sugeridos (2 integrantes)
- **Integrante A (Operador Navigator):** abre Navigator, importa/crea capas, aplica colores/puntajes, exporta JSON/SVG.
- **Integrante B (Analista/Evidencia):** verifica datos en la tabla de resultados, toma capturas, registra hallazgos y controla el tiempo.

> Pueden alternar roles a mitad del video.

## Requisitos previos (ya preparados en este entorno)
- Docker Desktop funcionando.
- Repositorio `attack-navigator` en `C:\Users\ASUS\attack-navigator`.
- Imagen/contenedor local activo: `attack-navigator-v20` en `http://localhost:8081/`.
- Datos locales: `nav-app/src/assets/enterprise-attack-v20.1.json` (Enterprise ATT&CK v20.1).
- Config local sin dependencia externa: `nav-app/src/assets/config.json`.
- Capas preparadas: `taller-gobierno/capas/*.json`.

Si el contenedor no está corriendo (no reinstalar ni borrar contenedores existentes):
```powershell
docker start attack-navigator-v20
docker ps --filter "name=attack-navigator-v20"
```

## Minuto 0–2 — Verificación del entorno
1. Abrir navegador real (Chrome/Edge) en `http://localhost:8081/`.
2. Confirmar que carga la interfaz de ATT&CK Navigator v5.3.2.
3. En "Create New Layer", verificar que aparece la versión **ATT&CK Enterprise v20.1 (local)**.
4. Captura 1 (Integrante B): página inicial de Navigator local (guardar en `taller-gobierno/capturas/`).

## Minuto 2–6 — Importar capas de apoyo (rápido)
1. En Navigator: menú para abrir capa existente (Open Existing Layer) → **Upload from local**.
2. Importar en este orden:
   - `taller-gobierno/capas/01_APT28.json` (azul, score 1)
   - `taller-gobierno/capas/02_APT29.json` (morado, score 1)
   - `taller-gobierno/capas/03_Turla.json` (naranja, score 1)
3. Revisar en cada capa: nombre, descripción, score y color.
4. Capturas 2–4: una por capa (APT28/APT29/Turla).

## Minuto 6–10 — Reproducir manualmente una capa (demostración)
(Para evidenciar que saben crearla, no solo importarla)
1. "Create New Layer" → seleccionar **ATT&CK Enterprise v20.1 (local)** / Enterprise.
2. Abrir **Search & Multiselect** (lupa).
3. En "Threat Groups" seleccionar `APT28` (o el grupo asignado).
4. Con técnicas seleccionadas: **Technique Controls → Scoring** → asignar `1`.
5. (Opcional) **Technique Controls → Background color** → azul.
6. Nombrar la capa "APT28_manual".
7. Exportar: **Layer Controls → Export → Download layer as JSON**.
8. Captura 5: capa manual creada.

## Minuto 10–13 — Combinar capas (a+b+c) y mapa de calor
1. "Create New Layer" → opción **Create layer from other layers**.
2. Seleccionar las 3 capas (APT28, APT29, Turla).
3. En **Score Expression** usar la suma de capas (ej. `a + b + c`, según variables mostradas).
4. Crear la capa combinada.
5. Ir a **Layer Controls → Color setup** y configurar gradiente:
   - min = 1, max = 3
   - colores: 1 = amarillo, 2 = naranja, 3 = rojo
6. Confirmar que las técnicas con score 3 son las 9 coincidencias (ver `RESULTADOS_VERIFICADOS.md`).
7. Importar (o comparar con) `taller-gobierno/capas/04_Mapa_Calor.json`.
8. Captura 6: mapa de calor combinado.

## Minuto 13–16 — Capa defensiva y análisis
1. Importar `taller-gobierno/capas/05_Defensa_Controles.json`.
2. Revisar 2–3 técnicas (ej. T1059.001 PowerShell, T1068 Privilege Escalation, T1204.001 Malicious Link).
3. Leer el comentario de mitigación verificada en la técnica.
4. Relacionar con la tabla de riesgos de `taller-gobierno/informe/RESULTADOS_VERIFICADOS.md` (AMSC Ecuador).
5. Captura 7: capa defensiva (verde) con una técnica seleccionada mostrando comentario.

## Minuto 16–20 — Exportación y cierre
1. Exportar desde Navigator (capa combinada):
   - **Export → Download layer as JSON** (`Mapa_Calor_export.json`)
   - **Export → Render layer to SVG** (`Mapa_Calor_export.svg`)
2. Repetir exportación para la capa defensiva (JSON/SVG).
3. Guardar capturas con nombres claros en `taller-gobierno/capturas/`.
4. Cierre en video (30–45 s): mencionar versión (Navigator v5.3.2, ATT&CK Enterprise v20.1), grupos, score 1 por grupo, 9 coincidencias (score 3) y limitaciones.

## Qué debe mostrar el video (checklist)
- [ ] `http://localhost:8081/` cargando localmente.
- [ ] Versión local Enterprise v20.1 visible al crear capa.
- [ ] Importación de al menos 1 capa JSON.
- [ ] Creación manual de 1 capa (grupo + score 1).
- [ ] Combinación a+b+c y gradiente 1–3.
- [ ] Capa defensiva con mitigaciones.
- [ ] Exportación JSON y SVG.
- [ ] Mención de fuentes oficiales (attack-stix-data / ATT&CK).

## Exportar JSON/SVG (referencia rápida)
- JSON: `Layer Controls` → `Export` → `Download layer as json`.
- SVG: `Layer Controls` → `Export` → `Render layer to SVG` / `render layer to SVG`.
- Excel (opcional): `Export` → `Download layer as Excel`.

## Notas de fidelidad
- No modificar los conteos ni asociaciones: provienen del bundle STIX v20.1.
- Si Navigator muestra un número distinto, registrar la versión/dominio usado (debe ser Enterprise v20.1 local).
- Para T1547.001 no hay mapeo `mitigates` directo en el bundle v20.1 (verificado); no inventar mitigación STIX.
