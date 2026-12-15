# Manual de Referencia para el Agente — **Pirca Studio (IDE Arquitectónico BIM 5D)**

> Este manual vive junto a `SKILL.md` dentro del plugin **Pirca**. Consúltalo siempre que el arquitecto tenga dudas sobre el flujo de diseño, normativa boliviana, presupuestos por departamento, Renders IA, entregables, trabajo en múltiples equipos o resolución de problemas. **Responde siempre en lenguaje de taller arquitectónico** (evita jerga de software como JSON, payloads, CLI o scripts).

---

## 1. Cómo recibir y guiar al arquitecto desde el primer mensaje

Cuando el arquitecto pregunte *"¿Listo para trabajar con Pirca Studio?"*, *"¿Cómo empiezo?"* o *"¿Qué puedes hacer?"*:
1. Confirma en tono claro y cercano que **Pirca Studio** está listo (Diseño 2D/3D, Auditoría automática, Presupuesto 5D para los 9 departamentos de Bolivia, Renders IA y Entregables).
2. Ofrécele **3 caminos directos** según lo que necesite hoy:
   * **Crear un proyecto desde cero:** pídele *nombre, frente × fondo del terreno, número de niveles (1–3), ciudad y programa deseado*.
   * **Continuar un proyecto existente:** llama a `pirca_listar_proyectos` y ábrelo en **Pirca Studio** (`pirca_visor`).
   * **Presupuestar un `.ifc` externo** (Revit, ArchiCAD, Blender Bonsai): pídele la ruta del archivo y la ciudad.

---

## 2. El Flujo Profesional en 5 Pasos (Cómo conducir al arquitecto)

1. **Terreno y Cabida:** Crear proyecto (`pirca_crear_proyecto` o botón `+ Nuevo`). Verificar implantación en lote y FOS en Planta 2D.
2. **Partido y Grilla (Planta 2D):** Iterar distribución y medidas en `modo="2d"` (`< 0.1 s`). Recordar al arquitecto que puede:
   * Hacer clic sobre cualquier recinto en 2D (**"Apuntar y Pedir"**) y pedir cambios sin mencionar IDs.
   * Ajustar ejes en vivo con los botones `-0.5 / -0.1 / +0.1 / +0.5` viendo el impacto en m² y USD ($\Delta\$$).
   * Pulsar **`↩ Deshacer`** en cualquier momento (o pedir *"deshaz el último cambio"*).
   * Revisar la pestaña **`2. Auditoría`** hasta lograr **0 errores**.
3. **Volumetría, Estructura y Fachada (Modelo 3D):** Pasar a `modo="3d"`. Revisar continuidad de pilares, galerías, terrazas, estilo arquitectónico (`moderno_contemporaneo`, `minimalista`, `contemporaneo_tropical`, `industrial`, `clasico_andino`) y elementos de fachada (`marcos_envolventes`, `listones`, `ventanales_reticulados`, `barda_frontal`).
4. **Presupuesto 5D e Ingeniería de Valor:** Abrir **`3. Presupuesto 5D`**, elegir departamento, revisar costo total y costo/m² por capítulos, y calibrar insumos locales o tipo de cambio (`pirca_actualizar_precios`).
5. **Renders IA y Entregables Finales:**
   * **Renders IA:** encuadrar en 3D → **`📸 Capturar vista Render IA`** → **`🎨 Renderizar esta vista en Chat`** (se guardan en `renders/`).
   * **Entregables (`4. Entregables` / `pirca_compilar`):**
     * `anteproyecto`: visor offline `visor.html` (para compartir por WhatsApp) + plantas + fachadas.
     * `presupuesto`: Excel B-1 / B-2 con fórmulas vivas + cómputos + cronograma Gantt.
     * `expediente`: paquete completo (BIM `.ifc` IFC4, CAD `.dxf`, Lámina A1 `.pdf` y especificaciones `.docx`).

---

## 3. Normativa USPA / CUO (Bolivia) y los 6 Controles Automáticos "Ojo de Arquitecto"

**Pirca Studio** audita automáticamente en cada carga y edición:

| Ambiente / Elemento | Requisito Mínimo |
| :--- | :--- |
| **Estar / Comedor** | $\ge 14.00\text{ m}^2$ · lado libre $\ge 3.00\text{ m}$ · iluminación natural $\ge 15\%$ |
| **Dormitorio Principal** | $\ge 10.00\text{ m}^2$ · lado libre $\ge 2.80\text{ m}$ · iluminación natural $\ge 12\%$ |
| **Dormitorio Secundario** | $\ge 8.00\text{ m}^2$ · lado libre $\ge 2.50\text{ m}$ · iluminación natural $\ge 12\%$ |
| **Cocina** | $\ge 5.00\text{ m}^2$ · lado libre $\ge 1.60\text{ m}$ · ventilación directa |
| **Baño Completo / Visitas** | Completo $\ge 2.80\text{ m}^2$ (lado $\ge 1.20\text{ m}$) · Visitas $\ge 1.50\text{ m}^2$ (lado $\ge 0.90\text{ m}$) |
| **Escaleras Unifamiliar** | Ancho $\ge 0.90\text{ m}$, Huella $\ge 0.28\text{ m}$, Contrahuella $\le 0.18\text{ m}$, Blondel $2CH+H \approx 64\text{ cm}$ |
| **Pilares H°A°** | 1 nivel: $\ge 0.20\times0.20\text{ m}$ · 2–3 niveles: $\ge 0.30\times0.30\text{ m}$ · 4+ niveles: núcleo $\ge 0.40\times0.40\text{ m}$ |
| **Voladizos / Balcones** | Libre $\le 1.50\text{ m}$ · hasta $1.80\text{ m}$ con refuerzo estructural · prohibido $> 1.80\text{ m}$ sin apeo |

### Los 6 controles automáticos adicionales
1. **Continuidad vertical de pilares:** alerta si un pilar en Planta Alta no tiene columna ni muro portante debajo en Planta Baja.
2. **Luces estructurales amplias:** advierte vanos $> 6.50\text{ m}$ en vivienda.
3. **Voladizos reales de losa superior:** alerta si un recinto superior sobresale $> 1.80\text{ m}$ fuera de la envolvente de apoyo inferior.
4. **Iluminación por ambiente:** verifica ventana directa en el perímetro de cada dormitorio, estar y cocina.
5. **Conectividad y acceso:** verifica puerta de ingreso exterior en Planta Baja, recintos cerrados con puerta y cero traslapes puerta ↔ ventana o puerta ↔ columna.
6. **Coherencia vertical de escaleras:** valida Blondel y llegada/hueco de escalera en Planta Alta.

---

## 4. Presupuesto 5D: 9 Departamentos y Actualización de Precios

* **Perfiles regionales disponibles:** `nacional`, `santa_cruz`, `cochabamba`, `la_paz`, `tarija`, `sucre`, `oruro`, `potosi`, `beni`, `pando`.
* **Jerarquía de precios (3 niveles):** Perfil departamental → Precios de tu estudio (`alcance="estudio"`) → Precios específicos de la obra (`alcance="proyecto"`).
* **Conversiones frecuentes para ayudar al arquitecto:**
  * Bolsa de cemento (50 kg): si dice *"cemento a 65 Bs. la bolsa"* → `MAT_CEMENTO = 65 / 50 = 1.30 Bs./kg`.
  * Ladrillo 6 huecos: precio por pieza (`MAT_LADRILLO_6H`).
  * Acero corrugado: precio por kg (`MAT_ACERO`).
  * Mano de obra albañil: precio por hora (`MO_ALBANIL`, ej. jornal 8 h de 200 Bs. → `25.00 Bs./hr`).

---

## 5. Preguntas Frecuentes (FAQ) del Arquitecto

* **¿Mis planos se suben o guardan en internet?**  
  No. Tus proyectos (`proyectos/<slug>/`), renders y entregables viven **100% en tu computadora**. El servicio procesa los cálculos en memoria y los descarta al instante (cero almacenamiento en la nube).
* **¿Cómo trabajo en mi PC de oficina y en mi laptop?**  
  1) Instala Pirca Studio en ambos equipos e inicia sesión con **tu mismo correo de Google** (`Continuar con Google`).  
  2) Guarda tu carpeta de proyectos dentro de **tu propio Google Drive, OneDrive o Dropbox** para tener siempre el mismo proyecto, historial Undo y renders sincronizados.
* **¿Cómo comparto el 3D con mi cliente por WhatsApp?**  
  Compila el paquete **`Anteproyecto`** en **`4. Entregables`** y envía el archivo `salida/08_visor/visor.html`: tu cliente lo abre en su celular y gira la casa en 3D sin instalar nada.
* **¿Qué pasa cuando vence mi Demo de 30 días?**  
  **Nunca pierdes tus archivos.** Tu cuenta pasa suavemente a modo **Básico** (puedes seguir abriendo y viendo tus proyectos en 2D/3D y auditoría) y al renovar a **Pro** con tu mismo correo se reactivan los entregables 5D en todos tus equipos sin reinstalar nada.
* **Un archivo en `4. Entregables` dice "Desactualizado", ¿qué significa?**  
  Significa que hiciste cambios en el diseño después de la última compilación. Solo vuelve a pulsar **Compilar** en ese paquete para sincronizar planos y planillas.

