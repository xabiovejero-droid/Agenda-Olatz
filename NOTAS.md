# Agenda de Olatz — Notas

Prototipo de agenda de escritorio para Olatz (autónoma: trabajos sueltos, festivales, productoras). Sin horarios ni festivos fijos: empieza vacía.

- **Archivo:** `index.html` (todo en uno). Se abre con doble clic en Chrome o Edge.
- **Datos:** solo en ese ordenador, dentro del navegador. ⚙ → Guardar copia / Recuperar copia.

## Qué hace

- Los 12 meses del año en rejilla; flechas para cambiar de año; botón Hoy.
- Pulsar un día lo muestra a la derecha. Arrastrar de un día a otro apunta varios días seguidos.
- Cada evento: qué es, tipo (Trabajo, Festival, Vacaciones, Recordatorio, Personal, Otro), desde–hasta, hora, lugar o cliente, notas y, en trabajos y festivales, estado de cobro.
- Panel lateral: el día elegido, próximos 30 días, resumen del año (días trabajando, vacaciones, trabajos, pendientes de cobro) y buscador.

## Móvil

- En pantallas estrechas los meses van uno debajo de otro y el día elegido queda fijo abajo, como una bandeja.
- En el móvil no se puede arrastrar: para varios días se apunta el evento y se cambia el «Hasta».
- Para tenerla en el móvil hay que publicarla (GitHub Pages, igual que la de Naty): crear un repositorio nuevo,
  subir `index.html`, `manifest.webmanifest`, `sw.js`, `icono-192.png`, `icono-512.png`, y activar Pages.
  Luego en Chrome del móvil: ⋮ → Instalar aplicación. En el ordenador, desde Edge o Chrome también se puede instalar.
- **El móvil y el ordenador no comparten datos:** cada uno guarda lo suyo. Para pasar de uno a otro: Guardar copia / Recuperar copia.

## Ideas para más adelante

- Plazos de impuestos de autónoma (IVA y IRPF trimestrales) como recordatorios.
- Importe por trabajo y total facturado / por cobrar.
- Avisos en pantalla el día anterior.
- Que móvil y ordenador tengan los mismos datos (necesitaría guardarlos en internet).
