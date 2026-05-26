# CatFact API QA Automation

## Descripción

Este repositorio contiene la solución para una prueba técnica de QA Automation Engineer enfocada en pruebas de API usando Postman.

La API utilizada es CatFact.ninja:

https://catfact.ninja/

## Objetivo

Diseñar, automatizar y documentar pruebas de API para validar endpoints públicos relacionados con facts y razas de gatos.

## Herramientas utilizadas

- Postman
- Git
- GitHub
- VSCode

## Estructura del proyecto

```txt
catfact-api-qa-automation/
├── postman/
│   ├── README.md
│   └── evidence/
│       └── reporte.png
├── .gitignore
└── README.md








---

Ahora llena el README de la carpeta `postman`:

```bash
cat > postman/README.md <<'EOF'
# Postman Collection

Esta carpeta contendrá la colección de Postman exportada y la evidencia de ejecución.

## Contenido esperado

- `collection.json`: colección exportada desde Postman.
- `evidence/reporte.png`: captura de pantalla del resultado de ejecución de la colección.

## Requests requeridos

La colección debe contener al menos los siguientes requests:

1. GET /fact
2. GET /fact?max_length=50
3. GET /breeds
4. GET /breeds?page=2

## Validaciones esperadas

Cada request debe validar:

- Status code
- Campos obligatorios
- Tipos de datos
- Formatos cuando aplique
- Longitud de arrays cuando aplique
- Tiempo de respuesta menor a 2 segundos
