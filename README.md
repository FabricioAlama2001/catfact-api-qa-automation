# CatFact API QA Automation

## Descripción

Este repositorio contiene la solución para una prueba técnica de QA Automation Engineer enfocada en el diseño y automatización de pruebas de API utilizando Postman.

La API utilizada es CatFact.ninja, una API pública que permite consultar datos relacionados con gatos y razas.

API base:

https://catfact.ninja

## Objetivo de la prueba

El objetivo fue crear una colección de Postman con validaciones automatizadas para diferentes endpoints de la API, usando variables, documentación clara y evidencia de ejecución.

## Herramientas utilizadas

- Postman
- Git
- GitHub
- VSCode

## Estructura del repositorio

catfact-api-qa-automation/
├── postman/
│   ├── collection.json
│   ├── README.md
│   └── evidence/
│       └── reporte.png
├── .gitignore
└── README.md

## Requests implementados

La colección contiene los siguientes requests:

1. Random Fact  
   GET /fact

2. Fact With Max Length  
   GET /fact?max_length=50

3. Breeds List  
   GET /breeds

4. Breeds Page  
   GET /breeds?page=2

## Uso de variables

Se utilizaron variables de colección para evitar valores fijos repetidos y facilitar el mantenimiento:

- baseUrl: URL base de la API.
- maxLength: longitud máxima usada para el endpoint /fact.
- breedsPage: número de página usado para validar paginación.
- responseTimeLimitMs: tiempo máximo permitido para cada respuesta.

## Validaciones implementadas

En los requests se implementaron validaciones automatizadas para:

- Código de estado HTTP 200.
- Tiempo de respuesta menor a 2 segundos.
- Respuesta en formato JSON.
- Existencia de campos obligatorios.
- Tipos de datos esperados.
- Longitud máxima del fact cuando aplica.
- Coincidencia entre el campo length y la longitud real del texto.
- Estructura de paginación en el listado de razas.
- Longitud de arrays en respuestas paginadas.
- Validación de campos por cada raza devuelta.

## Cómo importar la colección

1. Abrir Postman.
2. Hacer clic en Import.
3. Seleccionar el archivo:

postman/collection.json

4. Importar la colección en el workspace.

## Cómo ejecutar la colección

1. Abrir la colección CatFact API QA Automation.
2. Hacer clic en Run Collection.
3. Verificar que estén seleccionados los 4 requests.
4. Ejecutar la colección.
5. Revisar los resultados de los tests.

## Evidencia de ejecución

La evidencia de ejecución se encuentra en:

postman/evidence/reporte.png

En la ejecución realizada se obtuvo:

- 35 tests ejecutados.
- 35 tests aprobados.
- 0 errores.
- Tiempo total aproximado: 1.9 segundos.

## Qué mejoraría con más tiempo

Con más tiempo agregaría:

- Pruebas negativas para validar errores controlados.
- Ejecución automatizada con Newman desde línea de comandos.
- Integración con GitHub Actions para ejecutar la colección automáticamente.
- Reportes HTML generados automáticamente.
- Mayor cobertura sobre parámetros adicionales de la API.

## Tiempo aproximado invertido

El tiempo aproximado invertido fue de 2 horas, incluyendo análisis, creación de la colección, automatización de validaciones, ejecución, evidencia y documentación.

## Notas

Durante la prueba no se requirió autenticación.  
La colección fue diseñada usando variables de colección para mejorar su mantenimiento y reutilización.