# Proyectos de aprendizaje en Rust

Repositorio con dos proyectos independientes para practicar Rust y desarrollo
de aplicaciones:

| Carpeta | Proyecto | Tecnologías |
|---|---|---|
| `notas-cli/` | Gestor de notas para terminal | Rust, Cargo, Serde y JSON |
| `crud/` | Aplicación web de notas y productos | Axum, Tokio, PostgreSQL, SQLx y React |

## Requisitos

- Rust estable y Cargo.
- Node.js y npm para el frontend de `crud`.
- PostgreSQL para el backend web.

## Gestor de notas CLI

```bash
cd notas-cli
cargo test
cargo run -- add "Idea" "Practicar Rust"
cargo run -- list
cargo run -- edit 1 "Idea actualizada" "Ownership y borrowing"
cargo run -- delete 1
```

Las notas se guardan en `notas.json` en el directorio desde el que se ejecuta
el programa.

## Aplicación CRUD web

Consulta las guías específicas:

- [Backend Axum](crud/backend/README.md)
- [Frontend React](crud/frontend/README.md)

En resumen, configura `crud/backend/.env` a partir de `.env.example`, inicia
PostgreSQL y ejecuta el backend. En otra terminal instala las dependencias del
frontend con `npm install` dentro de `crud/frontend` y arráncalo con
`npm run dev`.

No publiques archivos `.env` reales, contraseñas ni claves privadas.
