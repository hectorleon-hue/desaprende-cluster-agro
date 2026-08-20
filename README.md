# Protocolo 4D — El arte de desaprender · Cluster Agroalimentario

Artefacto interactivo de la conferencia **"El arte de desaprender: Hackea tu resistencia al cambio"**
impartida por **Héctor León** (Grow2GetherMx) para el **Cluster Agroalimentario**.

Guía al participante por el **Protocolo 4D** — Detecta, Desarma, Diseña, Defiende — hasta construir su
**CAT** (*Call To Action*): un compromiso de cambio con conducta observable, aliado, métrica y fecha a 30 días.
Descarga del plan en **PDF con marca G2G**.

## Base de datos

Esquema en [`supabase_cluster_agro.sql`](supabase_cluster_agro.sql). Tabla `cluster_agro_cat`, aparte de la
de AMEE. Modelo **"buzón de entrega"**: la *publishable key* (pública por diseño) **solo escribe**; nadie
puede leer ni borrar con ella, y sin `consentimiento = true` la fila no se guarda (lo fuerza la política RLS).

## Deploy

GitHub Pages sirve `index.html` directo desde la raíz del repo.

---
**Grow2GetherMx** — *Desaprende y transfórmate* · Héctor León · hector.leon@grow2gethermx.com · grow2gethermx.com
