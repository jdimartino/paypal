# Bitácora de paypal

Registro cronológico y de solo anexado.

## 2026-03-17

- `dfb593a`: correcciones de compatibilidad con Safari en iOS.

## 2026-09-24

- `c39f0e8`: migración al proyecto compartido ingresos-gastos-pwa-2026 y actualización de configuración y gobernanza.
- `06b4360`: documentación de la eliminación de los proyectos anteriores y de su ventana de recuperación.

## 2026-10-26

- `9ef1f1a`: ajustes de inicio de sesión móvil, dominio de autenticación y persistencia local.

## 2026-12-16

- Auditoría local previa a la migración: Hosting conciliador-jdm y reglas e índices compartidos bajo la responsabilidad de IngresosYGastos.
- Estandarización de AGENTS.md y creación de esta bitácora de solo anexado.
- Se documenta que restore.sh modifica el estado Git; no se ejecuta, despliega ni hace push.

## 2026-12-29

- Corrección local de la UI: `public/tailwind.css` generado con Tailwind 3.4.17 a partir de `public/index.html`, regla de ocultamiento independiente de Tailwind y dimensiones de 24 × 24 del logo de Google. Se conservaron los puntos de corte de las etiquetas y la lógica de autenticación.
- Verificados los scripts inline, las transiciones de autenticación simuladas y las utilidades CSS. Pendiente validación en navegador móvil; sin commit, push ni despliegue.
