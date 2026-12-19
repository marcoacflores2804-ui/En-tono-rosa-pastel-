# En Tono Rosa Pastel

Sistema web de pedidos y administración para la crepería.

## Requisitos
- Node.js 20+
- PostgreSQL
- Variables de entorno: DATABASE_URL y SESSION_SECRET

## Desarrollo
```bash
npm install
DATABASE_URL=postgres://... SESSION_SECRET=una-clave-larga npm start
```

Al iniciar por primera vez, abre la app y crea la cuenta de jefe. Solo se permite la configuración inicial si no existe ningún usuario.

## Módulos
- Pedidos y tickets imprimibles desde Chrome/Android.
- Hasta 4 usuarios: 1 jefe y hasta 3 empleados.
- Turnos de empleados y nómina a $300 por turno cerrado.
- Inventario con unidades, costos unitarios, stock mínimo, compras, consumos y mermas.
- Recetas por producto para calcular costos y descontar existencias automáticamente.
- Apertura/cierre de caja y diferencias de efectivo.
- Gastos, ventas, utilidad estimada y cálculo del 30% de utilidad neta para el dueño.
- Registro de auditoría y cancelaciones solo por el jefe.

## Configuración necesaria antes de operar
1. Crear la cuenta del jefe en el primer acceso.
2. Crear las cuentas de los dos empleados.
3. Registrar cada ingrediente, su unidad, existencia, stock mínimo y costo por unidad.
4. Capturar recetas con cantidades exactas de cada ingrediente por producto.
5. Cargar la dirección y el logo desde Configuración.
6. Emparejar la impresora térmica con el dispositivo y probar la impresión.

## Advertencias contables
Los reportes dependen de que se capturen todas las compras, gastos y recetas. No se debe interpretar una receta sin ingredientes registrados como costo cero definitivo. La app es una herramienta operativa, no sustituye contabilidad fiscal. El corte de caja considera únicamente ventas registradas como efectivo; tarjeta y transferencia no se suman al efectivo contado.
