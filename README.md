<p align="center">
  <img src="assets/banner.jpg" alt="Reserva360: SaaS para restaurantes" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/A%20punto%20de%20lanzar-F97316?style=for-the-badge" alt="A punto de lanzar">
  <a href="https://sistema-reservas-chi.vercel.app"><img src="https://img.shields.io/badge/Ver%20la%20web-F97316?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Ver la web"></a>
</p>

<p align="center">
  <a href="#para-qué-sirve">Para qué sirve</a> ·
  <a href="#en-vídeo">En vídeo</a> ·
  <a href="#arquitectura">Arquitectura</a> ·
  <a href="#cómo-está-organizado">Organización</a> ·
  <a href="#lenguajes-y-tecnologías">Tecnologías</a> ·
  <a href="#cómo-se-trabaja">Cómo se trabaja</a> ·
  <a href="#capturas">Capturas</a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Reserva360 es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Reserva360 en el escritorio y en el móvil" width="94%">
</p>

## Qué es

**Reserva360** · SaaS para restaurantes. Reservas, sala, comandas, cocina, carta con QR, caja y facturación en una sola herramienta.

<table>
  <tr><td><b>Mi papel</b></td><td>Fundador y único desarrollador</td></tr>
  <tr><td><b>Cuándo</b></td><td>Febrero 2026 – hoy</td></tr>
  <tr><td><b>Contexto</b></td><td>Proyecto propio</td></tr>
  <tr><td><b>Estado</b></td><td>A punto de lanzar</td></tr>
</table>

### El problema

Un restaurante pequeño paga varias herramientas que no se hablan entre sí: una para reservas, otra para la carta con QR, otra para cobrar y otra para facturar. Quería una sola, que el dueño pudiera poner en marcha en una tarde.

## Para qué sirve

| Quién | Qué hace con él |
| --- | --- |
| **El restaurante** | Lleva reservas, sala, comandas, cocina, carta, caja, facturas y clientes desde un solo panel, en el ordenador o en la tablet. |
| **Sus clientes** | Reservan desde la web del local, un widget o el QR de la mesa, piden desde el móvil y pagan online. |
| **Las agencias** | Gestionan varios restaurantes y los conectan con su CRM y sus asistentes de voz por API. |

## En vídeo

<p align="center">
  <img src="assets/recorrido.gif" alt="Recorrido por Reserva360" width="92%">
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Reserva360/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Todas las capturas usan un restaurante de ejemplo, Casa Lola, con datos inventados.

## Qué hice

- **Multi-restaurante de verdad:** cada local tiene su espacio, su marca y sus colores, y la base de datos lo impone con seguridad por filas (RLS) en todas las tablas.
- **Reservas con plano de mesas y turnos.** La mesa queda guardada diez minutos mientras el cliente termina de reservar.
- **Comandas en tiempo real** que salen por las impresoras de cocina, y pedidos desde el QR de la mesa.
- **Cobros con Stripe** que van directos a la cuenta del restaurante, y facturas con el envío a VeriFactu (Hacienda) ya preparado.
- **Integraciones** con GoHighLevel, HubRise, WhatsApp y Uber Direct, e importación de la carta con IA.

## Arquitectura

```mermaid
flowchart LR
    subgraph U["Quién lo usa"]
      C["Cliente<br/>web, QR y widget"]
      S["Sala y cocina<br/>en tablet"]
      D["Dueño<br/>en su panel"]
    end
    A["App React + TypeScript<br/>PWA en Vercel"]
    subgraph SB["Supabase"]
      DB[("PostgreSQL<br/>133 tablas · RLS")]
      RT["Tiempo real"]
      EF["38 Edge Functions"]
    end
    X["Stripe Connect · WhatsApp<br/>HubRise · Uber Direct<br/>GoHighLevel · VeriFactu"]
    K["Impresoras<br/>de cocina"]
    C & S & D --> A
    A <--> DB
    A <--> RT
    A --> EF
    EF --> X
    EF --> K
```

- **Una base de datos para todos los restaurantes, pero cada uno aislado:** las políticas RLS hacen que un local nunca pueda leer los datos de otro, aunque el fallo estuviera en la interfaz.
- **Todo lo que toca dinero o servicios externos va en Edge Functions** del servidor, nunca en el navegador: cobros, impresoras, WhatsApp e integraciones.
- **Sala y cocina se actualizan en tiempo real:** una comanda aparece en la pantalla de cocina en cuanto el camarero la manda.
- **Probado de punta a punta:** más de 750 pruebas unitarias con Vitest y 140 de punta a punta con Playwright.

## Cómo está organizado

```text
src/modules/            una carpeta por área del negocio (arquitectura por módulos)
  reservations/         motor de reservas, plano de mesas, turnos y no-shows
  orders/  printing/    comandas e impresión en cocina y barra
  menu/  qr/  offers/   carta, QR de mesa y promociones
  caja/  verifactu/     caja, facturas y envío a Hacienda
  customers/  reports/  clientes, informes y analítica
  integraciones/        WhatsApp, CRM, plataformas de reparto e IA
  superadmin/           alta y gestión de restaurantes
  shared/               kit de interfaz y utilidades comunes
supabase/
  migrations/           más de 340 migraciones: tablas, políticas y funciones
  functions/            Edge Functions: pagos, webhooks, integraciones e IA
  tests/                pruebas de la propia base de datos
e2e/                    pruebas de punta a punta
docs (*.md)             seguridad, pagos, VeriFactu, lanzamiento e incidentes
```

## Lenguajes y tecnologías

<p align="center"><img src="assets/lenguajes.png" alt="Reparto de lenguajes del código" width="100%"></p>

<sub>Casi la mitad es SQL porque la lógica más delicada (permisos, totales, reservas que no se pisan) vive en la propia base de datos.</sub>

| | |
| --- | --- |
| **Interfaz** | React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, PWA instalable |
| **Datos y servidor** | Supabase: PostgreSQL con seguridad por filas, Auth, Storage, Realtime y Edge Functions en Deno |
| **Pagos y facturas** | Stripe Connect, depósitos y garantías con tarjeta, Redsys y MONEI, VeriFactu |
| **Integraciones** | WhatsApp, GoHighLevel, HubRise (Glovo, Uber Eats, Just Eat), Uber Direct, Google, importación de la carta con IA |
| **Calidad** | Vitest, Playwright, guiones que recorren la web con un navegador de verdad, Sentry |
| **Despliegue** | Vercel con vista previa por rama; las funciones se despliegan aparte |

<p>
  <img src="https://img.shields.io/badge/React-121417?style=for-the-badge&logo=react&logoColor=white" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-121417?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-121417?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind-121417?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind">
  <img src="https://img.shields.io/badge/shadcn%20ui-121417?style=for-the-badge&logo=shadcnui&logoColor=white" alt="shadcn/ui">
  <img src="https://img.shields.io/badge/TanStack%20Query-121417?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query">
  <img src="https://img.shields.io/badge/Supabase-121417?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/PostgreSQL-121417?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Stripe-121417?style=for-the-badge&logo=stripe&logoColor=white" alt="Stripe">
  <img src="https://img.shields.io/badge/PWA-121417?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/Sentry-121417?style=for-the-badge&logo=sentry&logoColor=white" alt="Sentry">
  <img src="https://img.shields.io/badge/Vitest-121417?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest">
  <img src="https://img.shields.io/badge/Playwright-121417?style=for-the-badge" alt="Playwright">
  <img src="https://img.shields.io/badge/Vercel-121417?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel">
</p>

## Cómo se trabaja

- **Ramas con vista previa:** cada cambio se prueba en una URL de Vercel antes de pasar a producción.
- **Más de 750 pruebas unitarias y 140 de punta a punta,** más guiones que recorren las rutas públicas y las 19 pantallas del panel con un navegador real.
- **Documentación viva:** registro de errores con su causa, plan de incidentes, guía de pagos, de VeriFactu y de lanzamiento.
- **Cada fallo real deja una regla:** por ejemplo, la cocina recibe solo las unidades añadidas a una comanda, nunca la comanda entera repetida.

### Seguridad

- Seguridad por filas (RLS) en todas las tablas: un restaurante nunca ve los datos de otro.
- Las claves de pago y de terceros solo viven en el servidor, nunca en el navegador.
- CAPTCHA de Cloudflare en los formularios públicos y lista cerrada de orígenes que pueden llamar a las funciones.
- Los cobros van directos a la cuenta de cada restaurante con Stripe Connect.

## En cifras

<table>
  <tr>
    <td align="center" width="33%"><h1>133</h1><sub>tablas en Postgres, protegidas con 257 políticas RLS</sub></td>
    <td align="center" width="33%"><h1>38</h1><sub>Edge Functions: cobros, impresoras, integraciones</sub></td>
    <td align="center" width="33%"><h1>409</h1><sub>commits desde febrero de 2026</sub></td>
  </tr>
</table>

## Capturas

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Panel de Casa Lola, un restaurante de ejemplo: reservas de hoy, ocupación, ingresos y pedidos en vivo"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Plano de sala con las mesas por estado y la comanda abierta de la mesa 7"></td></tr>
  <tr><td align="center"><sub>Panel de Casa Lola, un restaurante de ejemplo: reservas de hoy, ocupación, ingresos y pedidos en vivo</sub></td><td align="center"><sub>Plano de sala con las mesas por estado y la comanda abierta de la mesa 7</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Pantalla de cocina con las comandas de sala, recogida y domicilio ordenadas por espera"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Informes: reservas por día, comensales por hora e ingresos"></td></tr>
  <tr><td align="center"><sub>Pantalla de cocina con las comandas de sala, recogida y domicilio ordenadas por espera</sub></td><td align="center"><sub>Informes: reservas por día, comensales por hora e ingresos</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Integraciones: WhatsApp, IA para la carta, Glovo y Uber Eats, cobros online y Google"></td></tr>
  <tr><td align="center"><sub>Integraciones: WhatsApp, IA para la carta, Glovo y Uber Eats, cobros online y Google</sub></td></tr>
</table>

<p align="center"><img src="assets/movil-6.jpg" alt="Carta por QR en el móvil del cliente, con fotos, precios, alérgenos y botón de añadir" width="300"><br><sub>Carta por QR en el móvil del cliente, con fotos, precios, alérgenos y botón de añadir</sub></p>

## Lo que aprendí

> Lo que rompe un SaaS no es el diseño, es el último tramo: el doble cobro, el pedido que no llega a cocina. Ahora reviso esos circuitos de punta a punta antes de dar nada por hecho.

## Licencia

© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).

---

<p align="center">
  <a href="https://portfolio-miguellcruzz.vercel.app"><b>Portfolio</b></a> ·
  <a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><b>LinkedIn</b></a> ·
  <a href="https://github.com/MiguellCruzz"><b>GitHub</b></a> ·
  <a href="mailto:miguel.digitaltech.ai@gmail.com"><b>Correo</b></a>
  <br><sub>Hecho por Miguel Cruz Ureña · Ingeniería Informática (Tecnologías de la Información), UCLM</sub>
</p>
