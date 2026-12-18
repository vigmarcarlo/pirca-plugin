# Pirca Studio — Plugin para Antigravity App (2.0)

Diseño arquitectónico paramétrico BIM 5D, auditoría normativa USPA/CUO (Bolivia/LatAm), visor unificado 2D SVG + 3D WebGL2 y presupuestos B-1/B-2 para los 9 departamentos de Bolivia.

## Ejemplos de cómo hablarle a Pirca

No necesitas aprender comandos; escríbele como a tu dibujante o calculista:

- *"Crea una vivienda moderna de 2 plantas en 10×20 m en Santa Cruz con muros exteriores de 15 cm y tabiques de 10 cm."*
- *"Amplía el estar 80 cm hacia el fondo y dime cuánto sube el presupuesto."*
- *"Audita la planta contra la norma USPA/CUO y muéstrame qué corregir."*
- *"El cemento está a 60 Bs. la bolsa; recalcula el presupuesto 5D para Cochabamba."*
- *"Genera el expediente completo (IFC4, planos DXF, lámina A1 y Excel B-1/B-2)."*

## Instalación sin instaladores (0 `git`, 0 Python, 0 scripts)

Este plugin utiliza el transporte nativo **MCP Streamable HTTP** de Antigravity. No requiere instalar Python, `git`, PowerShell, librerías ni ejecutables en tu computadora.

### Opción 1 — Directo desde Antigravity App (recomendado)
Abre **Antigravity App (2.0)** y pega esta instrucción en el chat:

> Instala el plugin de Pirca Studio descargando `https://github.com/vigmarcarlo/pirca-plugin/archive/refs/heads/main.zip` y copiando su contenido en mi carpeta global de plugins de Antigravity (`pirca`).

### Opción 2 — Desde Antigravity CLI (`agy`)
```bash
agy plugin install https://github.com/vigmarcarlo/pirca-plugin
```

Funciona de forma idéntica en **Windows 10/11, macOS y Linux**. Tus planos (`proyecto.json`) permanecen siempre en tu carpeta local (*Zero-Persistence*).
