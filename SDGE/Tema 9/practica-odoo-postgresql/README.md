# Práctica: análisis de datos de Odoo 20 con pgAdmin

**2.º DAM · Sistemas de Gestión Empresarial · 120 minutos · Individual**

## Índice
- [Preparación](#preparación)
- [Bloque 1: exploración](#bloque-1-exploración)
- [Bloque 2: contactos](#bloque-2-contactos)
- [Bloque 3: recursos humanos](#bloque-3-recursos-humanos)
- [Bloque 4: productos y ventas](#bloque-4-productos-y-ventas)
- [Bloque 5: informes](#bloque-5-informes)
- [Bloque 6: reto final](#bloque-6-reto-final)
- [Entrega](#entrega)

## Preparación

Trabajas como analista de una empresa que utiliza Odoo. Tu misión es extraer información útil directamente de PostgreSQL y contrastarla con el ERP.

- Odoo: http://localhost:8069
- pgAdmin: http://localhost:5050
- Acceso a pgAdmin: `admin@example.com` / `PgAdmin2026` (credenciales del laboratorio).
- En pgAdmin: Servers → Register → Server. Nombre: Odoo local. En Connection: Host `db`, Port `5432`, Maintenance database `postgres`, Username `odoo`, Password `OdooDB2026`.
- Abre Databases → empresa_odoo → Query Tool. Si tu base tiene otro nombre, selecciona el correspondiente.
- Comprueba en Odoo que están instaladas las aplicaciones Contactos, Empleados y Ventas. Si faltan Empleados o Ventas, instálalas desde Aplicaciones antes de iniciar la práctica, con autorización del profesor. Los datos demo pueden variar o faltar en algún módulo.

### Normas

Solo consultas SELECT. No ejecutar INSERT, UPDATE, DELETE, DROP, ALTER ni TRUNCATE. Para cada ejercicio ejecuta la consulta dentro de una transacción de solo lectura (selecciona y ejecuta el bloque completo):

```sql
BEGIN READ ONLY;
SELECT current_database();
ROLLBACK;
```

Sustituye el SELECT por tu consulta. Si aparece un error, ejecuta `ROLLBACK;` antes de continuar. No confundas el nombre de una tabla con el nombre del modelo de Odoo. Por ejemplo, `res.partner` suele corresponder a `res_partner`. Algunos campos traducibles pueden almacenarse como JSONB. Comprueba los tipos antes de filtrar texto.

## Bloque 1: exploración
**15 minutos · Ejercicios 1–3**

1. Identifica la base de datos activa, el usuario SQL y la versión de PostgreSQL.
2. Lista las tablas del esquema `public` ordenadas alfabéticamente. Cuenta cuántas existen. Localiza `res_partner`, `res_users`, `hr_employee`, `hr_department`, `product_template`, `sale_order` y `sale_order_line`. Anota cuáles faltan.
3. Consulta `information_schema.columns` para conocer las columnas y tipos de `res_partner`, `hr_employee` y `product_template`. Identifica claves y posibles relaciones. Consulta también las columnas de `sale_order` y `sale_order_line` antes del bloque 4.

Pista inicial:
```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'res_partner';
```

## Bloque 2: contactos
**20 minutos · Ejercicios 4–6**

4. Muestra los primeros 15 contactos activos con identificador, nombre, correo y ciudad, ordenados por nombre e identificador. Localiza uno en Contactos de Odoo.
5. Lista las empresas activas con correo informado. Distingue empresas de personas mediante `is_company`. ¿Por qué un contacto no es necesariamente un cliente?
6. Agrupa los contactos activos por país, incluyendo aquellos sin país asignado. Muestra el nombre del país y el número de contactos. Ordena de mayor a menor. Investiga cómo obtener el nombre si el campo es JSONB.

## Bloque 3: recursos humanos
**25 minutos · Ejercicios 7–9**

7. Lista empleados activos con su departamento, incluyendo los empleados sin departamento. Ordena por departamento y nombre.
8. Obtén todos los departamentos y el número de empleados activos de cada uno, incluyendo departamentos vacíos. Identifica el departamento con mayor plantilla.
9. Muestra cada empleado activo y su responsable directo, incluyendo empleados sin responsable. Utiliza una unión de la tabla consigo misma. Comprueba dos registros en Odoo y explica por qué se usa LEFT JOIN.

Si no existen tablas de RRHH, avisa al profesor. Como alternativa, realiza las mismas operaciones con contactos: contacto y país; países y número de contactos activos; contacto y empresa matriz (`parent_id`).

## Bloque 4: productos y ventas
**30 minutos · Ejercicios 10–13**

10. Lista los 10 productos activos de mayor precio de venta (`list_price`) con su categoría. No confundas plantilla de producto con variante. Si el nombre es JSONB, extrae español o inglés.
11. Lista los pedidos de venta con referencia, fecha, cliente, estado, importe total y moneda. Incluye presupuestos y pedidos confirmados, y explica la diferencia observada en el campo `state`.
12. Elige un pedido real de la consulta anterior. Muestra sus líneas comerciales con producto, cantidad, precio unitario y subtotal. Excluye notas y secciones mediante `display_type IS NULL` si existe. Contrasta los datos con el pedido en Odoo.
13. Calcula el subtotal acumulado por producto (variante) y moneda en pedidos confirmados. Ordena de mayor a menor dentro de cada moneda. Explica por qué no deben sumarse importes de monedas distintas ni confundirse pedidos con facturas cobradas.

Si no hay pedidos confirmados, conserva la consulta y explica el resultado vacío. Puedes repetirla con presupuestos, indicando claramente que son importes presupuestados. Si faltan las tablas de ventas, solicita instalar el módulo o realiza como alternativa un listado de productos por categoría y estadísticas de precios.

## Bloque 5: informes
**20 minutos · Ejercicios 14–16**

14. Calcula por estado y moneda el número de pedidos, importe total y promedio del importe total. Redondea a dos decimales.
15. Identifica clientes con al menos dos pedidos confirmados. Muestra cliente, moneda, número de pedidos e importe acumulado. Usa HAVING. Si no hay coincidencias, explica por qué y prueba el umbral de un pedido.
16. Elabora un informe mensual de pedidos confirmados: mes, moneda, número de pedidos e importe total. Usa `date_trunc`. Explica qué periodo cubren los datos y por qué no equivale a ingresos contables.

## Bloque 6: reto final
**10 minutos · Ejercicio 17**

La dirección solicita conocer los tres clientes con mayor importe de pedidos confirmados en una moneda concreta. Construye la consulta sin ayuda, muestra los resultados y comprueba uno de los pedidos de un cliente en Odoo. Si no hay confirmados, usa presupuestos y cambia el título del informe. Si no hay ventas, presenta las tres categorías con más productos activos.

## Entrega

Entrega un archivo `consultas.sql` con los 17 ejercicios numerados y comentados, y un breve informe con cuatro evidencias: exploración del esquema, departamentos, líneas de pedido y reto final (o sus alternativas). Incluye una explicación de dos relaciones entre tablas y de las diferencias entre datos SQL y lo mostrado por Odoo. No incluyas contraseñas ni datos personales reales.

**Criterios orientativos:** SQL correcto 50 %, interpretación 25 %, contraste con Odoo 15 %, presentación y seguridad 10 %.
