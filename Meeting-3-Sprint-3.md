3. [[Meeting 3]] - 10-04-2026

<img width="738" height="1600" alt="image" src="https://github.com/user-attachments/assets/30149c4c-405d-4a66-b5f6-268464286a41" />

## **SEMANA 3** (6-12 de Abril)

###  **Qué debemos seguir haciendo**
- Tests de matching con casos realistas
- PR reviews checklist validando dependencias
- Fixtures de test data permiten reproducir bugs

###  **Qué debemos empezar a hacer**
- **Tests de integración para flujos críticos**:
  - Estudiante completa perfil → recibe sugerencias (US-12 + US-14)
  - Company publica oferta → recibe candidatos recomendados (US-13)
  - Aplicación enviada → estado se actualiza en tiempo real (US-16 + US-09)

- **Performance testing del matching**:
  - ¿Qué tan rápido se calculan sugerencias? (actualmente O(n²) ?)
  - ¿Cómo escala con 1000+ ofertas?

- **Implementar notificaciones en tiempo real** (US-09):
  - WebSocket setup en consumers.py
  - Disparar notificación cuando:
    - Company acepta aplicación
    - Preselección automática ocurre
  - Validar que se muestra en Centro de notificaciones (US-09-FE)

- **Dashboard de analíticas MVP** (US-15):
  - Métricas: aplicaciones por oferta, tasa de aceptación
  - Gráficos simples (no need BI tool yet)

- **Implementar Control de estados** (US-16):
  - Estados: pending → preselected → accepted/rejected
  - Validar permisos (solo company puede cambiar)

###  **Qué debemos dejar de hacer**
- No testear el matching algorithm 
- Ignorar performance del panel de candidatos (US-13-FE) con 100+ candidatos
- Hacer cambios en requirements/estado sin actualizar tests