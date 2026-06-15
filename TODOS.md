# TODOS — aeromexico-manuales

## BLOQUEANTES ANTES DE CONSTRUIR UI

- [ ] **Correr /design-consultation para crear DESIGN.md**
  - What: Definir sistema de colores (tokens CSS), tipografía, spacing, radii y sombras para ManualCheck
  - Why: Sin DESIGN.md, cada componente usa valores inventados por el ingeniero → resultado visual inconsistente (Frankenstein)
  - Effort: S (humano ~20min de respuestas) / ~30min CC
  - Depends on: Nada — se puede correr hoy antes de implementar
  - **BLOQUEANTE**: NO construir ningún componente visual antes de completar esto

- [ ] **Decidir viewport target (desktop / desktop+tablet / responsivo completo)**
  - What: ¿ManualCheck corre solo en pantallas ≥1024px o también en tablet (≥768px)?
  - Why: Define cómo se implementa el CSS. Si se descubre en QA que no funciona en tablet, hay que rehacer layouts.
  - Effort: XS (decisión de 5 minutos)
  - Hipótesis MVP: solo desktop — subir PDFs de 100MB desde móvil es incómodo
  - **BLOQUEANTE**: decidir antes de implementar cualquier CSS responsive

---

## P2 — Fase 2 (post-MVP)

- [ ] **Historial de comparaciones**
  - What: Página que lista todas las comparaciones hechas con fecha, manuales, número de inconsistencias reportadas
  - Why: Permite a Alejandro demostrar su contribución sistemática a la seguridad documental a lo largo del tiempo
  - Effort: S (humano) / ~1h CC
  - Depends on: MVP funcionando con al menos 2-3 comparaciones reales

- [ ] **Notificación cuando termina el análisis**
  - What: Browser notification o email cuando el análisis de 5-15 min termina
  - Why: El usuario puede cerrar la pestaña y no saber cuándo terminó el procesamiento
  - Effort: M (humano) / ~2h CC  
  - Depends on: MVP con async processing funcionando

- [ ] **Etiquetas de versión de manuales** (diferido de MVP)
  - What: Campos para indicar revisión y fecha de cada manual al subir (ej: Rev 5 / 2024-03)
  - Why: Hace el reporte más trazable para el encargado
  - Effort: S / ~30min CC
  - Depends on: MVP básico funcionando

- [ ] **Comparar más de 2 manuales simultáneamente**
  - What: Subir 3+ PDFs y que Claude detecte inconsistencias entre todos
  - Why: El usuario lo pidió explícitamente (2026-06-15) — el MVP de 2 manuales puede quedarse corto si hay discrepancias en 3 versiones del mismo procedimiento
  - Effort: M / ~2h CC
  - Depends on: MVP de 2 manuales funcionando y validado en uso real
