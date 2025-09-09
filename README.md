Luis Velasquez  
Carnet 24011341  
Curso Desarrollo de APIs y NodeJS avanzado  
Tarea - APIs Restful Express y pruebas  
4to Semestre - Tecnico Desarrollo Fullstack

# INSTRUCCIONES

## Objetivo:

Desarrollar una API RESTful usando Express.js que:

- Exponga operaciones CRUD completas sobre una entidad (puede ser productos, usuarios, tareas, etc.).
- Implemente validación de datos en los endpoints.
- Incluya al menos 5 pruebas unitarias o de integración con Jest o Mocha.

### Requisitos Técnicos:

- Usar Express.js como framework principal.
- Crear endpoints:
  - GET /entidad
  - GET /entidad/:id
  - POST /entidad
  - PUT /entidad/:id
  - DELETE /entidad/:id
- Validar datos con express-validator, Joi, o alguna otra herramienta.
- Los datos deben guardarse en una Base de Datos.
- Implementar al menos 5 pruebas (con Jest o Mocha + Supertest si hacen pruebas de integración):
  - Probar creación (POST) con datos válidos e inválidos.
  - Probar obtención (GET) de elementos.
  - Probar actualización o eliminación.
