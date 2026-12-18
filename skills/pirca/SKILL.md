---
name: pirca
description: Diseña, audita, visualiza en 2D+3D y presupuesta proyectos arquitectónicos BIM 5D (normativa Bolivia/LatAm) usando Pirca Studio remoto (Streamable HTTP MCP) sin instaladores locales.
---

# Skill Oficial de Pirca Studio (MCP Remoto — Cero Instaladores)

Activa esta skill cuando el arquitecto quiera **diseñar, modificar, auditar, visualizar en 2D/3D o presupuestar** un proyecto arquitectónico en Antigravity App (2.0).

> **Privacidad Local-First:** todos los archivos (`proyectos/<slug>/entrada/proyecto.json`, `renders/`, `salida/`) viven únicamente en la computadora del arquitecto. El agente lee/escribe esos archivos con sus herramientas nativas y envía solo el JSON al motor stateless en la nube.

---

## 1. Flujo de Trabajo Local-First con Herramientas Remotas

1. **Crear proyecto nuevo (`pirca_crear_proyecto`):**
   - Llama a `pirca_crear_proyecto(nombre, frente, fondo, ciudad, tipologia, niveles)`.
   - Guarda el `proyecto_json` devuelto en `proyectos/<slug>/entrada/proyecto.json`.
2. **Abrir / refrescar Pirca Studio (`pirca_visor`):**
   - Lee `proyectos/<slug>/entrada/proyecto.json` del workspace.
   - Llama a `pirca_visor(proyecto_json=..., modo="2d"|"3d", ciudad=...)`.
3. **Auditar normativa USPA/CUO + implantación 2D (`pirca_auditar`):**
   - Pasa el `proyecto_json` leído localmente; objetivo: `0` alertas.
4. **Mover ejes en vivo (`pirca_mover_eje`):**
   - Llama a `pirca_mover_eje(proyecto_json=..., eje_id=..., delta=...)`.
   - Guarda `proyecto_json_nuevo` en `proyectos/<slug>/entrada/proyecto.json` para persistir el cambio.
5. **Compilar entregables (`pirca_compilar`):**
   - Llama a `pirca_compilar(proyecto_json=..., paquete="anteproyecto"|"presupuesto"|"expediente", ciudad=...)`.

---

## 2. Parámetros Constructivos Estándar (Bolivia / LatAm)

Incluye siempre `parametros_constructivos` en `proyecto.json`:
```json
"parametros_constructivos": {
  "altura_muro_m": 2.75,
  "espesor_muro_exterior_m": 0.15,
  "espesor_muro_interior_m": 0.10,
  "espesor_muro_medianero_m": 0.15,
  "enrasar_lindero": true
}
```
- **Muro exterior / medianero (`0.15 m` soga):** `Muro_Ext_15` / `Muro_Med_15` en IFC4 y APU soga (`28 pzas/m²`).
- **Tabique interior (`0.10 m` pandereta):** `Tabique_Int_10` en IFC4 y APU pandereta (`21 pzas/m²`).
- **`enrasar_lindero: true`:** alinea automáticamente columnas y muros sobre el lindero hacia adentro del lote.

---

## 3. Interacción Intuitiva (Sin Manuales)

- Habla siempre en lenguaje claro de taller arquitectónico (nunca pidas coordenadas ni nombres internos de JSON).
- Después de crear un proyecto, mostrar la planta 2D/3D o auditar, sugiere brevemente **2 o 3 siguientes pasos naturales** (ej. ajustar un eje, pasar a 3D, cambiar ciudad del presupuesto 5D o compilar entregables) para evitar la hoja en blanco.
