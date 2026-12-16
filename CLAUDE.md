# Gestión de Bioingeniería — Hospital Central (San Luis)

Archivos de apoyo de la gestión de Bioingeniería: planos del hospital y la página de gestión.

## Cómo trabajar con el usuario
- Responder en **español**, corto y concreto. El usuario no es programador: explicar en lenguaje simple.
- Foco: equipamiento e insumos del hospital (distribución, ubicación, proveedores).
- Lo que no se sepa, buscarlo en internet.
- **No borrar ramas ni archivos** sin pedirlo explícitamente.

## Contenido
| Archivo | Qué es |
|---|---|
| `00 … PB.pdf` a `04 … AZ.pdf` | Planos base 2024-04-11 (A2): Planta Baja, 1° Piso, Entrepiso, 2° Piso, Azotea |
| `planos/pb.png`, `p1.png`, `ep.png`, `p2.png`, `az.png` | Los mismos planos en imagen, usados por la página de gestión |
| `bioingenieria_57.html` | Página de gestión (inventario por proveedor, áreas, planos 2D). Datos embebidos (`INV`, `PROV_MAP`, zonas `PZ_*`) |

## Relación con la app principal
- La app que corre en el hospital está en `betodan1975/STOCK-DE-INSUMOS-DE-BIOINGENIERIA`
  (servida en `http://localhost:8000`). Ahí están la versión más nueva (`api/static/bioingenieria_58.html`),
  el **plano 3D** (`api/static/plano3d.html`) y la integración con ConsumanNet.
- Los planos DXF 2026 (más nuevos que estos PDF) se procesan con `herramientas/planos/` del otro repo.
  Cambios de planos o del 3D se hacen allá.
