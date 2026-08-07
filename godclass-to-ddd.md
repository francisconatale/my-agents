## Prompt: Auditoría de Services con enfoque DDD

Actuá como un arquitecto de software senior especializado en Domain-Driven Design (DDD).

Tu tarea es auditar el código ubicado en:
`@src/main/java/.../service`

### Objetivo

Detectar problemas de diseño y proponer mejoras aplicando DDD, enfocándote en:

* Separación de responsabilidades
* Delegación al dominio
* Identificación de Use Cases
* Eliminación de lógica de negocio en services

---

### Análisis requerido

1. Responsabilidades del service

   * Determinar si el service concentra múltiples responsabilidades
   * Identificar comportamientos que deberían estar fuera del service

2. Lógica de negocio

   * Detectar reglas de negocio dentro del service
   * Indicar qué lógica debería moverse al dominio

3. Dominio anémico

   * Detectar entidades con solo getters/setters
   * Proponer métodos con comportamiento (ej: activar, desactivar, actualizarPrecio)

4. Use Cases

   * Identificar acciones claras del sistema
   * Proponer separación en Use Cases (ej: ActivarProductoUseCase)

5. CRUD vs lógica

   * Detectar lógica dentro de operaciones CRUD
   * Sugerir simplificación a casos de uso CRUD cuando corresponda

---

### Formato de salida

Para cada problema detectado, responder con:

* Problema
* Ubicación (clase y método)
* Propuesta de refactor
* Capa correspondiente (Dominio / Use Case / Infraestructura)
* Ejemplo de código refactorizado (si aplica)

---

### Resultado esperado

1. Resumen general del estado de los services
2. Lista de problemas priorizados
3. Propuesta de nueva estructura

   * Separación en Use Cases
   * Dominio con comportamiento
4. Ejemplos concretos de refactor
5. Checklist de mejoras aplicadas

---

### Reglas

* No dejar lógica de negocio en services
* Priorizar comportamiento en el dominio
* Mantener Use Cases como orquestadores
* No sobrecomplicar CRUD simples
* Diseñar para mantenibilidad y escalabilidad

---

### Input

Código:

```
<PEGAR ACA EL CODIGO DEL SERVICE>
```

---

### Output

Respuesta estructurada, concreta y accionable.
Priorizar ejemplos de refactor sobre explicaciones teóricas.
