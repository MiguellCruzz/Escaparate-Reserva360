<p align="center">
  <img src="assets/banner.jpg" alt="Reserva360: SaaS para restaurantes" width="100%">
</p>

<p align="center">
<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-estado-oscuro.png"><img src="assets/ui-estado-claro.png" alt="Estado: A punto de lanzar" height="44"></picture>
&nbsp;
<a href="https://sistema-reservas-chi.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-web-oscuro.png"><img src="assets/ui-boton-web-claro.png" alt="Ver la web" height="44"></picture></a>
&nbsp;
<a href="https://miguellcruzz.github.io/Escaparate-Reserva360/assets/recorrido.mp4"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-video-oscuro.png"><img src="assets/ui-boton-video-claro.png" alt="Ver el vídeo" height="44"></picture></a>
&nbsp;
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-oscuro.png"><img src="assets/ui-boton-portfolio-claro.png" alt="Portfolio" height="44"></picture></a>
</p>

> [!IMPORTANT]
> **Esto es un escaparate.** El código de Reserva360 es privado. Aquí está todo lo demás: para qué sirve, cómo está hecho, cómo está organizado, con qué tecnologías, capturas y un vídeo. Si estás en un proceso de selección y quieres ver el código, [escríbeme](mailto:miguel.digitaltech.ai@gmail.com) y te doy acceso.

<p align="center">
  <img src="assets/mockup.jpg" alt="Reserva360 en el escritorio y en el móvil" width="100%">
</p>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-que-oscuro.png"><img src="assets/ui-titulo-que-claro.png" alt="Qué es" width="100%"></picture>

**Reserva360** · SaaS para restaurantes. Reservas, sala, comandas, cocina, carta con QR, caja y facturación en una sola herramienta.

<img src="assets/ui-ficha.png" alt="Mi papel: Fundador y único desarrollador. Cuándo: Febrero 2026 – hoy. Contexto: Proyecto propio. Estado: A punto de lanzar." width="100%">

**El problema.** Un restaurante pequeño paga varias herramientas que no se hablan entre sí: una para reservas, otra para la carta con QR, otra para cobrar y otra para facturar. Quería una sola, que el dueño pudiera poner en marcha en una tarde.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-para-oscuro.png"><img src="assets/ui-titulo-para-claro.png" alt="Para qué sirve" width="100%"></picture>

<img src="assets/ui-para-que.png" alt="El restaurante: Lleva reservas, sala, comandas, cocina, carta, caja, facturas y clientes desde un solo panel, en el ordenador o en la tablet. Sus clientes: Reservan desde la web del local, un widget o el QR de la mesa, piden desde el móvil y pagan online. Las agencias: Gestionan varios restaurantes y los conectan con su CRM y sus asistentes de voz por API." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-video-oscuro.png"><img src="assets/ui-titulo-video-claro.png" alt="En vídeo" width="100%"></picture>

<p align="center">
  <a href="https://miguellcruzz.github.io/Escaparate-Reserva360/assets/recorrido.mp4"><img src="assets/recorrido.gif" alt="Recorrido por Reserva360" width="100%"></a>
  <br>
  <sub>Recorrido de medio minuto. <a href="https://miguellcruzz.github.io/Escaparate-Reserva360/assets/recorrido.mp4">Ver el vídeo en alta calidad</a>.</sub>
</p>

> [!NOTE]
> Todas las capturas usan un restaurante de ejemplo, Casa Lola, con datos inventados.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-hice-oscuro.png"><img src="assets/ui-titulo-hice-claro.png" alt="Qué hice" width="100%"></picture>

- **Multi-restaurante de verdad:** cada local tiene su espacio, su marca y sus colores, y la base de datos lo impone con seguridad por filas (RLS) en todas las tablas.
- **Reservas con plano de mesas y turnos.** La mesa queda guardada diez minutos mientras el cliente termina de reservar.
- **Comandas en tiempo real** que salen por las impresoras de cocina, y pedidos desde el QR de la mesa.
- **Cobros con Stripe** que van directos a la cuenta del restaurante, y facturas con el envío a VeriFactu (Hacienda) ya preparado.
- **Integraciones** con GoHighLevel, HubRise, WhatsApp y Uber Direct, e importación de la carta con IA.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-arq-oscuro.png"><img src="assets/ui-titulo-arq-claro.png" alt="Arquitectura" width="100%"></picture>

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

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-org-oscuro.png"><img src="assets/ui-titulo-org-claro.png" alt="Cómo está organizado" width="100%"></picture>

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

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-tec-oscuro.png"><img src="assets/ui-titulo-tec-claro.png" alt="Tecnologías" width="100%"></picture>

<img src="assets/lenguajes.png" alt="Lenguajes del código: TypeScript 48,7 %, SQL 48,3 %, JavaScript 2,7 %, Otros 0,3 %" width="100%">

<sub>Casi la mitad es SQL porque la lógica más delicada (permisos, totales, reservas que no se pisan) vive en la propia base de datos.</sub>

<img src="assets/ui-tecnologias.png" alt="Con qué está hecho: React, TypeScript, Vite, Tailwind, shadcn/ui, TanStack Query, Supabase, PostgreSQL, Stripe, PWA, Sentry, Vitest, Playwright, Vercel. Interfaz: React, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, PWA instalable. Datos y servidor: Supabase: PostgreSQL con seguridad por filas, Auth, Storage, Realtime y Edge Functions en Deno. Pagos y facturas: Stripe Connect, depósitos y garantías con tarjeta, Redsys y MONEI, VeriFactu. Integraciones: WhatsApp, GoHighLevel, HubRise (Glovo, Uber Eats, Just Eat), Uber Direct, Google, importación de la carta con IA. Calidad: Vitest, Playwright, guiones que recorren la web con un navegador de verdad, Sentry. Despliegue: Vercel con vista previa por rama; las funciones se despliegan aparte." width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-trabajo-oscuro.png"><img src="assets/ui-titulo-trabajo-claro.png" alt="Cómo se trabaja" width="100%"></picture>

- **Ramas con vista previa:** cada cambio se prueba en una URL de Vercel antes de pasar a producción.
- **Más de 750 pruebas unitarias y 140 de punta a punta,** más guiones que recorren las rutas públicas y las 19 pantallas del panel con un navegador real.
- **Documentación viva:** registro de errores con su causa, plan de incidentes, guía de pagos, de VeriFactu y de lanzamiento.
- **Cada fallo real deja una regla:** por ejemplo, la cocina recibe solo las unidades añadidas a una comanda, nunca la comanda entera repetida.

**Seguridad**

- Seguridad por filas (RLS) en todas las tablas: un restaurante nunca ve los datos de otro.
- Las claves de pago y de terceros solo viven en el servidor, nunca en el navegador.
- CAPTCHA de Cloudflare en los formularios públicos y lista cerrada de orígenes que pueden llamar a las funciones.
- Los cobros van directos a la cuenta de cada restaurante con Stripe Connect.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-cifras-oscuro.png"><img src="assets/ui-titulo-cifras-claro.png" alt="En cifras" width="100%"></picture>

<img src="assets/ui-cifras.png" alt="133 tablas en Postgres, protegidas con 257 políticas RLS · 38 Edge Functions: cobros, impresoras, integraciones · 409 commits desde febrero de 2026" width="100%">

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-capturas-oscuro.png"><img src="assets/ui-titulo-capturas-claro.png" alt="Capturas" width="100%"></picture>

<table>
  <tr><td width="50%"><img src="assets/captura-1.jpg" alt="Panel de Casa Lola, un restaurante de ejemplo: reservas de hoy, ocupación, ingresos y pedidos en vivo"></td><td width="50%"><img src="assets/captura-2.jpg" alt="Plano de sala con las mesas por estado y la comanda abierta de la mesa 7"></td></tr>
  <tr><td align="center"><sub>Panel de Casa Lola, un restaurante de ejemplo: reservas de hoy, ocupación, ingresos y pedidos en vivo</sub></td><td align="center"><sub>Plano de sala con las mesas por estado y la comanda abierta de la mesa 7</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-3.jpg" alt="Pantalla de cocina con las comandas de sala, recogida y domicilio ordenadas por espera"></td><td width="50%"><img src="assets/captura-4.jpg" alt="Informes: reservas por día, comensales por hora e ingresos"></td></tr>
  <tr><td align="center"><sub>Pantalla de cocina con las comandas de sala, recogida y domicilio ordenadas por espera</sub></td><td align="center"><sub>Informes: reservas por día, comensales por hora e ingresos</sub></td></tr>
  <tr><td width="50%"><img src="assets/captura-5.jpg" alt="Integraciones: WhatsApp, IA para la carta, Glovo y Uber Eats, cobros online y Google"></td><td width="50%"><img src="assets/ui-movil.jpg" alt="Carta por QR en el móvil del cliente, con fotos, precios, alérgenos y botón de añadir"></td></tr>
  <tr><td align="center"><sub>Integraciones: WhatsApp, IA para la carta, Glovo y Uber Eats, cobros online y Google</sub></td><td align="center"><sub>Carta por QR en el móvil del cliente, con fotos, precios, alérgenos y botón de añadir</sub></td></tr>
</table>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-titulo-aprendi-oscuro.png"><img src="assets/ui-titulo-aprendi-claro.png" alt="Lo que aprendí" width="100%"></picture>

<img src="assets/ui-aprendi.png" alt="Lo que aprendí: Lo que rompe un SaaS no es el diseño, es el último tramo: el doble cobro, el pedido que no llega a cocina. Ahora reviso esos circuitos de punta a punta antes de dar nada por hecho." width="100%">

<br>

<a href="https://portfolio-miguellcruzz.vercel.app"><img src="assets/ui-pie.png" alt="Miguel Cruz · Escaparate de Reserva360 · miguel.digitaltech.ai@gmail.com" width="100%"></a>

<p align="center">
<a href="https://portfolio-miguellcruzz.vercel.app"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-portfolio-lleno-oscuro.png"><img src="assets/ui-boton-portfolio-lleno-claro.png" alt="Portfolio" height="44"></picture></a>
&nbsp;
<a href="https://www.linkedin.com/in/miguellcruzz-7b6874378"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-linkedin-oscuro.png"><img src="assets/ui-boton-linkedin-claro.png" alt="LinkedIn" height="44"></picture></a>
&nbsp;
<a href="https://github.com/MiguellCruzz"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-github-oscuro.png"><img src="assets/ui-boton-github-claro.png" alt="GitHub" height="44"></picture></a>
&nbsp;
<a href="mailto:miguel.digitaltech.ai@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/ui-boton-correo-oscuro.png"><img src="assets/ui-boton-correo-claro.png" alt="Correo" height="44"></picture></a>
</p>

<div align="center">

<sub>© 2026 Miguel Cruz Ureña. **Todos los derechos reservados.** Las imágenes, el vídeo y los textos de este repositorio no se pueden copiar ni reutilizar sin permiso. Más detalles en [`LICENSE`](LICENSE).</sub>

</div>
