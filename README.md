## 1. Los Círculos de la Arquitectura

La regla fundamental es la **Regla de Dependencia**: Las dependencias de código solo pueden apuntar hacia adentro. El núcleo (Dominio) no conoce nada de los detalles externos (Infraestructura).

### Capas Principales:
1. **Domain (Dominio):** Contiene entidades y reglas de negocio esenciales. Es el núcleo puro.
2. **Application (Aplicación):** Contiene los Casos de Uso. Orquestan el flujo de datos desde y hacia las entidades.
3. **Infrastructure (Infraestructura):** Implementaciones técnicas (Base de Datos, APIs, Frameworks).
4. **Presentation (Presentación):** Adaptadores de entrada/salida (HTTP Controllers, CLI, UI).

---

## 2. Estructura de Directorios

```text
src/
├── domain/                # Capa 1: El Corazón (Lógica pura)
│   ├── entities/          # Objetos de negocio (ej. User.ts)
│   ├── repositories/      # Contratos/Interfaces (ej. UserRepository.ts)
│   └── value-objects/     # Objetos sin identidad propia
├── application/           # Capa 2: Casos de Uso
│   ├── use-cases/         # Lógica de aplicación (ej. CreateUser.ts)
│   └── dtos/              # Estructuras de datos de entrada/salida
├── infrastructure/        # Capa 3: Detalles Técnicos
│   ├── repositories/      # Implementaciones (ej. MongoUserRepository.ts)
│   ├── external-services/ # Clientes de terceros
│   └── persistence/       # Configuración de ORMs/Drivers
└── presentation/          # Capa 4: Entrada y Salida
    ├── controllers/       # Manejadores de rutas
    ├── routes/            # Definición de endpoints
    └── middlewares/       # Lógica de pre-procesamiento
```