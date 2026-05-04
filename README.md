## 1. Los Círculos de la Arquitectura

La regla fundamental es la **Regla de Dependencia**: Las dependencias de código solo pueden apuntar hacia adentro. El núcleo (Dominio) no conoce nada de los detalles externos (Infraestructura).

### Capas Principales:
1. **Domain (Dominio):** Contiene entidades y reglas de negocio esenciales. Es el núcleo puro.
2. **Application (Aplicación):** Contiene los Casos de Uso. Orquestan el flujo de datos desde y hacia las entidades.
3. **Infrastructure (Infraestructura):** Implementaciones técnicas (Base de Datos, APIs, Frameworks).
4. **Presentation (Presentación):** Adaptadores de entrada/salida (HTTP Controllers, CLI, UI).

---
