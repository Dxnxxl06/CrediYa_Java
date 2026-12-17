# CrediYa

Sistema de consola en Java para administrar **préstamos**: registra clientes y empleados, otorga créditos con interés y cuotas, controla pagos y genera reportes. Los datos viven en MySQL y el acceso se hace con **JDBC y el patrón DAO**.

## Qué hace

- **Tres roles** con menús distintos: `ADMIN`, `EMPLEADO` y `CLIENTE`.
- **Clientes y empleados:** alta, búsqueda por ID, documento o nombre, listado y actualización.
- **Préstamos:** creación con monto, interés y número de cuotas (calcula el valor de la cuota), estados `ACTIVO`, `VENCIDO` y `PAGADO`.
- **Pagos:** registro de pagos y consulta del historial por préstamo.
- **Reportes:** préstamos activos, préstamos vencidos, clientes morosos y pagos por período.

## Arquitectura

```
src/main/java/com/crediya/
├── vista/        Menús de consola por rol (MenuPrincipal, MenuAdmin, MenuEmpleado, MenuCliente, MenuReportes)
├── servicio/     Reglas de negocio (autenticación, préstamos, pagos, reportes)
├── dao/          Acceso a datos con JDBC (una clase DAO por tabla) y ConexionDB
├── modelo/       Entidades y enums (EstadoPrestamo, TipoUsuario)
└── utilidades/   Validaciones, fechas y manejo de archivos
```

El esquema de la base de datos está versionado en [`crediya_db.sql`](crediya_db.sql) (usuarios, empleados, clientes, préstamos y pagos, con llaves foráneas y auditoría de creación/modificación).

## Cómo ejecutarlo

Requisitos: **JDK 17+**, **Maven** y **MySQL 8**.

```bash
# 1. Crear la base de datos (borra y recrea crediya_db)
mysql -u root -p < crediya_db.sql

# 2. Configurar la conexión
export CREDIYA_DB_URL="jdbc:mysql://localhost:3306/crediya_db?useSSL=false&serverTimezone=UTC"
export CREDIYA_DB_USER="root"
export CREDIYA_DB_PASSWORD="tu_contraseña"

# 3. Ejecutar
mvn compile exec:java -Dexec.mainClass=com.crediya.Main
```

Si no defines las variables, usa `localhost:3306`, usuario `root` y contraseña vacía. Desde el menú principal puedes crear la primera cuenta de administrador.

## Limitaciones conocidas

Es un proyecto de aprendizaje y hay cosas que **no haría igual en producción**:

- Las contraseñas se guardan y comparan **en texto plano**. El siguiente paso es usar BCrypt.
- No tiene pruebas automatizadas.
- Usa una sola conexión compartida en lugar de un pool.

Para ver cómo resuelvo autenticación, roles y pruebas en una API, revisa [Ferreteria-app](https://github.com/Dxnxxl06/Ferreteria-app).

## Tecnologías

Java 17 · JDBC · MySQL · Maven · Programación orientada a objetos
