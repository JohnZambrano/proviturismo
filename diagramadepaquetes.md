graph TD
    subgraph Plataforma Turística de Providencia
        A[Módulo de Registro y Autenticación]
        B[Módulo de Información Turística]
        C[Módulo de Gestión de Contenidos]
        D[Módulo Interactivo]
        E[Módulo de Reseñas]
        F[Módulo de Marketing Digital]
    end

    Usuario(Visitante/Usuario) --> D
    Usuario --> A
    Usuario --> B
    Usuario --> E

    Admin(Administrador) --> C
    Admin --> A

    Proveedor(Proveedor Local) --> C
    Proveedor --> A

    C --> B
    D --> B
    E --> B
    F --> B
    F --> D

    style Usuario fill:#cde4ff,stroke:#333,stroke-width:2px
    style Admin fill:#ffdfba,stroke:#333,stroke-width:2px
    style Proveedor fill:#d4fada,stroke:#333,stroke-width:2px
