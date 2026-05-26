# Postman Collection

Esta carpeta contiene la colección exportada de Postman y la evidencia de ejecución.

## Archivos

- collection.json: colección exportada desde Postman.
- evidence/reporte.png: captura de pantalla con los resultados de ejecución.

## Requests incluidos

1. Random Fact  
   GET /fact

2. Fact With Max Length  
   GET /fact?max_length=50

3. Breeds List  
   GET /breeds

4. Breeds Page  
   GET /breeds?page=2

## Variables de colección

- baseUrl
- maxLength
- breedsPage
- responseTimeLimitMs

## Resultado de ejecución

La colección fue ejecutada correctamente desde Postman Collection Runner.

Resultado obtenido:

- Tests ejecutados: 35
- Tests aprobados: 35
- Errores: 0