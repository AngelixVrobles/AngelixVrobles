<div align="center">

<img src="assets/hero.svg?v=5" alt="Angelix Vásquez R., desarrollador full-stack: web, móvil y escritorio. Siete proyectos en producción para clientes de legal-tech, fintech, agro y construcción." width="100%">

</div>

<br>

Hago aplicaciones web, móviles y de escritorio, y las llevo hasta producción. Las que hoy usan mis clientes cubren gestión patrimonial, expedientes jurídicos, compras de obra, un sitio B2B, reclutamiento de conductores y control avícola.

En web uso React, Next.js, TypeScript, Prisma y PostgreSQL; en Android, Kotlin, Jetpack Compose y Room; y en escritorio, Tauri 2 con Rust y SQLite. Cuando el proyecto lo permite, prefiero que sea local-first: los datos se quedan en el dispositivo y la app funciona sin internet.

## Proyectos

Cuando el código es del cliente, enlazo a una vitrina pública con capturas y la arquitectura.

<table width="100%">
<tr>
<td valign="top">

<a href="https://github.com/AngelixVrobles/Finanzas-showcase"><img src="https://raw.githubusercontent.com/AngelixVrobles/Finanzas-showcase/main/screenshots/dashboard.png" alt="Panel de VAULT con portafolio, renta fija, flujo de intereses y alertas" width="100%"></a>

### VAULT

Aplicación de escritorio para macOS que reúne el patrimonio completo de un cliente: inversiones en EE.UU. y RD, certificados, bonos, inmuebles, fincas y flujo de caja.

Nada se guarda en un servidor. La base de datos va cifrada con SQLCipher, los adjuntos con AES-256-GCM, y la clave maestra vive en el Llavero de macOS.

Tauri 2, React 19, Rust, TypeScript, SQLCipher y Tailwind v4.

[Ver la vitrina](https://github.com/AngelixVrobles/Finanzas-showcase)

</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="50%" valign="top">

### AviControl

PWA para engordadores de pollo Cobb 500: registro diario, muestreo de peso, conversión alimenticia, precio mínimo de venta y el mejor día para vender, con la cuenta de cada socio. Se instala en el teléfono y funciona sin internet, con los datos guardados en el propio dispositivo.

React, TypeScript, Dexie y Tailwind.

[Abrir la app](https://avi-control.vercel.app) o [ver el código](https://github.com/AngelixVrobles/AviControl).

</td>
<td width="50%" valign="top">

### Facturas de Proyectos

PWA que saca del papel y del WhatsApp las compras de una constructora: órdenes de compra, facturas por obra, conduces y pagos, cada uno con su PDF y su Excel. Lee el QR de la factura electrónica de la DGII, cruza orden, conduce y factura antes de pagar, y funciona sin internet.

JavaScript, IndexedDB, Supabase, Claude API y Playwright.

[Abrir la app](https://angelixvrobles.github.io/Facturas/) o [ver el código](https://github.com/AngelixVrobles/Facturas).

</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="50%" valign="top">

### JK APEX Supply Group

Sitio corporativo B2B para un proveedor de suministros al gobierno y al comercio, con design tokens, accesibilidad, SEO y dominio propio. El código es público, así que es la forma más directa de ver cómo trabajo de principio a fin.

HTML, CSS y JavaScript escritos a mano, sin frameworks.

[Visitar el sitio](https://apexsupplygroupcom.com) o [ver el código](https://github.com/AngelixVrobles/JKAPEX).

</td>
<td width="50%" valign="top">

### AlexYah Transportation

Plataforma de reclutamiento de conductores para transporte escolar en EE.UU.: sitio corporativo, postulación con carga de documentos, ATS por etapas y alertas de cumplimiento. Cubre todo el proceso, de la postulación a la contratación, y mantiene bajo control los 15 documentos de cada conductor.

Node.js, Express y JWT.

[Visitar el sitio](https://www.alexyah.com) o [ver la vitrina](https://github.com/AngelixVrobles/AlexYah-showcase).

</td>
</tr>
</table>

<table width="100%">
<tr>
<td width="50%" valign="top">

### Sistema Legal

Plataforma para bufetes que une la biblioteca jurídica y la gestión de expedientes en una sola herramienta, para que el despacho deje de buscar y archivar a mano.

Next.js, Prisma y PostgreSQL.

[Ver la vitrina](https://github.com/AngelixVrobles/Sistema-Legal-showcase)

</td>
<td width="50%" valign="top">

### Expedientes Legales

Gestión de expedientes white-label: una sola base de código atiende a varios despachos, cada uno con su marca y sus datos aislados, y se despliega con Docker.

Next.js, Prisma y Docker.

[Ver la vitrina](https://github.com/AngelixVrobles/Expedientes-showcase)

</td>
</tr>
</table>

También hice [RegJugadores](https://github.com/AngelixVrobles/RegJugadores), una app Android nativa con Kotlin, Jetpack Compose y Room.

Disponible para proyectos nuevos de web, móvil y escritorio.
