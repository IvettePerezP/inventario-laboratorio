# Inventario de laboratorio

App web para saber qué material hay en un laboratorio escolar, quién lo tiene y qué necesitan los docentes.

**[Probar la demo](https://ivetteperezp.github.io/inventario-laboratorio/)** · **[Ver el panel del encargado](https://ivetteperezp.github.io/inventario-laboratorio/#panel)**

![Material por categoría, con lo disponible y lo prestado](capturas/material.png)

## El problema

En un laboratorio el material sale en cada práctica, y con una lista en papel es fácil perderle la pista. Hice la primera versión para el laboratorio de mi universidad y después la rehíce para que sirva en cualquiera.

## Qué construí

- **Material a la vista:** cada hueco amarillo es una pieza prestada.
- **Préstamos completos:** material, cantidad, alumno, grado, grupo, docente responsable, hora de salida y hora límite. Los atrasados salen primero.
- **Sin prestar de más:** si dos personas registran la última pieza al mismo tiempo, solo una lo logra.
- **Devoluciones por partes:** lo que regresa dañado se descuenta del inventario.
- **Solicitudes de docentes:** piden material para un día y el encargado lo presta desde la misma solicitud.
- **Historial:** buscador y descarga para Excel.
- **Privacidad:** los nombres de los alumnos solo los ve el encargado.

![Panel del encargado con préstamos y solicitudes](capturas/encargado.png)

## Tecnologías

Python, Flask, PostgreSQL y JavaScript.

La demo funciona dentro de tu navegador con datos inventados y no manda nada a ningún servidor.

## Código

El sistema completo es privado. Si me estás evaluando para un puesto, puedo mostrártelo en una llamada: escríbeme desde [mi portafolio](https://ivetteperezp.github.io/).

El contenido de este repositorio usa la licencia [PolyForm Noncommercial 1.0.0](LICENSE). El sistema privado no está incluido en esa licencia.

© 2026 Ivette Pérez
