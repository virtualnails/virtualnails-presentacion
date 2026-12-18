# VirtualNails

**Software en la nube para administrar spas de uñas en Colombia: agenda, cobro, caja, comisiones, inventario y finanzas en un solo lugar.**

VirtualNails ya funciona en producción: un spa de uñas con dos sedes lo usa todos los días desde octubre de 2026.

> Este repositorio es una presentación del proyecto. El código fuente es privado y confidencial.

---

## El problema

Un spa de uñas maneja muchas cosas a la vez, y casi siempre con herramientas separadas: la agenda en un cuaderno o en WhatsApp, el cobro y la caja en Excel, las comisiones de las manicuristas calculadas a mano y el inventario de esmaltes e insumos sin control. El resultado:

- Citas que se cruzan o se olvidan, y clientas que no llegan.
- Cuadres de caja que no dan y nadie sabe por qué.
- Comisiones discutidas cada quincena.
- La dueña no sabe con certeza cuánto gana cada mes.

Los programas que existen son genéricos para salones de belleza o están pensados para otros países. No resuelven las reglas propias de un spa de uñas colombiano, como las comisiones por servicio y por manicurista, la caja por sede o la autorización de datos que exige la Ley 1581.

## La solución

VirtualNails reúne toda la operación del spa en un sistema que funciona en el computador y en el celular.

| Módulo | Qué resuelve |
| --- | --- |
| Agenda | Citas por manicurista, horarios y ausencias, sin cruces |
| Clientas | Ficha, historial de servicios y autorización de datos personales (Ley 1581) |
| Cobro y caja | Cobro con varios métodos de pago, descuentos, caja diaria y cuadre por sede |
| Comisiones | Cálculo automático por manicurista y servicio, liquidación, aprobación y pago |
| Reservas online | Página para que la clienta reserve sola desde Instagram o WhatsApp |
| Recordatorios por WhatsApp | Confirmación de citas y recordatorio del día con un clic |
| Inventario y compras | Existencias por sede, consumo de insumos por servicio, proveedores y cuentas por pagar |
| Gastos | Gastos por categoría y gastos recurrentes |
| Administración financiera | Activos, obligaciones, patrimonio y balance |
| Reportes | 17 reportes, entre ellos estado de resultados, flujo de caja y rentabilidad por servicio, con exportación a Excel |

Cada persona ve solo lo que le corresponde: la dueña ve todo, la administradora de sede ve su sede y cada manicurista ve su agenda y sus comisiones.

## Capturas

*(Datos de ejemplo, inventados.)*

| | |
| --- | --- |
| **Agenda del día por manicurista**<br><img src="capturas/02-agenda.png" width="420"> | **Confirmaciones y recordatorios por WhatsApp**<br><img src="capturas/03-recordatorios.png" width="420"> |
| **Caja y bancos por sede, y cuadres pendientes**<br><img src="capturas/05-caja.png" width="420"> | **Cuadres y pago de comisiones**<br><img src="capturas/07-comisiones.png" width="420"> |
| **Estado de resultados**<br><img src="capturas/14-estado-de-resultados.png" width="420"> | **Rentabilidad por servicio**<br><img src="capturas/15-rentabilidad.png" width="420"> |
| **Inicio: las citas del día**<br><img src="capturas/01-inicio.png" width="420"> | **Inventario por sede**<br><img src="capturas/08-inventario.png" width="420"> |
| **Clientas**<br><img src="capturas/04-clientes.png" width="420"> | **En el celular**<br><img src="capturas/12-celular-agenda.png" width="200"> |

### La manicurista, desde su celular

Cada manicurista entra con su propio usuario y ve una aplicación hecha para el teléfono: sus citas, las clientas del spa, su caja y su comisión.

| | | |
| --- | --- | --- |
| **Su día de un vistazo**<br><img src="capturas/20-manicurista-inicio.png" width="240"> | **Su agenda y espacios libres**<br><img src="capturas/21-manicurista-agenda.png" width="240"> | **Detalle de la cita**<br><img src="capturas/22-manicurista-cita.png" width="240"> |
| **Agendar una cita en segundos**<br><img src="capturas/23-manicurista-nueva-cita.png" width="240"> | **Clientas**<br><img src="capturas/24-manicurista-clientes.png" width="240"> | **Mi caja y mi comisión**<br><img src="capturas/25-manicurista-caja.png" width="240"> |

## Cómo está construido

```mermaid
flowchart LR
    U["Navegador o celular<br/>(spa y clientas)"] -->|HTTPS| W["Aplicación web<br/>Next.js / React"]
    W --> A["API<br/>Python / FastAPI"]
    A --> D[("Base de datos<br/>PostgreSQL")]
    A --> T["Tareas programadas<br/>recordatorios y correos"]
    D -.-> B["Copias de seguridad<br/>diarias"]
```

- **Varias empresas, una sola plataforma (multiempresa):** cada spa ve únicamente su información. El aislamiento se aplica en la propia base de datos, no solo en la aplicación.
- **Calidad verificada:** más de 580 pruebas automáticas, incluidas pruebas de seguridad que verifican que una empresa no pueda ver datos de otra.
- **Pensado para el celular:** las manicuristas y la administradora lo usan desde el teléfono.
- **Despliegue en la nube:** contenedores Docker, conexión cifrada y copias de seguridad diarias.

**Tecnologías:** Python, FastAPI, SQLAlchemy, PostgreSQL, Celery, Redis, Next.js, React, TypeScript, Tailwind CSS y Docker.

## Seguridad y datos personales

- Autorización expresa de cada clienta para el tratamiento de sus datos y para recibir mensajes, como exige la Ley 1581 de 2012. La clienta puede revocarla.
- Permisos por rol: cada usuario accede solo a lo que su cargo requiere.
- Registro de cambios: el sistema guarda quién hizo cada operación y cuándo.
- Las ventas no se borran: se anulan y queda el registro.

## Estado y hoja de ruta

| Etapa | Estado |
| --- | --- |
| Agenda, clientas, cobro, caja y comisiones | En producción |
| Inventario, compras, gastos y reportes | En producción |
| Administración financiera | En producción |
| Reservas online y recordatorios por WhatsApp | En producción |
| Módulos que cada spa activa según lo que necesita | En desarrollo |
| Demo pública, sitio web y prueba gratis | En desarrollo |
| Registro en línea y consola de administración | Planeado |
| Facturación electrónica e indicadores para la dueña | Planeado |

## Contacto

Edwin

Para conocer más del proyecto o solicitar una demostración, escriba a través de la organización [virtualnails](https://github.com/virtualnails) en GitHub.

---

© 2026 VirtualNails. Todos los derechos reservados. Ver [LICENSE.md](LICENSE.md).
