# **Práctica 0 – Instalación**
#### 1. ¿Qué es PostgreSQL?
PostgreSQL, comúnmente pronunciado "post-GRES", es una base de datos de código abierto con una sólida reputación por su confiabilidad, flexibilidad y soporte de estándares técnicos abiertos.  
PostgreSQL admite tipos de datos relacionales y no relacionales. Esto lo convierte en una de las bases de datos relacionales más compatibles, estables y maduras disponibles en la actualidad.

Originalmente desarrollado en 1986 como seguimiento de INGRES (un proyecto de base de datos relacional SQL de código abierto que comenzó a principios de la década de 1970), POSTGRES, ahora conocido como PostgreSQL, fue una creación de Michael Stonebraker, profesor de ciencias de la computación en Berkeley. En 1994, el proyecto añadió soporte para SQL y, poco después, surgió PostgreSQL.

Hoy en día, PostgreSQL sigue evolucionando, mantenido por un equipo mundial que se apasiona por mejorar regularmente este proyecto de base de datos libre y de código abierto.
#### 2. Documente el proceso de instalación de postgresql
1. Diríjase al sitio oficial de instalación PostgreSQL: [https://www.enterprisedb.com/downloads/postgres-postgresql-downloads](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
2. Descargue el paquete según su sistema operativo
   
   ![](assets/Pasted%20image%2020261124210009.png)
1. Ejecute el instalador con permisos de administrador
2. Continúa con la instalación
   
   ![](assets/Pasted%20image%2020261124210039.png)
1. Ruta de instalación
   
   ![](assets/Pasted%20image%2020261124210053.png)
1. Selección de componentes
   ![](assets/Pasted%20image%2020261124210123.png)
2. Directorio de datos: **C:\Program Files\PostgreSQL\18\data**
   ![](assets/Pasted%20image%2020261124210135.png)
3. Crea la contraseña de postgres
   ![](assets/Pasted%20image%2020261124210142.png)
4. Dejar el puerto predeterminado: 5432
5. Dejar opciones avanzadas en default y darle continuar
6. Termine la instalación de PostgreSQL

#### 3. Inicia pgAdmin

#### 4. Selecciona el servidor e introduce la contraseña, presiona ok
![](assets/Pasted%20image%2020261124210635.png)
#### 5. Abre la línea de comandos, ubica la carpeta de binarios de postgresql
![](assets/Pasted%20image%2020261124210648.png)

#### 6. ¿Cuál es el comando para conectarse al servidor postgresql? Muestra los parámetros con la ayuda
![](assets/Pasted%20image%2020261124210718.png)

#### 7. Ejecuta el comando psql en la línea de comando.
![](assets/Pasted%20image%2020261124210725.png)
#### 8. Cierra la línea de comandos. Habilita las variables de entorno del sistema operativo para ejecutar psql
![](assets/Pasted%20image%2020261124210733.png)

#### 9. Abre de nuevo la línea de comandos. Muestra los servicios que se están ejecutando en el sistema operativo con el comando TASKLIST. Filtra los servicios de postgresql
```shell
tasklist /FI "IMAGENAME eq postgres.exe"
```

![](assets/Pasted%20image%2020261124210742.png)

#### 10. Verifica que el puerto 5432 esté LISTENING en la línea de comandos
```shell
netstat -ano | findstr "5432"
```
![](assets/Pasted%20image%2020261124210916.png)
#### 11. Cual es el binario que sirve de herramienta para administrar los servicios de postgresql (iniciar, detener, reiniciar, ver el estado)
```shell
pg_ctl
```
![](assets/Pasted%20image%2020261124211005.png)
#### 12. Detenga el servidor desde la línea de comando
![](assets/Pasted%20image%2020261124211011.png)
#### 13. Verifique que se detuvo desde la línea de comando
![](assets/Pasted%20image%2020261124211022.png)

#### 14. Inicie el servicio desde la línea de comando
```shell
pg_ctl start -D "C:\Program Files\PostgreSQL\18\data”
```
![](assets/Pasted%20image%2020261124211056.png)
#### 15. Verifique el status desde la línea de comando
```shell
pg_ctl status -D "C:\Program Files\PostgreSQL\18\data"
```
![](assets/Pasted%20image%2020261124211119.png)
#### 16. Reinicie el servidor desde la línea de comando
```shell
pg_ctl restart -D "C:\Program Files\PostgreSQL\18\data"
```
![](assets/Pasted%20image%2020261124211152.png)
#### 17. Conéctese al servidor desde la línea de comandos
```shell
psql -h localhost -p 5432 -U postgres
```
![](assets/Pasted%20image%2020261124211213.png)
Usuario: postgres
Puerto: 5432
Host: localhost
#### 18. ¿Qué tipo de usuario es postgres?¿Cuáles son sus privilegios?¿Cuáles son las recomendaciones de seguridad?
El usuario postgres es el superusuario y administrador principal del clúster en PostgreSQL, equivalente a root en Linux.  
  
Posee privilegios absolutos sobre el motor: crea, modifica y elimina cualquier base de datos u objeto, gestiona roles y permisos a voluntad, ignora las políticas de seguridad a nivel de fila y puede interactuar con el sistema de archivos del servidor mediante extensiones o comandos del sistema operativo, eludiendo casi cualquier control interno de acceso.  
  
Por seguridad, nunca debe usarse en cadenas de conexión de aplicaciones, las cuales deben operar con usuarios dedicados de privilegios mínimos. Es indispensable bloquear su acceso remoto en pg_hba.conf limitándose a conexiones locales o sockets UNIX autenticados por peer, asignarle una contraseña robusta con cifrado scram-sha-256 si escucha en red interna, y registrar su actividad mediante herramientas de auditoría como pgaudit.

#### 19. ¿Cuáles otros roles se pueden crear y por qué?
En PostgreSQL se crean roles para aislar responsabilidades y aplicar el principio de mínimo privilegio, evitando exponer al superusuario.  
  
Los roles de aplicación cuentan con inicio de sesión y permisos limitados a consultas y escrituras puntuales en tablas específicas, impidiendo alteraciones estructurales si ocurre una inyección de código.  
  
Los roles de migración o despliegue poseen la propiedad de los esquemas para ejecutar cambios de estructura durante despliegues controlados sin requerir privilegios globales. Los roles de solo lectura restringen el acceso a consultas para herramientas de análisis o reportes, previniendo modificaciones accidentales de datos.  
  
Los roles de grupo se configuran sin inicio de sesión y actúan como plantillas de permisos heredables, agilizando la administración de accesos entre múltiples cuentas.  
  
Por último, los roles de monitoreo y mantenimiento aprovechan permisos predefinidos del sistema para tareas operativas y respaldos sin otorgar control absoluto sobre el motor.

#### 20. Pruebe el comando help, quit | exit, \q
![](assets/Pasted%20image%2020261124211419.png)
#### 21. Muestra el listado de roles
```shell
\du
```
![](assets/Pasted%20image%2020261124211447.png)

#### 22. Muestra todas las bases de datos
```shell
\l
```
![](assets/Pasted%20image%2020261124211454.png)

#### 23. Muestre todos los metacomandos
```shell
\?
```
![](assets/Pasted%20image%2020261124211502.png)

#### 24. Muestre las órdenes SQL
```shell
\h
```
![](assets/Pasted%20image%2020261124211509.png)
#### 25. Muestra los esquemas ¿Son todos?¿Cómo puedo ver los esquemas internos?
Con el comando **\dn** muestra sólo los comandos visibles dentro de la base de datos actual, según los privilegios

![](assets/Pasted%20image%2020261124211518.png)

Con **SELECT nspname FROM pg_namespace ORDER BY nspname;** se muestra todos los esquemas incluidos internos.

![](assets/Pasted%20image%2020261124211711.png)
#### 26. Conéctese a la base de datos postgres
```shell
psql -U postgres -d postgres -h localhost -p 5432
```
![](assets/Pasted%20image%2020261124211755.png)
#### 27. Muestra todos los objetos de cualquier esquema
```shell
\d *.*
```
![](assets/Pasted%20image%2020261124211828.png)
#### 28. Muestra las tablas de pg_catalog
```shell
\dt pg_catalog.*
```
![](assets/Pasted%20image%2020261124211856.png)
#### 29. Muestra la versión de postgres
```sql
SELECT version();
```
![](assets/Pasted%20image%2020261124211923.png)
#### 30. Muestre la fecha del servidor
```sql
SELECT CURRENT_DATE;
```
![](assets/Pasted%20image%2020261124211945.png)
#### 31. Muestre fecha y hora del servidor
```sql
SELECT NOW()
```
![](assets/Pasted%20image%2020261124212005.png)
#### 32. Muestre la zona horaria
```sql
SHOW timezone;
```
![](assets/Pasted%20image%2020261124212027.png)
#### 33. Muestre el usuario
```sql
SELECT current_user;
```
![](assets/Pasted%20image%2020261124212045.png)
#### 34. Muestre el puerto
```sql
SHOW port;
```
![](assets/Pasted%20image%2020261124212105.png)

#### 35. Muestra todas la variables del sistema
```sql
SHOW ALL;
```
![](assets/Pasted%20image%2020261124212132.png)

# Práctica 1 – Inicio de Sesión, Usuarios y Permisos

#### 1. Lee toda la documentación en:
https://www.postgresql.org/docs/current/index.html

#### 2. Guía detallada Prácticas recomendadas en SQL (Structured Query Language).

Investiga:

- Uso de mayúsculas y distinción entre mayúsculas y minúsculas
- Comillas simples o dobles o backticks
- Comentarios de una línea como recordatorios
- Comentarios de muchas líneas
- Nombres en snake_case para columnas, nombres de tablas y de la BD
- CamelCase para los nombres de las tablas????
- Sangría / Indentación
- Convenciones para los nombres de archivos: 202411061234_db_ejemplo
##### **Uso de mayúsculas y distinción entre mayúsculas y minúsculas**

Escribe las palabras reservadas en mayúsculas (SELECT, WHERE) y los identificadores en minúsculas, ya que PostgreSQL convierte todo lo que no esté entrecomillado a minúsculas automáticamente.

```sql
SELECT id, correo FROM usuarios;
```

##### **Comillas simples, comillas dobles y backticks**

Usa comillas simples exclusivamente para cadenas o fechas (`'activo'`) y nunca comillas dobles ni backticks (estos últimos marcan error de sintaxis en PostgreSQL).

```sql
SELECT * FROM ordenes WHERE estado = 'pagado';
```

##### **Comentarios de una línea**

Se declaran con dos guiones y un espacio (`--` ) para notas puntuales de diseño o lógica.

Ejemplo*:*

```sql
-- Comentario en una linea

```

##### **Comentarios de muchas líneas**

Se encierran entre `/*` y `*/` (los cuales admiten anidamiento en PostgreSQL) para documentar encabezados de migración o funciones extensas.

Ejemplo:

```sql
/* Comentario */

```

##### **Nombres en snake_case para columnas, tablas y base de datos**

Usa siempre sustantivos en minúsculas separados por guiones bajos para que sean legibles en `psql` y no requieran comillas en los catálogos.

```sql
CREATE TABLE pagos_recibidos (monto_total NUMERIC, creado_en TIMESTAMPTZ);
```

##### **¿CamelCase para los nombres de las tablas?**

No se debe usar: si no pones comillas se convertirá a minúsculas (`MiTabla` pasa a ser `mitabla`), y si lo fuerzas con comillas (`"MiTabla"`), te obligará a escribir comillas dobles en cada consulta posterior o fallará.

_Ejemplo:_ Usa `historial_clinico` en lugar de `HistorialClinico`.

##### **Sangría e indentación**

Mantén las cláusulas principales al margen izquierdo e indenta sus columnas y filtros con 2 o 4 espacios (evita tabuladores) para facilitar la lectura.

_Ejemplo:_

```sql
SELECT
    id,
    nombre
FROM usuarios
WHERE es_activo = TRUE;

```

##### **Convenciones para los nombres de archivos**

Nombra los scripts con una marca de tiempo fija `YYYYMMDDHHMM` seguida de la acción en `snake_case` para garantizar un orden de ejecución estricto en herramientas de migración y `psql -f`.

_Ejemplo:_ `202611042230_crear_tabla_clientes.sql`
#### 3. Inicie la sesión con el usuario postgres

```sh
psql -h localhost -p 5432 -U postgres
```

#### 4. Muestre la base de datos a la que el usuario tiene acceso
![](assets/Pasted%20image%2020261124213009.png)

#### 5. ¿Por qué hay BBDD instaladas? ¿Qué contienen? ¿Para qué sirven? Examen
Al inicializar un servidor en PostgreSQL, se generan automáticamente tres bases de datos por defecto. Estas no están pensadas para alojar proyectos directamente, sino que cumplen funciones de soporte técnico, conexión inicial y gestión de plantillas para la creación de futuros entornos.

| Base de datos | Descripción | Función en el sistema |
| :---- | :---- | :---- |
| **postgres** | Entorno de trabajo inicial | Actúa como el punto de acceso predeterminado para que los administradores ejecuten comandos, realicen pruebas o gestionen el servidor tras la instalación. |
| **template0** | Plantilla de respaldo inmutable | Conserva la estructura original e intacta de PostgreSQL. Se utiliza cuando se requiere generar una base de datos completamente limpia, libre de configuraciones previas o cambios locales. |
| **template1** | Plantilla base predeterminada | Es el molde estándar que el sistema clona por defecto cada vez que se ejecuta la orden de crear una nueva base de datos. A diferencia de template0, permite agregar objetos o extensiones para que se hereden automáticamente. |

#### 6. Conectate a la base de datos de postgres
```sh
psql -U postgres -h localhost
```
#### 7. Muestre las tablas de la base de datos pg_catalog
```sh
\dt pg_catalog.*
```
![](assets/Pasted%20image%2020261124213138.png)
#### 8. ¿En cuál tabla se almacenan los usuarios de la base de datos?
**pg_catalog.pg_authid**

#### 9. Recupera la estructura de la tabla del punto anterior

![](assets/Pasted%20image%2020261124213315.png)
#### 10. Recupera la tabla con todos sus campos
```sql
SELECT * FROM pg_catalog.pg_authid;
```
![](assets/Pasted%20image%2020261124213325.png)
#### 11. Recupera la tabla con las columnas: oid, rolname y rolpassword
```sql
SELECT oid, rolname, rolpassword FROM pg_catalog.pg_authid;
```
![](assets/Pasted%20image%2020261124213348.png)

#### 12. Cambia la contraseña del usuario postgres
![](assets/Pasted%20image%2020261124213357.png)

#### 13. Cierre e inicie sesión con la nueva contraseña

#### 14. Recupera los campos oid, rolname y rolpassword del usuario postgres
```sh
psql -h localhost -p 5432 -U postgress 
```

#### 15. ¿Cuál es el tipo de cifrado que utiliza postgresql para la columna password?¿Desde que versión está cifrada?
Actualmente, PostgreSQL utiliza por defecto SCRAM-SHA-256 (Salted Challenge Response Authentication Mechanism) para generar el hash de la columna de contraseñas (`rolpassword` en `pg_authid`).

#### 16. Crea un nuevo usuario con tu nickname y asigne una contraseña
![](assets/Pasted%20image%2020261124213450.png)
#### 17. Cierra e inicia sesión con tu nuevo usuario ¿Que pasó? ¿A qué se debe?
Me dio error debido a que no tengo ninguna base en mi nuevo usuario.  

![](data:image/png;base64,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)

#### 18. Inicie sesión con el usuario postgres, cree la BD NICKNAME, asigne la BD al usuario NICKNAME
![](assets/Pasted%20image%2020261124213519.png)
#### 19. Cierre sesión en postgres, inicie sesión con NICKNAME

#### 20. Recupere las bases de datos a las que tiene acceso.
![](assets/Pasted%20image%2020261124213526.png)

#### 21. ¿Qué diferencia hay entre usuario postgres y NICKNAME?
Que mi usuario no tiene acceso a todos los permisos que sí tiene el usuario postgres.
![](assets/Pasted%20image%2020261124213543.png)
#### 22. Cierra e inicia sesión con postgres, crea una base de datos con tu MATRICULA (sin z)
![](assets/Pasted%20image%2020261124213549.png)

#### 23. Visualiza las bases de datos del usuario postgres
![](assets/Pasted%20image%2020261124213554.png)

#### 24. Asigna los privilegios necesarios para que el usuario NICKNAME tenga permiso para visualizar, modificar y crear elementos en la base de datos MATRICULA
Permiso para conectarse a la base de datos:

```sql
GRANT CONNECT ON DATABASE s25018144 TO mt;
```

Permisos de uso y creación en el esquema public:

```sql
GRANT USAGE, CREATE ON SCHEMA public TO mt;
```

Permisos de lectura y escritura en todas las tablas y secuencias actuales:

```sql
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO mt;
GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO mt;
```

Permisos automáticos para tablas y secuencias que postgres cree en el futuro:

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO mt;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT USAGE, SELECT, UPDATE ON SEQUENCES TO mt;
```

#### 25. ¿Cuáles son los diferentes privilegios que se pueden asignar a un usuario sobre los objetos de la BD?
Los privilegios que se pueden asignar a un usuario sobre los distintos objetos de PostgreSQL son los siguientes:

* SELECT: Permite leer y consultar datos de tablas, vistas o secuencias.  
* INSERT: Permite agregar nuevas filas o registros a una tabla.  
* UPDATE: Permite modificar registros existentes en una tabla o actualizar el valor de una secuencia.  
* DELETE: Permite eliminar registros de una tabla.  
* TRUNCATE: Permite vaciar completamente una tabla de forma rápida.  
* REFERENCES: Permite crear restricciones de llave foránea (FOREIGN KEY) hacia una tabla o sus columnas.  
* TRIGGER: Permite asociar o crear disparadores (triggers) en una tabla.  
* USAGE: Permite utilizar secuencias (funciones como nextval) o atravesar y referenciar objetos dentro de un esquema.

* CREATE: Permite crear nuevos objetos dentro de un esquema (como tablas o índices) o crear esquemas dentro de una base de datos.  
* CONNECT: Permite al usuario iniciar sesión y conectarse a una base de datos.  
* TEMPORARY (o TEMP): Permite crear tablas temporales en la sesión activa dentro de la base de datos.  
* EXECUTE: Permite ejecutar o invocar funciones y procedimientos almacenados.  
* ALL PRIVILEGES: Comodín que asigna todos los privilegios aplicables al objeto de una sola vez.

#### 26. Cierre e inicie sesión con tu NICKNAME, muestra las bases de datos que puede visualizar el usuario
![](assets/Pasted%20image%2020261124213650.png)

#### 27. Intenta crear un segundo usuario llamado PRUEBA ¿Cuál es el mensaje?
![](assets/Pasted%20image%2020261124213656.png)

#### 28. Cierre sesión e inicie con el usuario postgres, crea el usuario PRUEBA y la base de datos UNIVERSIDAD
![](assets/Pasted%20image%2020261124213702.png)
#### 29. Asignar los privilegios necesarios para que el usuario PRUEBA puede ver la base de datos UNIVERSIDAD
![](assets/Pasted%20image%2020261124213707.png)

#### 30. Muestre los permisos del usuario PRUEBA
![](assets/Pasted%20image%2020261124213713.png)

#### 31. Cierra e inicia sesión con el usuario PRUEBA, visualiza las BD
![](assets/Pasted%20image%2020261124213718.png)
#### 32. Elimine los permisos o privilegios para el usuario PRUEBA
![](assets/Pasted%20image%2020261124213722.png)
#### 33. Cierre sesión e inicie con el usuario PRUEBA y muestre sus bases de datos
![](assets/Pasted%20image%2020261124213730.png)

#### 34. Elimine el usuario PRUEBA
![](assets/Pasted%20image%2020261124213734.png)
#### 35. Elimine la base de datos UNIVERSIDAD
![](assets/Pasted%20image%2020261124213741.png)

#### 36. ¿Cuáles son los comandos DML, DDL, DCL?

**1\. DDL (Data Definition Language \- Lenguaje de Definición de Datos)**

| Comando | Significado | Función | Ejemplo de uso |
| :---- | :---- | :---- | :---- |
| CREATE | Crear | Crea nuevos objetos en la base de datos (tablas, esquemas, bases de datos, índices). | CREATE TABLE alumnos (id int, nombre text); |
| ALTER | Modificar | Cambia la estructura o propiedades de un objeto existente sin borrar sus datos. | ALTER TABLE alumnos ADD COLUMN edad int; |
| DROP | Eliminar / Tirar | Borra permanentemente un objeto y toda su estructura del sistema. | DROP TABLE alumnos; |
| TRUNCATE | Truncar / Vaciar | Elimina todos los registros de una tabla de forma rápida, conservando su estructura intacta. | TRUNCATE TABLE alumnos; |

 **2\. DML (Data Manipulation Language \- Lenguaje de Manipulación de Datos)**

| Comando | Operación CRUD | Función | Ejemplo de uso |
| :---- | :---- | :---- | :---- |
| SELECT | Read (Leer) | Consulta y recupera registros almacenados en una o más tablas. | SELECT \* FROM alumnos WHERE edad \>= 18; |
| INSERT | Create (Crear) | Inserta una o varias filas nuevas con datos dentro de una tabla. | INSERT INTO alumnos (nombre, edad) VALUES ('Ana', 20); |
| UPDATE | Update (Actualizar) | Modifica los valores de una o varias columnas en filas existentes. | UPDATE alumnos SET edad \= 21 WHERE nombre \= 'Ana'; |
| DELETE | Delete (Borrar) | Elimina filas o registros específicos según una condición dada. | DELETE FROM alumnos WHERE id \= 1; |

**3. DCL (Data Control Language \- Lenguaje de Control de Datos)**

| Comando | Acción | Función | Ejemplo de uso |
| :---- | :---- | :---- | :---- |
| GRANT | Conceder | Otorga privilegios o permisos específicos a roles o usuarios sobre determinados objetos. | GRANT SELECT, INSERT ON alumnos TO mt; |
| REVOKE | Revocar / Retirar | Quita o restringe privilegios que fueron previamente otorgados a un usuario o rol. | REVOKE INSERT ON alumnos FROM mt; |
# **Práctica 3 – Consultas básicas**

#### 1. Recupere los registros de la tabla estudiantes

![](assets/captura-109.png)

#### 2. Recupere los registros de la tabla materias

![](assets/captura-110.png)

#### 3. Recupere todos los registros de la tabla estudiantes, solo muestre los campos matrícula y nombre

![](assets/captura-111.png)

#### 4. Investiga acerca de las funciones de agregación en POSTGRESQL

19 funciones? pregunta de 	UO coN EJEMPLOS

Las funciones de agregación en PostgreSQL procesan un conjunto de filas o valores y devuelven un único resultado consolidado.

A continuación se presentan 19 de las funciones de agregación más representativas y utilizadas en PostgreSQL:

| **#** | **Función** | **Descripción / Propósito** | **Sintaxis de ejemplo con tus tablas (estudiante / materia)** |
| --- | --- | --- | --- |
| **1** | COUNT(\*) | Cuenta el número total de filas devueltas por la consulta (incluyendo filas con nulos o duplicados). | SELECT COUNT(\*) AS total\_estudiantes FROM estudiante; |
| **2** | COUNT(columna) | Cuenta el número de valores no nulos presentes en una columna específica. | SELECT COUNT(materno) AS con\_apellido\_materno FROM estudiante; |
| **3** | SUM() | Calcula la suma aritmética de todos los valores numéricos no nulos. | SELECT SUM(creditos) AS total\_creditos FROM materia; |
| **4** | AVG() | Calcula el promedio o media aritmética de un campo numérico. | SELECT AVG(edad) AS edad\_promedio FROM estudiante; |
| **5** | MIN() | Obtiene el valor mínimo de un conjunto (soporta números, fechas y cadenas alfabéticas). | SELECT MIN(edad) AS edad\_menor, MIN(fecha\_nacimiento) AS estudiante\_mas\_antiguo FROM estudiante; |
| **6** | MAX() | Obtiene el valor máximo de un conjunto (soporta números, fechas y cadenas alfabéticas). | SELECT MAX(edad) AS edad\_mayor, MAX(fecha\_inscripcion) AS ultima\_inscripcion FROM estudiante; |
| **7** | STRING\_AGG() | Concatena los valores de texto de una columna separándolos por un delimitador especificado. | SELECT STRING\_AGG(materia, ', ') AS lista\_materias FROM materia; |
| **8** | ARRAY\_AGG() | Agrupa los valores de entrada en un arreglo (ARRAY\[\]) de PostgreSQL. | SELECT ARRAY\_AGG(matricula) AS lista\_matriculas FROM estudiante; |
| **9** | JSON\_AGG() | Agrega un conjunto de valores o registros completos en un arreglo con formato JSON estándar. | SELECT JSON\_AGG(materia) AS materias\_json FROM materia; |
| **10** | JSONB\_AGG() | Similar a JSON\_AGG, pero produce una estructura binaria optimizada (JSONB). | SELECT JSONB\_AGG(materia) AS materias\_jsonb FROM materia; |
| **11** | JSON\_OBJECT\_AGG() | Construye un objeto JSON a partir de pares de columnas clave-valor. | SELECT JSON\_OBJECT\_AGG(matricula, nombres) AS alumnos\_dict FROM estudiante; |
| **12** | JSONB\_OBJECT\_AGG() | Construye un objeto binario JSONB a partir de pares clave-valor. | SELECT JSONB\_OBJECT\_AGG(materia\_id, materia) AS mapa\_materias FROM materia; |
| **13** | BOOL\_AND() / EVERY() | Devuelve TRUE únicamente si todas las expresiones booleanas evaluadas son verdaderas; de lo contrario FALSE. | SELECT BOOL\_AND(edad \>= 18) AS todos\_mayores\_de\_edad FROM estudiante; |
| **14** | BOOL\_OR() | Devuelve TRUE si al menos un registro cumple con la condición booleana; de lo contrario FALSE. | SELECT BOOL\_OR(creditos \> 10) AS hay\_materias\_largas FROM materia; |
| **15** | STDDEV\_SAMP() | Calcula la desviación estándar muestral de una muestra estadística de valores numéricos. | SELECT STDDEV\_SAMP(edad) AS desviacion\_muestral\_edad FROM estudiante; |
| **16** | STDDEV\_POP() | Calcula la desviación estándar poblacional de la totalidad de registros numéricos. | SELECT STDDEV\_POP(edad) AS desviacion\_poblacional\_edad FROM estudiante; |
| **17** | VAR\_SAMP() | Calcula la varianza muestral (el cuadrado de la desviación estándar muestral). | SELECT VAR\_SAMP(edad) AS varianza\_muestral\_edad FROM estudiante; |
| **18** | VAR\_POP() | Calcula la varianza poblacional de un conjunto numérico. | SELECT VAR\_POP(edad) AS varianza\_poblacional\_edad FROM estudiante; |
| **19** | BIT\_AND() / BIT\_OR() | Realiza una operación binaria a nivel de bits (AND u OR) acumulativa entre todos los enteros de una columna. | SELECT BIT\_OR(creditos) AS mascara\_or\_creditos FROM materia; |

#### 5. Recupere la edad máxima de la tabla estudiantes

![](assets/captura-112.png)

#### 6. Recupere el mínimo de créditos de la tabla materias

![](assets/captura-113.png)

#### 7. Recupere el promedio de edad de la tabla de estudiantes

![](assets/captura-114.png)

#### 8. Recupere el número total de materias en la tabla materias

![](assets/captura-115.png)

#### 9. Recupere el total de créditos de todas las materias

![](assets/captura-116.png)

#### 10. Recupere a los estudiantes con la edad de 19 años

![](assets/captura-117.png)

#### 11. Realice una comparación entre recuperar todos los registros de la tabla estudiantes calculando su edad (AGE, EXTRACT) y el campo calculado EDAD (2025)

La función AGE calcula la diferencia exacta entre la fecha actual del sistema (CURRENT\_DATE) y el campo fecha\_nacimiento, devolviendo un intervalo detallado expresado en años, meses y días.

![](assets/captura-118.png)

La función EXTRACT(YEAR FROM ...) Se utiliza en combinación con AGE para aislar exclusivamente la cantidad numérica de años cumplidos a partir de dicho intervalo, garantiza que la edad obtenida siempre sea correcta y esté actualizada en tiempo real según la fecha del sistema.

![](assets/captura-119.png)

Por el contrario, recuperar directamente el campo almacenado edad consiste en una simple lectura del valor numérico estático guardado en la tabla.

![](assets/captura-120.png)

#### 12. Recupere a los estudiantes de sexo femenino

![](assets/captura-121.png)

#### 13. Recupere las materias con más de 5 créditos

![](assets/captura-122.png)

#### 14. Recupere el total de hombres y mujeres separados por géneros

![](assets/captura-123.png)

#### 15. Recupere todos los estudiantes que sean mujeres y mayores de 20 años

![](assets/captura-124.png)

No hay.

Lo intente con hombres:

![](assets/captura-125.png)

#### 16. Recupere los campos matrícula, nombre y teléfono de todos los estudiantes mayores o igual a 20 años de sexo masculino, defina un alias llamado “e” para la tabla y utilice el alias para establecer las cláusulas condicionales

![](assets/captura-126.png)

#### 17. Muestre todos los estudiantes que su apellido termine con la letra “ez” LIKE

![](assets/captura-127.png)

#### 18. Explique el uso de los operadores comodines

Operadores de coincidencia de texto en PostgreSQL:

| **Operador** | **Tipo de coincidencia** | **Distingue mayúsculas/minúsculas** | **Descripción** |
| --- | --- | --- | --- |
| LIKE | Patrón simple SQL | Sí (Case-sensitive) | Evalúa si una cadena coincide con el patrón especificado. |
| ILIKE | Patrón simple (PostgreSQL) | No (Case-insensitive) | Evalúa si una cadena coincide con el patrón ignorando mayúsculas y minúsculas. |
| NOT LIKE | Exclusión SQL | Sí (Case-sensitive) | Devuelve verdadero si la cadena no coincide con el patrón. |
| NOT ILIKE | Exclusión (PostgreSQL) | No (Case-insensitive) | Devuelve verdadero si la cadena no coincide ignorando mayúsculas y minúsculas. |
| SIMILAR TO | Patrón SQL/Regex | Sí (Case-sensitive) | Coincidencia basada en una mezcla de comodines SQL y sintaxis de expresiones regulares. |
| \~ | POSIX Regex | Sí (Case-sensitive) | Evalúa si una cadena cumple con la expresión regular dada. |
| \~\* | POSIX Regex | No (Case-insensitive) | Evalúa expresiones regulares ignorando mayúsculas y minúsculas. |
| !\~ / !\~\* | POSIX Regex (Negación) | Depende (! niega) | Devuelve verdadero si la cadena no cumple la expresión regular. |

Comodines de búsqueda:

| **Comodín** | **Significado** | **Patrón de ejemplo** | **Resultado devuelto (qué coincide)** |
| --- | --- | --- | --- |
| % | Cero, uno o varios caracteres | %ez% | Devuelve lo que contenga "ez" en cualquier posición (ej. Pérez, Gómez, cabeza). |
| % | Cero, uno o varios caracteres | A% | Devuelve lo que comience con la letra "A" (ej. Ana, Alejandro, Alas). |
| % | Cero, uno o varios caracteres | %o | Devuelve lo que termine con la letra "o" (ej. Pedro, Santiago, Auto). |
| \_ | Exactamente un carácter | \_\_0% | Devuelve lo que tenga cualquier par de caracteres al inicio y un "0" como tercer carácter (ej. s2018, ab0xyz). |
| \_ | Exactamente un carácter | \_a% | Devuelve lo que tenga obligatoriamente una "a" como segunda letra (ej. Carlos, Daniel, Madrid). |
| \_ y % combinados | Longitud mínima y caracteres fijos | s2501\_\_\_\_ | Devuelve lo que comience con "s2501" y tenga exactamente 4 caracteres más al final (9 de longitud total). |
| % / \_ (Escape) | Símbolo literal | %50%% | Devuelve lo que contenga textualmente "50%" como símbolo y no como comodín. |

#### 19. Calcule el campo nombre\_completo a partir de los campos nombres, paterno, materno y muestre todos los estudiantes que contengan el apellido perez

![](assets/captura-128.png)

#### 20. Inserte los registros de todos tus compañeros de BD en la tabla estudiantes

![](assets/captura-129.png)

#### 21. Recupere los nombres de los estudiantes que inician con “C”. ¿Hay diferencia entre mayúsculas y minúsculas? Prueba diferentes soluciones.

![](assets/captura-130.png)

Usando LIKE busca los que tal cual contenga la letra ‘C’ y es sensible a mayúsculas y minúsculas.

Y ILIKE busca los que contengan esa letra al inicio no importa si es mayúsculas o minúscula.

En este caso los dos dan el mismo resultado

![](assets/captura-131.png)

#### 22. Recupere los nombres o apellidos que su segunda letra sea una “A”

![](assets/captura-132.png)

#### 23. Recupere el promedio de la edad de las mujeres y los hombres

![](assets/captura-133.png)

#### 24. Recupere la cantidad de hombres y mujeres mayores de 19 años

![](assets/captura-134.png)

#### 25. Recupere el nombre y los números telefónicos que inicien con 921 y que sean de hombres

![](assets/captura-135.png)

#### 26. Recupere los estudiantes que nacieron en febrero

![](assets/captura-136.png)

#### 27. Recupere los estudiantes que nacieron en octubre, noviembre y diciembre

![](assets/captura-137.png)

#### 28. Recupere los estudiantes que nacieron en enero y febrero que son hombres y su número telefónico inicia con 921

![](assets/captura-138.png)

#### 29. Recupere cuántos estudiantes tienen correo hotmail, cuantos outlook y cuantos gmail

![](assets/captura-139.png)

#### 30. Muestra cuántos estudiantes hay por cada edad diferente en la tabla, es decir, cuántos de 19, cuántos de 20, etcétera.

![](assets/captura-140.png)

#### 31. Muestra los nombres de los estudiantes y su sexo, imprime Masculino o Femenino en lugra de ‘M’ o ‘F’

![](assets/captura-141.png)

#### 32. Muestra el promedio de edad por género, imprima solo si son mayores de 20

![](assets/captura-142.png)

No hay, lo intente con 19.

![](assets/captura-143.png)

#### 33. Investiga y escribe la diferencia entre las cláusulas where y having

##### WHERE

Es una cláusula de filtrado que se aplica a nivel de registros o filas individuales antes de que ocurra cualquier agrupamiento o procesamiento de agregación. Su propósito es restringir que tuplas de la tabla participen en la consulta, evaluando condiciones sobre columnas directas. No admite funciones agregadas como COUNT, SUM o AVG.

###### Sintaxis:

```sql
SELECT columna1, columna2
FROM nombre_tabla
WHERE condicion_individual;
```

###### Ejemplo:

```sql
SELECT matricula, nombres, edad
FROM estudiante
WHERE edad >= 18;
```

Filtra la tabla fila por fila y muestra únicamente a los alumnos que tienen 18 años o más.

##### HAVING

Es una cláusula de filtrado diseñada para evaluar condiciones sobre grupos de datos ya procesados y consolidados, aplicando únicamente después de la agrupación realizada por GROUP BY. Su propósito fundamental es filtrar los resultados basándose en el cálculo de funciones de agregación como COUNT, SUM, AVG, MIN o MAX.

###### Sintaxis:

```sql
SELECT columna_agrupada, FUNCION_AGREGACION(columna)
FROM nombre_tabla
GROUP BY columna_agrupada
HAVING condicion_sobre_agregacion;
```

###### Ejemplo:

```sql
SELECT sexo, COUNT(*) AS total
FROM estudiante
GROUP BY sexo
HAVING COUNT(*) >= 5;
```

Agrupa a los estudiantes por su género y conserva únicamente los grupos resultantes cuya cantidad total sea igual o superior a 5.

##### Diferencias

| **Característica** | **Cláusula WHERE** | **Clausula HAVING** |
| --- | --- | --- |
| Nivel de operación | Filas o registros individuales | Grupos consolidados de registros |
| Momento de ejecución | Antes de agrupar (antes de GROUP BY) | Después de agrupar (después de GROUP BY) |
| Funciones de agregación | No permitidas (ej. COUNT, SUM dan error) | Permitidas y diseñadas específicamente para ellas |
| Cláusula GROUP BY | Opcional (se usa comúnmente sin ella) | Prácticamente obligatoria en consultas agrupadas |
| Sentencias compatibles | SELECT, UPDATE, DELETE | Principalmente consultas SELECT |

##### Conclusión

WHERE descarta datos fila por fila antes de procesar cualquier agrupamiento, mientras que HAVING filtra los totales calculados después de haber organizado las filas en grupos.

# **Práctica 4 – Integridad referencial. Llaves Foráneas**

#### 1. Cree la tabla GRUPO con la siguiente estructura

matricula varchar(9) not null

materia\_id int not null

![](assets/captura-144.png)

#### 2. Realiza la siguiente lectura:

https://beginnersbook.com/2015/04/e-r-model-in-dbms/

#### 3. Explique, como si fuera DBA, por qué es importante dividir una relación Muchos a Muchos

Crear una tabla intermedia para resolver una relación de Muchos a Muchos (N:M) es esencial para el buen diseño de una base de datos, ya que los sistemas relacionales no pueden conectar dos tablas de esta forma directamente. Sin este puente, nos veríamos obligados a duplicar información o a agrupar múltiples valores en una sola celda, lo que rompe la primera forma normal. Esta estructura no solo elimina la redundancia y asegura que cada dato se guarde una única vez donde corresponde, sino que también permite aplicar la integridad referencial, garantizando que no existan vínculos apuntando a registros borrados o inexistentes.

#### 4. Inserte por lo menos 40 registros en la tabla grupos, incluya todos los registros de ambas tablas, es decir, todos los estudiantes deben tener materias asignadas y viceversa. La asignación de las materias no debe ser homogénea.

![](assets/captura-145.png)

Le asigné 4 materias a todos los estudiantes.

#### 5. Cree una llave primaria en la tabla grupos que esté formado por ambos campos

![](assets/captura-146.png)

- ALTER TABLE grupo: modifica la estructura de la tabla existente.
- ADD CONSTRAINT pk\_grupo: crea una nueva restricción (constraint) llamada pk\_grupo.
- PRIMARY KEY (matricula, materia\_id): indica que la combinación de ambos campos debe ser única.

Ningún par matricula–materia\_id podrá repetirse.

#### 6. Cree una llave foránea en la tabla grupos que haga referencia a la tabla estudiantes

![](assets/captura-147.png)

- ADD CONSTRAINT fk\_grupo\_estudiante: Crea una restricción con ese nombre (puedes llamarla como quieras).
- FOREIGN KEY (matricula): Define el campo en grupo que actuará como llave foránea.
- REFERENCES estudiante (matricula): Le dice a PostgreSQL que ese campo debe existir en la tabla estudiante.

#### 7. Muestra la estructura de la tabla estudiantes

![](assets/captura-148.png)

#### 8. Muestra la estructura de la tabla materias

![](assets/captura-149.png)

#### 9. Muestra la estructura de la tabla grupos

![](assets/captura-150.png)

#### 10. Realice los cambios necesarios para que al borrar un registro de la tabla estudiantes también se eliminen los registros de la tabla grupos

Delete Cascade

![](assets/captura-151.png)

#### 11. Muestra los registros de los campos matrícula y nombre de la tabla estudiantes

![](assets/captura-152.png)

#### 12. Muestra todos los registros de la tabla grupos

SELECT \* FROM grupo ORDER BY matricula;

![](assets/captura-153.png)

#### 13. Elimine un estudiante de la tabla estudiante y verifique que se haya eliminada de la tabla estudiante y de la tabla grupos

![](assets/captura-154-recorte.png)

Ya no aparece la matricula s22017011:

![](assets/captura-155.png)

#### 14. Cree una llave foránea en la tabla grupos que haga referencia a la tabla materias

#### 15. Realice los cambios necesarios para que al borrar un registro de la tabla materias también se eliminen los registros de la tabla grupos

![](assets/captura-156.png)

#### 16. Elimine un registro de la tabla materias y verifique que se haya eliminado de las tablas: materias y grupos

![](assets/captura-157.png)

![](assets/captura-158.png)

Como borre la materia con id = 8 entonces también se borró de grupo

#### 17. Agregue el campo calificación a la tabla grupos de tipo entero

![](assets/captura-159.png)

#### 18. Muestra la estructura de la tabla grupos

![](assets/captura-160.png)

#### 19. Agregue las calificaciones para todos los registros

![](assets/captura-161.png)

```sql
UPDATE grupo SET calificacion = floor(random() * 10 + 1);
¿Cómo funciona?
```

- random() genera un número decimal entre 0.0 y 0.999...
- Al multiplicarlo por 10, el rango se expande de 0.0 a 9.999...
- Se le suma 1 para cambiar el rango de 1.0 a 10.999...
- Finalmente, floor() redondea hacia abajo, garantizando que el número sea un entero exacto entre el 1 y el 10.

#### 20. Muestra todos los registros de la tabla grupos

```sql
SELECT * FROM grupo ORDER BY matricula;
```

![](assets/captura-162.png)

#### 21. Diseñe el diagrama ER de la base de datos `<MATRICULA>` hasta este momento, agregue el diagrama en este apartado

![](assets/captura-163.png)

# **Práctica 5 – Joins**

#### 1. Investiga acerca de SQL

##### Antecedentes

El lenguaje de consulta estructurado, conocido como SQL, fue creado a principios de la década de 1970 por IBM. Originalmente llamado SEQUEL por Donald Chamberlin y Raymond Boyce, fue diseñado para interactuar con bases de datos relacionales. En sus primeros años, IBM publicó la gramática técnica del lenguaje, lo que permitió a distintos proveedores de bases de datos implementar sus propias versiones. Sin embargo, esto provocó una gran cantidad de variaciones e incompatibilidades entre los diferentes motores de bases de datos. Para resolver este problema y permitir la portabilidad de las aplicaciones, el Instituto Nacional Estadounidense de Estándares (ANSI) y la Organización Internacional de Normalización (ISO) comenzaron a trabajar en la estandarización del lenguaje en la década de 1980.

##### Historia

El esfuerzo de normalización culminó con la creación del estándar internacional ISO/IEC 9075, denominado "Tecnologías de la Información - Lenguajes de bases de datos - SQL". Este estándar define lo que se conoce como "Core SQL", estableciendo el cumplimiento mínimo de sintaxis que debe tener un motor de base de datos, además de ofrecer una serie de características opcionales. El primer estándar oficial se publicó en 1986 por ANSI y en 1987 por la ISO. A lo largo de las décadas, este documento se ha convertido en el recurso central que guía el desarrollo de las implementaciones de SQL en la industria, asegurando que las distintas tecnologías de procesamiento de datos compartan una sintaxis y semántica comunes.

##### Versiones

A lo largo de su historia, el estándar ISO/IEC 9075 ha sido actualizado constantemente para incorporar nuevas capacidades tecnológicas. Las versiones publicadas inicialmente fueron SQL-86, SQL-89 y SQL-92. A partir de 1999, la nomenclatura cambió para utilizar dos puntos y el año completo de publicación, resultando en las versiones SQL:1999, SQL:2003, SQL:2006, SQL:2008, SQL:2011 y SQL:2016. Recientemente, la ISO ha continuado refinando el marco fundamental del lenguaje, como se detalla en las revisiones ISO/IEC 9075-1:2023. Cada actualización ha agregado o refinado funcionalidades clave, pasando de definir la estructura básica de consultas a incorporar funciones de ventana (window functions), soporte para formatos modernos como JSON y manejo de arreglos multidimensionales.

<https://es.wikipedia.org/wiki/ISO/IEC_9075>

<https://www.iso.org/standard/63555.html>

<https://www.iso.org/standard/76583.html>

#### 2. Investiga y escribe acerca de SQL 89 y SQL 92, implícito y explícito

El estándar SQL-89 fue una revisión menor del estándar original. En esta versión, la forma de relacionar múltiples tablas se realizaba mediante lo que se conoce como "join implícito". Bajo este modelo, los desarrolladores debían enlistar varias tablas dentro de la cláusula FROM separadas por comas, lo que generaba un producto cartesiano (todas las combinaciones posibles de filas). Posteriormente, los datos útiles se extraían filtrando este producto mediante condiciones específicas en la cláusula WHERE. No existía una sintaxis directa o reservada para declarar el tipo de unión en la estructura principal de la consulta.

Por su parte, el estándar SQL-92 introdujo la sintaxis de "join explícito". Esta actualización permitió utilizar palabras clave dedicadas, como JOIN y ON, para definir de manera clara y directa cómo debían relacionarse las tablas. Este enfoque explícito separó formalmente la lógica de unión de las tablas de las condiciones de filtrado de los datos, mejorando la legibilidad, previniendo errores de uniones accidentales y optimizando la estructura de las consultas.

#### 3. Menciona las diferencias entre SQL 89 y SQL 92

La diferencia más significativa entre ambas versiones radica en el manejo de las relaciones entre tablas. Debido a su dependencia de los joins implícitos, SQL-89 no permitía realizar uniones externas (outer joins) de manera estandarizada; los usuarios estaban limitados a realizar filtrados sobre uniones cruzadas básicas. SQL-92 solucionó esta limitación al introducir la sintaxis explícita, habilitando la creación de LEFT JOIN, RIGHT JOIN, FULL JOIN, NATURAL JOIN y CROSS JOIN de forma nativa.

Otra diferencia importante es la magnitud y el alcance de los documentos normativos. SQL-89 fue esencialmente el mismo documento original de 120 páginas de la versión de 1986, al cual se le añadieron restricciones de integridad fundamentales, como llaves primarias, llaves foráneas y reglas de DEFAULT y CHECK. En contraste, SQL-92 fue una revisión estructural masiva que expandió el documento a 579 páginas, detallando de forma mucho más precisa las especificaciones de las características existentes.

Finalmente, SQL-92 incorporó una gran cantidad de herramientas avanzadas de manipulación y definición de datos de las que SQL-89 carecía. Entre estas adiciones destacan la expresión condicional CASE WHEN, operaciones de conjuntos (uniones, intersecciones y diferencias), el operador CAST para la conversión explícita de tipos de datos, y nuevas operaciones escalares para el manejo de cadenas de texto y fechas. Además, SQL-92 introdujo sentencias para alterar la estructura de la base de datos, como ALTER y DROP, y estandarizó un esquema de información para acceder a los metadatos, convirtiéndose en los cimientos del lenguaje de bases de datos relacionales que se utiliza en la actualidad.

Lectura: https://learnsql.com/blog/history-of-sql-standards/

#### 4. Investiga, lee, recuerda y explica como DBA acerca del concepto PRODUCTO CARTESIANO en SQL

En el contexto de bases de datos relacionales, un producto cartesiano es una operación matemática donde cada fila de una primera tabla se empareja con todas y cada una de las filas de una segunda tabla. Si una tabla `A` contiene `N` registros y una tabla `B` contiene `M` registros, el conjunto de resultados generará exactamente `N×M` registros.

Desde la perspectiva de un Administrador de Bases de Datos (DBA), el producto cartesiano es una de las principales causas de cuellos de botella y caídas de rendimiento en servidores de producción. En la gran mayoría de los casos, su ejecución es accidental. Ocurre comúnmente cuando un desarrollador utiliza la sintaxis antigua (SQL-89) y olvida incluir la cláusula WHERE para establecer la relación, o cuando se omite la condición ON en un join. Si se cruza una tabla de 10,000 estudiantes con una tabla de 1,000 materias sin una condición de filtrado, el motor de base de datos intentará procesar y alojar en memoria 10,000,000 de filas. Esto satura la memoria RAM, dispara el consumo de CPU y puede bloquear otras consultas concurrentes, requiriendo a menudo que el DBA intervenga para abortar el proceso (kill query).

A pesar de sus riesgos, el producto cartesiano tiene aplicaciones legítimas y altamente útiles si se ejecuta de manera intencional. Los DBAs y desarrolladores lo utilizan deliberadamente para generar grandes volúmenes de datos de prueba (mock data) de forma rápida. También es la herramienta adecuada cuando existe una necesidad real de obtener todas las combinaciones posibles entre dos conjuntos de datos, como al inicializar un registro académico donde cada estudiante inscrito debe tener asignada obligatoriamente cada materia de un plan de estudios.

Para ilustrar su funcionamiento de forma práctica, considérese el siguiente escenario con dos tablas elementales:

##### Tabla estudiante:

| **id\_estudiante** | **nombre** |
| --- | --- |
| 1 | Moisés |
| 2 | Bryan |

##### Tabla materia:

| **id\_materia** | **nombre\_materia** |
| --- | --- |
| 101 | Lógica |
| 102 | Estadística |
| 103 | Metodología |

Para generar el producto cartesiano de forma explícita y segura según el estándar moderno (SQL-92), se utiliza la instrucción CROSS JOIN. Esta sintaxis le indica claramente al motor de base de datos y a otros lectores del código que la multiplicación masiva de filas es totalmente intencional.

```sql
SELECT e.nombre, m.nombre_materia
FROM estudiante e
CROSS JOIN materia m;
```

Si se utilizara la sintaxis implícita antigua (SQL-89), el código omitiría el operador de unión y simplemente separaría las tablas por una coma en la cláusula FROM, generando exactamente el mismo resultado pero aumentando el riesgo de que, a simple vista, parezca un error de omisión de filtrado.

```sql
SELECT e.nombre, m.nombre_materia
FROM estudiante e, materia m;
```

Al procesar cualquiera de estas consultas, el motor de base de datos tomará a Moisés (fila 1) y lo unirá con Lógica, Estadística y Metodología. Luego tomará a Bryan (fila 2) y repetirá el proceso de emparejamiento, resultando en un conjunto de datos final de 6 filas (2 x 3).

##### Resultado del Producto Cartesiano:

| **nombre** | **nombre\_materia** |
| --- | --- |
| Moisés | Lógica |
| Moisés | Estadística |
| Moisés | Metodología |
| Bryan | Lógica |
| Bryan | Estadística |
| Bryan | Metodología |

#### 5. Indentación MAG Convención

##### Lectura:

- <https://medium.com/@analyticsmentor/sql-best-practices-e1c61e96ee27>
- <https://www.linkedin.com/pulse/how-indent-sql-definitive-guide-simple-effective-gianni-tommasi/>
- <https://www.sqlstyle.guide/>

##### Buenas prácticas, optimización de consultas

<https://gabrielmorrissa.blogspot.com/2017/02/buenas-practicas-para-elaborar.html>

**\<\<\< Puntos menos si no respetan las buenas prácticas \>\>\>**

#### 6. Investiga acerca de pgAdmin. ¿Qué es? Versiones, actualizaciones. UI. Trabaja las siguientes consultas desde pgAdmin en la versión más reciente (9.10)

##### ¿Qué es pgAdmin?

pgAdmin es la plataforma principal de administración y desarrollo de código abierto diseñada específicamente para PostgreSQL y sus derivados (como EDB Postgres Advanced Server). Desarrollada bajo la licencia PostgreSQL, permite a desarrolladores y administradores de bases de datos crear, visualizar, mantener y depurar todos los objetos de un clúster mediante una interfaz gráfica completa, manteniendo siempre visible el código SQL generado por cada acción. Funciona de manera multiplataforma en Windows, macOS, Linux y contenedores, y ofrece dos modelos de despliegue: modo escritorio (con un entorno de ejecución dedicado) y modo servidor (accesible vía navegador web para múltiples usuarios).

##### Versiones y actualizaciones

A lo largo de su historia, el proyecto ha evolucionado desde sus primeras versiones clásicas de escritorio (pgAdmin I, II y el popular pgAdmin III escrito en C++) hasta la arquitectura moderna de pgAdmin 4, reescrita completamente en Python y JavaScript/React para soportar entornos web y de escritorio unificados. El esquema de versionado de pgAdmin 4 sigue lanzamientos frecuentes (aproximadamente mensuales) que añaden compatibilidad con las últimas versiones del motor de PostgreSQL.

La versión más reciente disponible es pgAdmin 4 v9.19, publicada el 29 de octubre de 2026. Entre las actualizaciones más relevantes de la rama 9.x hasta esta versión destacan la integración nativa de modelos de lenguaje (LLM) con soporte para proveedores personalizados (como OpenAI, Anthropic, LM Studio u Ollama) para generar informes de seguridad, esquema y rendimiento, chat asistido en el editor de consultas y análisis de planes de ejecución con IA. Asimismo, las versiones recientes (9.17 a 9.19) incorporaron soporte para las utilidades de PostgreSQL 18, límites configurables de filas al previsualizar datos de tablas grandes, descarga de datos binarios desde la cuadrícula de resultados, despliegue en la nube con pgEdge Starfleet, omisión de pantalla de inicio de sesión cuando OAuth2 es el único método activo y múltiples parches de endurecimiento de seguridad en túneles SSH, manejo de archivos y sesiones.

##### Interfaz de Usuario (UI)

La interfaz de usuario de pgAdmin 4 está construida bajo un diseño moderno, acoplable (dockable) y personalizable que permite organizar paneles y pestañas libremente, incluyendo temas claro, oscuro y de alto contraste. En su sector izquierdo se ubica el Object Explorer (recientemente optimizado para ser plegable en la versión 9.18), un árbol jerárquico que organiza servidores, bases de datos, esquemas, tablas, funciones y roles. Al seleccionar cualquier objeto en este árbol, el panel derecho despliega pestañas contextuales con su panel de monitoreo en tiempo real (Dashboard con gráficas de sesiones, transacciones y bloqueos), sus propiedades detalladas, estadísticas, dependencias y el código SQL exacto de su definición.

Para el trabajo diario con código y diseño, la UI integra herramientas especializadas dentro del mismo espacio de trabajo. Sobresale la Query Tool, un editor SQL avanzado con resaltado de sintaxis, autocompletado inteligente, historial de consultas, soporte para ligaduras tipográficas y una cuadrícula rápida de resultados con visor geométrico integrado para datos espaciales PostGIS. Además, cuenta con un generador visual de planes de ejecución (Graphical EXPLAIN), una herramienta de diseño de diagramas entidad-relación (ERD Tool) con búsqueda de tablas, una utilidad de comparación de esquemas (Schema Diff), un asistente gráfico de permisos (Grant Wizard) y un depurador paso a paso para procedimientos almacenados en PL/pgSQL.

#### 7. Muestre el producto cartesiano resultante de las tablas estudiante y materia, proyectando los campos matrícula, nombres, materia

![](assets/captura-164.png)

#### 8. Muestre una lista con la matrícula, nombre completo del estudiante y materia asignada con SQL 89

![](assets/captura-165.png)

#### 9. Muestre una lista con la matrícula, nombre completo del estudiante y materia asignada con SQL 92

![](assets/captura-166.png)

#### 10. Muestra los estudiantes que forman el grupo de la materia ‘Logica’’ con SQL89 o implícito y después en SQL92 o explícito

##### SQL89:

![](assets/captura-167.png)

##### SQL92:

![](assets/captura-168.png)

#### 11. Muestra el número de estudiantes por materia. A partir de este punto escriba el código SQL en ambas.

##### SQL89:

![](assets/captura-169.png)

##### SQL92:

![](assets/captura-170.png)

#### 12. Investiga cuál estándar es mejor ¿SQL 89 o SQL92? Realiza una tabla comparativa con las características de ambas

El estándar SQL-92 es superior al SQL-89. Mientras que SQL-89 fue la primera revisión menor del estándar original y carecía de muchas funciones esenciales para el desarrollo real de aplicaciones, SQL-92 representó una expansión masiva que definió las bases del SQL moderno: introdujo la sintaxis explícita de uniones (INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL JOIN), separando las condiciones de relación de los filtros de búsqueda en la cláusula WHERE, además de incorporar tipos de datos temporales estándar, subconsultas escalares, operaciones de conjuntos y estándares de catálogo de metadatos.

| **Característica** | **SQL-89** | **SQL-92** |
| --- | --- | --- |
| **Sintaxis de uniones (Joins)** | Implícita: las tablas se listan separadas por comas en el FROM y las condiciones de unión se mezclan en el WHERE. | Explícita: introduce las palabras clave INNER JOIN, LEFT OUTER JOIN, RIGHT OUTER JOIN, FULL OUTER JOIN y CROSS JOIN con la cláusula ON. |
| **Uniones externas (Outer Joins)** | No estandarizadas; cada fabricante usaba operadores propietarios (como (+) en Oracle o \*= en SQL Server). | Completamente estandarizadas y portables entre distintos motores de bases de datos. |
| **Riesgo de producto cartesiano accidental** | Alto: olvidar una condición en el WHERE genera un producto cartesiano sin marcar error de sintaxis. | Bajo: la cláusula ON es obligatoria para los JOIN estándar, previniendo errores accidentales. |
| **Tipos de datos de fecha y hora** | No existían en el estándar oficial; dependían de implementaciones propietarias. | Introduce oficialmente DATE, TIME, TIMESTAMP e INTERVAL. |
| **Manipulación de cadenas de texto** | Muy limitada; carecía de funciones estándar para concatenación o subcadenas. | Introduce operadores y funciones estándar como la concatenación ( |
| **Expresiones condicionales** | Inexistentes en el estándar. | Introduce la expresión CASE (WHEN ... THEN ... ELSE ... END). |
| **Conversión de tipos de datos** | No estandarizada. | Introduce la función estándar CAST(expresion AS tipo\_dato). |
| **Operaciones de conjuntos** | Soportaba únicamente UNION. | Añade INTERSECT y EXCEPT para comparar resultados de consultas. |
| **Subconsultas** | Restringidas principalmente a la cláusula WHERE. | Permite subconsultas en las cláusulas SELECT (escalares) y FROM (tablas derivadas). |
| **Catálogo del sistema** | No estandarizado; cada motor almacenaba metadatos de forma distinta. | Define el estándar INFORMATION\_SCHEMA para consultar metadatos de tablas, columnas y permisos de forma uniforme. |
| **Niveles de conformidad** | Básico e integridad referencial (Foreign Keys añadidos como extensión). | Estructurado en tres niveles: Entry (Entrada), Intermediate (Intermedio) y Full (Completo). |

#### 13. Muestra el número de materias por estudiante `<nombre>`

##### SQL89:

![](assets/captura-171.png)

##### SQL92:

![](assets/captura-172.png)

#### 14. Muestra las materias del estudiante `<nombre>`

##### SQL89:

![](assets/captura-173.png)

##### SQL92:

![](assets/captura-174.png)

#### 15. Muestra las materias y calificaciones del estudiante `<nombre>`

##### SQL89:

![](assets/captura-175.png)

##### SQL92:

![](assets/captura-176.png)

#### 16. Muestra las calificaciones con los nombres de la materia Lógica

##### SQL89:

![](assets/captura-177.png)

##### SQL92:

![](assets/captura-178.png)

#### 17. Muestra el promedio del grupo de la materia Lógica

##### SQL89:

![](assets/captura-179.png)

##### SQL92:

![](assets/captura-180.png)

#### 18. Muestra el promedio del estudiante `<nombre>`

##### SQL89:

![](assets/captura-181.png)

##### SQL92:

![](assets/captura-182.png)

#### 19. Muestra los estudiantes con promedio general mayor de 9

##### SQL89:

![](assets/captura-183.png)

##### SQL92:

![](assets/captura-184.png)

#### 20. Muestra los promedios generales de cada estudiante.

##### SQL89:

![](assets/captura-185.png)

##### SQL92:

![](assets/captura-186.png)

#### 21. Muestra el o los estudiantes con el mayor promedio.

##### SQL89:

![](assets/captura-187.png)

![](assets/captura-188.png)

##### SQL92:

![](assets/captura-189.png)

![](assets/captura-190.png)

#### 22. Lea sobre el siguiente tema:

<https://data-flair.training/blogs/sql-join/>

#### 23. Analice los siguientes SQL JOINS

![](assets/captura-191.png)

#### 24. Escribe el código SQL para cada uno de los JOINS, utilice las tablas necesarias de la base de datos `<MATRICULA>`. Explique cada uno de los resultados obtenidos.

##### INNER JOIN:

![](assets/captura-192.png)

##### LEFT JOIN:

![](assets/captura-193.png)

##### RIGHT JOIN:

![](assets/captura-194.png)

##### FULL JOIN:

![](assets/captura-195.png)

#### 25. Lectura

<https://mateuszdabrowski.pl/docs/sql/sfmc-sql-join/>

#### 26. Construye un el archivo `<db_matricula.sql>` para generar toda la BD

- Elimina la BD actual si existe
- Crea la BD
- Usa la BD
- Crea cada tabla
- Agregue las restricciones de llaves primaria y autoincremento según sea el caso
- Insertar los registros
- Agregue las restricciones de llaves foráneas

![](assets/captura-196.png)

# **Práctica 6 – Scripts**

#### Escribe el código SQL para los 25 ejercicios del cuaderno de trabajo

##### Ejemplo db\_name.sql:

Link scripts: <https://drive.google.com/drive/folders/1QWJv_bdLMv3HJAxZ6jMmpYT_TkijL40T?usp=sharing>

##### db\_db\_ventas:

```sql
CREATE DATABASE db_ventas;

CREATE TABLE Cliente (
    cliente_id INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    ciudad VARCHAR(100),
    direccion VARCHAR(200),
    fecha_nacimiento DATE
);

CREATE TABLE Proveedor (
    proveedor_id INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    direccion VARCHAR(200)
);

CREATE TABLE Producto (
    producto_id INT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL,
    proveedor_id INT NOT NULL,
    FOREIGN KEY (proveedor_id) REFERENCES Proveedor(proveedor_id)
);

CREATE TABLE Compra (
    compra_id SERIAL PRIMARY KEY,
    cliente_id INT NOT NULL,
    producto_id INT NOT NULL,
    fecha_compra DATE NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);
```

##### db\_db\_instituto:

```sql
CREATE DATABASE db_instituto;

CREATE TABLE Profesor (
    numero_personal VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    calle VARCHAR(100),
    numero VARCHAR(20),
    colonia VARCHAR(100),
    ciudad VARCHAR(100)
);

CREATE TABLE ProfesorTelefono (
    telefono_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    numero_personal VARCHAR(20) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    FOREIGN KEY (numero_personal) REFERENCES Profesor(numero_personal)
);

CREATE TABLE Modulo (
    modulo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    numero_personal VARCHAR(20) NOT NULL,
    FOREIGN KEY (numero_personal) REFERENCES Profesor(numero_personal)
);

CREATE TABLE Estudiante (
    matricula VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    fecha_nacimiento DATE NOT NULL
);

CREATE TABLE EstudianteModulo (
    matricula VARCHAR(20) NOT NULL,
    modulo_id INT NOT NULL,
    PRIMARY KEY (matricula, modulo_id),
    FOREIGN KEY (matricula) REFERENCES Estudiante(matricula),
    FOREIGN KEY (modulo_id) REFERENCES Modulo(modulo_id)
);
```

##### db\_db\_subasta:

```sql
CREATE DATABASE db_subasta;

CREATE TABLE Lote (
    numero_catalogo VARCHAR(30) PRIMARY KEY,
    precio_salida DECIMAL(12, 2) NOT NULL,
    mayor_puja DECIMAL(12, 2),
    tiempo_restante_subasta INTERVAL NOT NULL
);

CREATE TABLE Producto (
    codigo VARCHAR(30) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    fotografia VARCHAR(255),
    numero_catalogo VARCHAR(30) NOT NULL,
    FOREIGN KEY (numero_catalogo) REFERENCES Lote(numero_catalogo)
);

CREATE TABLE Cliente (
    nombre_usuario VARCHAR(50) PRIMARY KEY,
    contrasena VARCHAR(255) NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE Puja (
    puja_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_usuario VARCHAR(50) NOT NULL,
    numero_catalogo VARCHAR(30) NOT NULL,
    cantidad DECIMAL(12, 2) NOT NULL,
    fecha DATE NOT NULL,
    hora TIME NOT NULL,
    FOREIGN KEY (nombre_usuario) REFERENCES Cliente(nombre_usuario),
    FOREIGN KEY (numero_catalogo) REFERENCES Lote(numero_catalogo)
);
```

##### db\_db\_usbi:

```sql
CREATE DATABASE db_usbi;

CREATE TABLE Region (
    region_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_region VARCHAR(100) NOT NULL
);

CREATE TABLE Sala (
    sala_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_sala VARCHAR(100) NOT NULL,
    region_id INT NOT NULL,
    FOREIGN KEY (region_id) REFERENCES Region(region_id)
);

CREATE TABLE Responsable (
    responsable_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    facultad_o_dependencia VARCHAR(150) NOT NULL
);

CREATE TABLE Actividad (
    actividad_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_actividad VARCHAR(150) NOT NULL,
    publico_dirigido VARCHAR(100) NOT NULL,
    plataforma_transmision VARCHAR(20) CHECK (plataforma_transmision IN ('Zoom', 'Facebook', 'Ninguna')),
    requiere_grabar BOOLEAN NOT NULL DEFAULT FALSE,
    responsable_id INT NOT NULL,
    FOREIGN KEY (responsable_id) REFERENCES Responsable(responsable_id)
);

CREATE TABLE Reserva (
    reserva_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sala_id INT NOT NULL,
    actividad_id INT NOT NULL,
    fecha_hora_inicio TIMESTAMP NOT NULL,
    fecha_hora_fin TIMESTAMP NOT NULL,
    FOREIGN KEY (sala_id) REFERENCES Sala(sala_id),
    FOREIGN KEY (actividad_id) REFERENCES Actividad(actividad_id)
);
```

##### db\_db\_liga\_municipal:

```sql
CREATE DATABASE db_liga_municipal;

CREATE TABLE Categoria (
    categoria_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Equipo (
    equipo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_equipo VARCHAR(100) NOT NULL UNIQUE,
    categoria_id INT NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES Categoria(categoria_id)
);

CREATE TABLE Jugador (
    jugador_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    numero_camiseta INT NOT NULL,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    equipo_id INT NOT NULL,
    FOREIGN KEY (equipo_id) REFERENCES Equipo(equipo_id)
);

CREATE TABLE Jornada (
    jornada_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    numero_semana INT NOT NULL UNIQUE
);

CREATE TABLE Cancha (
    cancha_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_cancha VARCHAR(100) NOT NULL,
    direccion VARCHAR(200)
);

CREATE TABLE Arbitro (
    arbitro_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL
);

CREATE TABLE Partido (
    partido_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL,
    goles_local INT NOT NULL DEFAULT 0,
    goles_visitante INT NOT NULL DEFAULT 0,
    jornada_id INT NOT NULL,
    cancha_id INT NOT NULL,
    equipo_local_id INT NOT NULL,
    equipo_visitante_id INT NOT NULL,
    CHECK (equipo_local_id <> equipo_visitante_id),
    FOREIGN KEY (jornada_id) REFERENCES Jornada(jornada_id),
    FOREIGN KEY (cancha_id) REFERENCES Cancha(cancha_id),
    FOREIGN KEY (equipo_local_id) REFERENCES Equipo(equipo_id),
    FOREIGN KEY (equipo_visitante_id) REFERENCES Equipo(equipo_id)
);

CREATE TABLE ParticipacionJugador (
    partido_id INT NOT NULL,
    jugador_id INT NOT NULL,
    goles_anotados INT NOT NULL DEFAULT 0,
    tarjetas_amarillas INT NOT NULL DEFAULT 0,
    tarjeta_roja BOOLEAN NOT NULL DEFAULT FALSE,
    minuto_entrada INT DEFAULT 0,
    minuto_salida INT,
    PRIMARY KEY (partido_id, jugador_id),
    FOREIGN KEY (partido_id) REFERENCES Partido(partido_id),
    FOREIGN KEY (jugador_id) REFERENCES Jugador(jugador_id)
);

CREATE TABLE DesignacionArbitral (
    partido_id INT NOT NULL,
    arbitro_id INT NOT NULL,
    rol VARCHAR(20) NOT NULL CHECK (rol IN ('Principal', 'Abanderado 1', 'Abanderado 2', 'Auxiliar')),
    PRIMARY KEY (partido_id, arbitro_id),
    FOREIGN KEY (partido_id) REFERENCES Partido(partido_id),
    FOREIGN KEY (arbitro_id) REFERENCES Arbitro(arbitro_id)
);
```

##### db\_db\_asistencia\_uv:

```sql
CREATE DATABASE db_asistencia_uv;

CREATE TABLE Region (
    region_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Campus (
    campus_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    ubicacion VARCHAR(200),
    region_id INT NOT NULL,
    FOREIGN KEY (region_id) REFERENCES Region(region_id)
);

CREATE TABLE AreaAcademica (
    area_academica_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Carrera (
    carrera_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    area_academica_id INT NOT NULL,
    FOREIGN KEY (area_academica_id) REFERENCES AreaAcademica(area_academica_id)
);

CREATE TABLE CampusCarrera (
    campus_id INT NOT NULL,
    carrera_id INT NOT NULL,
    PRIMARY KEY (campus_id, carrera_id),
    FOREIGN KEY (campus_id) REFERENCES Campus(campus_id),
    FOREIGN KEY (carrera_id) REFERENCES Carrera(carrera_id)
);

CREATE TABLE Profesor (
    numero_personal VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    fecha_nacimiento DATE
);

CREATE TABLE ExperienciaEducativa (
    nrc VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    creditos INT NOT NULL,
    dias_horario VARCHAR(100) NOT NULL,
    numero_personal VARCHAR(20) NOT NULL,
    FOREIGN KEY (numero_personal) REFERENCES Profesor(numero_personal)
);

CREATE TABLE CarreraExperienciaEducativa (
    carrera_id INT NOT NULL,
    nrc VARCHAR(20) NOT NULL,
    PRIMARY KEY (carrera_id, nrc),
    FOREIGN KEY (carrera_id) REFERENCES Carrera(carrera_id),
    FOREIGN KEY (nrc) REFERENCES ExperienciaEducativa(nrc)
);

CREATE TABLE Estudiante (
    matricula VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    fecha_nacimiento DATE NOT NULL,
    carrera_id INT NOT NULL,
    campus_id INT NOT NULL,
    FOREIGN KEY (carrera_id) REFERENCES Carrera(carrera_id),
    FOREIGN KEY (campus_id) REFERENCES Campus(campus_id)
);

CREATE TABLE Inscripcion (
    inscripcion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    matricula VARCHAR(20) NOT NULL,
    nrc VARCHAR(20) NOT NULL,
    UNIQUE (matricula, nrc),
    FOREIGN KEY (matricula) REFERENCES Estudiante(matricula),
    FOREIGN KEY (nrc) REFERENCES ExperienciaEducativa(nrc)
);

CREATE TABLE ListaAsistencia (
    asistencia_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    inscripcion_id INT NOT NULL,
    fecha DATE NOT NULL,
    estado VARCHAR(20) NOT NULL CHECK (estado IN ('Presente', 'Falta', 'Retardo', 'Justificado')),
    UNIQUE (inscripcion_id, fecha),
    FOREIGN KEY (inscripcion_id) REFERENCES Inscripcion(inscripcion_id)
);
```

##### db\_db\_floreria:

```sql
CREATE DATABASE db_floreria;

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    correo_electronico VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE Especie (
    especie_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_especie VARCHAR(100) NOT NULL UNIQUE,
    epoca_floracion VARCHAR(50),
    estacion_plantacion VARCHAR(50),
    tipo_suelo_apropiado VARCHAR(100),
    tiempo_exposicion_recomendado VARCHAR(100)
);

CREATE TABLE Flor (
    flor_id VARCHAR(30) PRIMARY KEY,
    nombre_flor VARCHAR(100) NOT NULL,
    precio_venta DECIMAL(10, 2) NOT NULL,
    cantidad_disponible INT NOT NULL DEFAULT 0,
    especie_id INT NOT NULL,
    FOREIGN KEY (especie_id) REFERENCES Especie(especie_id)
);

CREATE TABLE Pedido (
    pedido_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora_pedido TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cliente_id INT NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE PedidoFlor (
    pedido_id INT NOT NULL,
    flor_id VARCHAR(30) NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_unitario DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (pedido_id, flor_id),
    FOREIGN KEY (pedido_id) REFERENCES Pedido(pedido_id),
    FOREIGN KEY (flor_id) REFERENCES Flor(flor_id)
);
```

##### db\_db\_empresa\_pequena:

```sql
CREATE DATABASE db_empresa_pequena;

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    correo_electronico VARCHAR(150) NOT NULL UNIQUE,
    saldo DECIMAL(12, 2) NOT NULL DEFAULT 0,
    limite_credito DECIMAL(12, 2) NOT NULL CHECK (limite_credito >= 0 AND limite_credito <= 3000000),
    descuento DECIMAL(5, 2) NOT NULL DEFAULT 0 CHECK (descuento >= 0 AND descuento <= 100)
);

CREATE TABLE DireccionEnvio (
    direccion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    cliente_id INT NOT NULL,
    calle VARCHAR(100) NOT NULL,
    numero VARCHAR(20),
    colonia VARCHAR(100),
    ciudad VARCHAR(100) NOT NULL,
    codigo_postal VARCHAR(10),
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE Fabrica (
    fabrica_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    telefono VARCHAR(20) NOT NULL,
    fabrica_alternativa_id INT,
    FOREIGN KEY (fabrica_alternativa_id) REFERENCES Fabrica(fabrica_id)
);

CREATE TABLE Articulo (
    articulo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    descripcion VARCHAR(255) NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL CHECK (precio_unitario >= 0)
);

CREATE TABLE FabricaArticulo (
    fabrica_id INT NOT NULL,
    articulo_id INT NOT NULL,
    existencias INT NOT NULL DEFAULT 0 CHECK (existencias >= 0),
    PRIMARY KEY (fabrica_id, articulo_id),
    FOREIGN KEY (fabrica_id) REFERENCES Fabrica(fabrica_id),
    FOREIGN KEY (articulo_id) REFERENCES Articulo(articulo_id)
);

CREATE TABLE Pedido (
    pedido_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora_pedido TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cliente_id INT NOT NULL,
    direccion_id INT NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id),
    FOREIGN KEY (direccion_id) REFERENCES DireccionEnvio(direccion_id)
);

CREATE TABLE PedidoArticulo (
    pedido_id INT NOT NULL,
    articulo_id INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_unitario DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (pedido_id, articulo_id),
    FOREIGN KEY (pedido_id) REFERENCES Pedido(pedido_id),
    FOREIGN KEY (articulo_id) REFERENCES Articulo(articulo_id)
);
```

##### db\_db\_muebles\_troncoso:

```sql
CREATE DATABASE db_muebles_troncoso;

CREATE TABLE Almacen (
    almacen_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE Estante (
    estante_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    pasillo VARCHAR(20) NOT NULL,
    altura VARCHAR(20) NOT NULL,
    almacen_id INT NOT NULL,
    UNIQUE (almacen_id, pasillo, altura),
    FOREIGN KEY (almacen_id) REFERENCES Almacen(almacen_id)
);

CREATE TABLE Mueble (
    mueble_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255),
    precio_unitario DECIMAL(10, 2) NOT NULL CHECK (precio_unitario >= 0)
);

CREATE TABLE Pieza (
    pieza_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255)
);

CREATE TABLE MueblePieza (
    mueble_id INT NOT NULL,
    pieza_id INT NOT NULL,
    cantidad_pieza INT NOT NULL CHECK (cantidad_pieza > 0),
    PRIMARY KEY (mueble_id, pieza_id),
    FOREIGN KEY (mueble_id) REFERENCES Mueble(mueble_id),
    FOREIGN KEY (pieza_id) REFERENCES Pieza(pieza_id)
);

CREATE TABLE EstantePieza (
    estante_id INT NOT NULL,
    pieza_id INT NOT NULL,
    unidades_existencia INT NOT NULL DEFAULT 0 CHECK (unidades_existencia >= 0),
    PRIMARY KEY (estante_id, pieza_id),
    FOREIGN KEY (estante_id) REFERENCES Estante(estante_id),
    FOREIGN KEY (pieza_id) REFERENCES Pieza(pieza_id)
);
```

##### db\_db\_pasteleria\_chocolate:

```sql
CREATE DATABASE db_pasteleria_chocolate;

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE Categoria (
    categoria_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Producto (
    producto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    categoria_id INT NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES Categoria(categoria_id)
);

CREATE TABLE Tamano (
    tamano_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_tamano VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Presentacion (
    producto_id INT NOT NULL,
    tamano_id INT NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL CHECK (precio_unitario >= 0),
    existencias INT NOT NULL DEFAULT 0 CHECK (existencias >= 0),
    PRIMARY KEY (producto_id, tamano_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id),
    FOREIGN KEY (tamano_id) REFERENCES Tamano(tamano_id)
);

CREATE TABLE Dibujo (
    dibujo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255)
);

CREATE TABLE DibujoTamano (
    dibujo_id INT NOT NULL,
    tamano_id INT NOT NULL,
    costo_dibujo DECIMAL(10, 2) NOT NULL CHECK (costo_dibujo >= 0),
    PRIMARY KEY (dibujo_id, tamano_id),
    FOREIGN KEY (dibujo_id) REFERENCES Dibujo(dibujo_id),
    FOREIGN KEY (tamano_id) REFERENCES Tamano(tamano_id)
);

CREATE TABLE RedSocial (
    red_social_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    url VARCHAR(255) NOT NULL UNIQUE
);

CREATE TABLE Establecimiento (
    establecimiento_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL,
    telefono VARCHAR(20),
    tipo_establecimiento VARCHAR(20) NOT NULL CHECK (tipo_establecimiento IN ('Sucursal', 'Punto_venta')),
    red_social_id INT NOT NULL,
    FOREIGN KEY (red_social_id) REFERENCES RedSocial(red_social_id)
);

CREATE TABLE Horario (
    establecimiento_id INT NOT NULL,
    dia VARCHAR(15) NOT NULL CHECK (dia IN ('Lunes', 'Martes', 'Miercoles', 'Jueves', 'Viernes', 'Sabado', 'Domingo')),
    hora_apertura TIME NOT NULL,
    hora_cierre TIME NOT NULL,
    PRIMARY KEY (establecimiento_id, dia),
    FOREIGN KEY (establecimiento_id) REFERENCES Establecimiento(establecimiento_id)
);

CREATE TABLE Rol (
    rol_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_rol VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    rol_id INT NOT NULL,
    establecimiento_id INT NOT NULL,
    FOREIGN KEY (rol_id) REFERENCES Rol(rol_id),
    FOREIGN KEY (establecimiento_id) REFERENCES Establecimiento(establecimiento_id)
);

CREATE TABLE Pedido (
    pedido_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora_pedido TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cliente_id INT NOT NULL,
    establecimiento_id INT NOT NULL,
    empleado_id INT NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id),
    FOREIGN KEY (establecimiento_id) REFERENCES Establecimiento(establecimiento_id),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id)
);

CREATE TABLE DetallePedido (
    pedido_id INT NOT NULL,
    num_linea INT NOT NULL,
    producto_id INT NOT NULL,
    tamano_id INT NOT NULL,
    dibujo_id INT,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_unitario_aplicado DECIMAL(10, 2) NOT NULL,
    costo_dibujo_aplicado DECIMAL(10, 2) NOT NULL DEFAULT 0,
    PRIMARY KEY (pedido_id, num_linea),
    FOREIGN KEY (pedido_id) REFERENCES Pedido(pedido_id),
    FOREIGN KEY (producto_id, tamano_id) REFERENCES Presentacion(producto_id, tamano_id),
    FOREIGN KEY (dibujo_id) REFERENCES Dibujo(dibujo_id)
);
```

##### db\_db\_paleteria\_zamora:

```sql
CREATE DATABASE db_paleteria_zamora;

CREATE TABLE Sucursal (
    sucursal_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    puesto VARCHAR(50) NOT NULL,
    sucursal_id INT NOT NULL,
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id)
);

CREATE TABLE Categoria (
    categoria_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Proveedor (
    proveedor_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE Producto (
    producto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    precio_unitario DECIMAL(10, 2) NOT NULL CHECK (precio_unitario >= 0),
    categoria_id INT NOT NULL,
    proveedor_id INT NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES Categoria(categoria_id),
    FOREIGN KEY (proveedor_id) REFERENCES Proveedor(proveedor_id)
);

CREATE TABLE Inventario (
    sucursal_id INT NOT NULL,
    producto_id INT NOT NULL,
    existencias INT NOT NULL DEFAULT 0 CHECK (existencias >= 0),
    PRIMARY KEY (sucursal_id, producto_id),
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);

CREATE TABLE Venta (
    venta_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    sucursal_id INT NOT NULL,
    empleado_id INT NOT NULL,
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id)
);

CREATE TABLE DetalleVenta (
    venta_id INT NOT NULL,
    num_linea INT NOT NULL,
    producto_id INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_unitario_aplicado DECIMAL(10, 2) NOT NULL CHECK (precio_unitario_aplicado >= 0),
    PRIMARY KEY (venta_id, num_linea),
    FOREIGN KEY (venta_id) REFERENCES Venta(venta_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);
```

##### db\_db\_control\_asistencia\_personal:

```sql
CREATE DATABASE db_control_asistencia_personal;

CREATE TABLE Departamento (
    departamento_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Puesto (
    puesto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_puesto VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE Turno (
    turno_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_turno VARCHAR(50) NOT NULL UNIQUE,
    hora_entrada TIME NOT NULL,
    hora_salida TIME NOT NULL
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    fecha_contratacion DATE NOT NULL,
    departamento_id INT NOT NULL,
    puesto_id INT NOT NULL,
    turno_id INT NOT NULL,
    supervisor_id INT,
    FOREIGN KEY (departamento_id) REFERENCES Departamento(departamento_id),
    FOREIGN KEY (puesto_id) REFERENCES Puesto(puesto_id),
    FOREIGN KEY (turno_id) REFERENCES Turno(turno_id),
    FOREIGN KEY (supervisor_id) REFERENCES Empleado(empleado_id)
);

CREATE TABLE Dispositivo (
    dispositivo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    ubicacion VARCHAR(150) NOT NULL
);

CREATE TABLE RegistroAsistencia (
    empleado_id INT NOT NULL,
    fecha DATE NOT NULL,
    hora_entrada TIME NOT NULL,
    hora_salida TIME,
    dispositivo_id INT,
    PRIMARY KEY (empleado_id, fecha),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id),
    FOREIGN KEY (dispositivo_id) REFERENCES Dispositivo(dispositivo_id)
);

CREATE TABLE TipoIncidencia (
    tipo_incidencia_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE Incidencia (
    incidencia_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE NOT NULL,
    observaciones VARCHAR(255),
    empleado_id INT NOT NULL,
    tipo_incidencia_id INT NOT NULL,
    CHECK (fecha_fin >= fecha_inicio),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id),
    FOREIGN KEY (tipo_incidencia_id) REFERENCES TipoIncidencia(tipo_incidencia_id)
);
```

##### db\_db\_cafeteria\_uv:

```sql
CREATE DATABASE db_cafeteria_uv;

CREATE TABLE Sucursal (
    sucursal_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    razon_social VARCHAR(150) NOT NULL,
    ubicacion VARCHAR(200) NOT NULL,
    horario VARCHAR(100) NOT NULL
);

CREATE TABLE Puesto (
    puesto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE,
    descripcion VARCHAR(255),
    salario_base DECIMAL(10, 2) NOT NULL CHECK (salario_base >= 0)
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    direccion VARCHAR(200),
    sucursal_id INT NOT NULL,
    puesto_id INT NOT NULL,
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id),
    FOREIGN KEY (puesto_id) REFERENCES Puesto(puesto_id)
);

CREATE TABLE Usuario (
    usuario_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_usuario VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    empleado_id INT NOT NULL UNIQUE,
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id)
);

CREATE TABLE Caja (
    caja_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    ubicacion VARCHAR(150),
    sucursal_id INT NOT NULL,
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id)
);

CREATE TABLE Sesion (
    sesion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora_inicio TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    fecha_hora_fin TIMESTAMP,
    caja_id INT NOT NULL,
    usuario_id INT NOT NULL,
    FOREIGN KEY (caja_id) REFERENCES Caja(caja_id),
    FOREIGN KEY (usuario_id) REFERENCES Usuario(usuario_id)
);

CREATE TABLE Categoria (
    categoria_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE Producto (
    producto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL CHECK (precio_unitario >= 0),
    categoria_id INT NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES Categoria(categoria_id)
);

CREATE TABLE Venta (
    venta_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    folio VARCHAR(30) NOT NULL UNIQUE,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    turno INT NOT NULL CHECK (turno > 0),
    nombre_cliente VARCHAR(150),
    forma_pago VARCHAR(30) NOT NULL,
    efectivo DECIMAL(10, 2) CHECK (efectivo >= 0),
    sesion_id INT NOT NULL,
    FOREIGN KEY (sesion_id) REFERENCES Sesion(sesion_id)
);

CREATE TABLE DetalleVenta (
    detalle_venta_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    venta_id INT NOT NULL,
    producto_id INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_venta DECIMAL(10, 2) NOT NULL CHECK (precio_venta >= 0),
    FOREIGN KEY (venta_id) REFERENCES Venta(venta_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);
```

##### db\_db\_banco:

```sql
CREATE DATABASE db_banco;

CREATE TABLE Sucursal (
    nombre_sucursal VARCHAR(100) PRIMARY KEY,
    ciudad VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL
);

CREATE TABLE Cliente (
    seguro_social VARCHAR(20) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    calle VARCHAR(150) NOT NULL,
    ciudad VARCHAR(100) NOT NULL
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    nombre_sucursal VARCHAR(100) NOT NULL,
    FOREIGN KEY (nombre_sucursal) REFERENCES Sucursal(nombre_sucursal)
);

CREATE TABLE Cuenta (
    numero_cuenta VARCHAR(30) PRIMARY KEY,
    saldo DECIMAL(14, 2) NOT NULL DEFAULT 0 CHECK (saldo >= 0),
    seguro_social VARCHAR(20) NOT NULL,
    nombre_sucursal VARCHAR(100) NOT NULL,
    FOREIGN KEY (seguro_social) REFERENCES Cliente(seguro_social),
    FOREIGN KEY (nombre_sucursal) REFERENCES Sucursal(nombre_sucursal)
);

CREATE TABLE Transaccion (
    numero_transaccion VARCHAR(30) PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cantidad DECIMAL(14, 2) NOT NULL CHECK (cantidad > 0),
    descripcion VARCHAR(255),
    seguro_social VARCHAR(20) NOT NULL,
    numero_cuenta VARCHAR(30) NOT NULL,
    FOREIGN KEY (seguro_social) REFERENCES Cliente(seguro_social),
    FOREIGN KEY (numero_cuenta) REFERENCES Cuenta(numero_cuenta)
);
```

##### db\_db\_inmobiliaria:

```sql
CREATE DATABASE db_inmobiliaria;

CREATE TABLE Promocion (
    codigo_interno VARCHAR(30) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    poblacion VARCHAR(100) NOT NULL,
    plano_situacion VARCHAR(255)
);

CREATE TABLE Vivienda (
    vivienda_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    codigo_interno VARCHAR(30) NOT NULL,
    superficie DECIMAL(8, 2) NOT NULL CHECK (superficie > 0),
    num_habitaciones INT NOT NULL CHECK (num_habitaciones >= 0),
    num_banos INT NOT NULL CHECK (num_banos >= 0),
    plano_vivienda VARCHAR(255),
    foto VARCHAR(255),
    precio DECIMAL(12, 2) NOT NULL CHECK (precio >= 0),
    terraza BOOLEAN NOT NULL DEFAULT FALSE,
    jardin_privado BOOLEAN NOT NULL DEFAULT FALSE,
    piscina BOOLEAN NOT NULL DEFAULT FALSE,
    garaje BOOLEAN NOT NULL DEFAULT FALSE,
    FOREIGN KEY (codigo_interno) REFERENCES Promocion(codigo_interno)
);

CREATE TABLE Empresa (
    empresa_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(150) NOT NULL,
    tipo VARCHAR(50) NOT NULL CHECK (tipo IN ('Construccion', 'Publicidad', 'Venta')),
    calle VARCHAR(100) NOT NULL,
    numero VARCHAR(20),
    ciudad VARCHAR(100) NOT NULL,
    codigo_postal VARCHAR(10),
    telefono VARCHAR(20),
    fax VARCHAR(20),
    correo_electronico VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE PromocionEmpresa (
    codigo_interno VARCHAR(30) NOT NULL,
    empresa_id INT NOT NULL,
    importe_contrato DECIMAL(14, 2) NOT NULL CHECK (importe_contrato >= 0),
    PRIMARY KEY (codigo_interno, empresa_id),
    FOREIGN KEY (codigo_interno) REFERENCES Promocion(codigo_interno),
    FOREIGN KEY (empresa_id) REFERENCES Empresa(empresa_id)
);
```

##### db\_db\_taller\_mecanico:

```sql
CREATE DATABASE db_taller_mecanico;

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL,
    telefono VARCHAR(20) NOT NULL
);

CREATE TABLE Vehiculo (
    matricula VARCHAR(20) PRIMARY KEY,
    modelo VARCHAR(100) NOT NULL,
    color VARCHAR(50) NOT NULL,
    cliente_id INT NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE Mecanico (
    mecanico_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL
);

CREATE TABLE Repuesto (
    repuesto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL CHECK (precio_unitario >= 0)
);

CREATE TABLE OrdenTrabajo (
    orden_trabajo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora_entrada TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    precio_mano_obra DECIMAL(10, 2) NOT NULL DEFAULT 0 CHECK (precio_mano_obra >= 0),
    matricula VARCHAR(20) NOT NULL,
    FOREIGN KEY (matricula) REFERENCES Vehiculo(matricula)
);

CREATE TABLE OrdenTrabajoMecanico (
    orden_trabajo_id INT NOT NULL,
    mecanico_id INT NOT NULL,
    PRIMARY KEY (orden_trabajo_id, mecanico_id),
    FOREIGN KEY (orden_trabajo_id) REFERENCES OrdenTrabajo(orden_trabajo_id),
    FOREIGN KEY (mecanico_id) REFERENCES Mecanico(mecanico_id)
);

CREATE TABLE OrdenTrabajoRepuesto (
    orden_trabajo_id INT NOT NULL,
    repuesto_id INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_unitario_aplicado DECIMAL(10, 2) NOT NULL CHECK (precio_unitario_aplicado >= 0),
    PRIMARY KEY (orden_trabajo_id, repuesto_id),
    FOREIGN KEY (orden_trabajo_id) REFERENCES OrdenTrabajo(orden_trabajo_id),
    FOREIGN KEY (repuesto_id) REFERENCES Repuesto(repuesto_id)
);

CREATE TABLE Factura (
    numero_factura VARCHAR(30) PRIMARY KEY,
    fecha_emision TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    orden_trabajo_id INT NOT NULL UNIQUE,
    FOREIGN KEY (orden_trabajo_id) REFERENCES OrdenTrabajo(orden_trabajo_id)
);
```

##### db\_db\_hotel\_fiesta\_inn:

```sql
CREATE DATABASE db_hotel_fiesta_inn;

CREATE TABLE Hotel (
    hotel_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    ciudad VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE TipoHabitacion (
    tipo_habitacion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    tipo_cama VARCHAR(50) NOT NULL,
    capacidad_maxima INT NOT NULL CHECK (capacidad_maxima > 0),
    descripcion VARCHAR(255),
    tarifa_base DECIMAL(10, 2) NOT NULL CHECK (tarifa_base >= 0)
);

CREATE TABLE Habitacion (
    hotel_id INT NOT NULL,
    num_habitacion VARCHAR(10) NOT NULL,
    piso INT NOT NULL,
    estado VARCHAR(20) NOT NULL CHECK (estado IN ('disponible', 'ocupada', 'en limpieza')),
    tipo_habitacion_id INT NOT NULL,
    PRIMARY KEY (hotel_id, num_habitacion),
    FOREIGN KEY (hotel_id) REFERENCES Hotel(hotel_id),
    FOREIGN KEY (tipo_habitacion_id) REFERENCES TipoHabitacion(tipo_habitacion_id)
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    puesto VARCHAR(50) NOT NULL,
    hotel_id INT NOT NULL,
    FOREIGN KEY (hotel_id) REFERENCES Hotel(hotel_id)
);

CREATE TABLE Huesped (
    huesped_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    correo_electronico VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE Reservacion (
    reservacion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_reservacion TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    fecha_entrada DATE NOT NULL,
    fecha_salida DATE NOT NULL,
    estado VARCHAR(20) NOT NULL CHECK (estado IN ('confirmada', 'cancelada', 'finalizada')),
    huesped_id INT NOT NULL,
    empleado_id INT NOT NULL,
    CHECK (fecha_salida > fecha_entrada),
    FOREIGN KEY (huesped_id) REFERENCES Huesped(huesped_id),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id)
);

CREATE TABLE DetalleReservacion (
    reservacion_id INT NOT NULL,
    num_linea INT NOT NULL,
    hotel_id INT NOT NULL,
    num_habitacion VARCHAR(10) NOT NULL,
    precio_noche DECIMAL(10, 2) NOT NULL CHECK (precio_noche >= 0),
    num_adultos INT NOT NULL CHECK (num_adultos >= 1),
    num_ninos INT NOT NULL DEFAULT 0 CHECK (num_ninos >= 0),
    PRIMARY KEY (reservacion_id, num_linea),
    FOREIGN KEY (reservacion_id) REFERENCES Reservacion(reservacion_id),
    FOREIGN KEY (hotel_id, num_habitacion) REFERENCES Habitacion(hotel_id, num_habitacion)
);

CREATE TABLE Servicio (
    servicio_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE HotelServicio (
    hotel_id INT NOT NULL,
    servicio_id INT NOT NULL,
    precio DECIMAL(10, 2) NOT NULL DEFAULT 0 CHECK (precio >= 0),
    PRIMARY KEY (hotel_id, servicio_id),
    FOREIGN KEY (hotel_id) REFERENCES Hotel(hotel_id),
    FOREIGN KEY (servicio_id) REFERENCES Servicio(servicio_id)
);

CREATE TABLE ReservacionServicio (
    consumo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    reservacion_id INT NOT NULL,
    servicio_id INT NOT NULL,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_aplicado DECIMAL(10, 2) NOT NULL DEFAULT 0 CHECK (precio_aplicado >= 0),
    FOREIGN KEY (reservacion_id) REFERENCES Reservacion(reservacion_id),
    FOREIGN KEY (servicio_id) REFERENCES Servicio(servicio_id)
);

CREATE TABLE Pago (
    reservacion_id INT NOT NULL,
    num_pago INT NOT NULL,
    fecha TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    monto DECIMAL(10, 2) NOT NULL CHECK (monto > 0),
    metodo_pago VARCHAR(20) NOT NULL CHECK (metodo_pago IN ('efectivo', 'tarjeta', 'transferencia')),
    PRIMARY KEY (reservacion_id, num_pago),
    FOREIGN KEY (reservacion_id) REFERENCES Reservacion(reservacion_id)
);
```

##### db\_db\_autozone:

```sql
CREATE DATABASE db_autozone;

CREATE TABLE Tienda (
    tienda_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    direccion VARCHAR(200) NOT NULL,
    ciudad VARCHAR(100) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    telefono_mostrador_profesional VARCHAR(20)
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    puesto VARCHAR(50) NOT NULL,
    tienda_id INT NOT NULL,
    FOREIGN KEY (tienda_id) REFERENCES Tienda(tienda_id)
);

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    tipo_cliente VARCHAR(20) NOT NULL CHECK (tipo_cliente IN ('particular', 'profesional'))
);

CREATE TABLE Categoria (
    categoria_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Producto (
    producto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    marca VARCHAR(80) NOT NULL,
    precio_unitario DECIMAL(10, 2) NOT NULL CHECK (precio_unitario >= 0),
    garantia_meses INT NOT NULL DEFAULT 0 CHECK (garantia_meses >= 0),
    categoria_id INT NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES Categoria(categoria_id)
);

CREATE TABLE Proveedor (
    proveedor_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE ProveedorProducto (
    proveedor_id INT NOT NULL,
    producto_id INT NOT NULL,
    costo_compra DECIMAL(10, 2) NOT NULL CHECK (costo_compra >= 0),
    PRIMARY KEY (proveedor_id, producto_id),
    FOREIGN KEY (proveedor_id) REFERENCES Proveedor(proveedor_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);

CREATE TABLE ModeloVehiculo (
    modelo_vehiculo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    marca_vehiculo VARCHAR(80) NOT NULL,
    modelo VARCHAR(80) NOT NULL,
    anio INT NOT NULL CHECK (anio >= 1900),
    UNIQUE (marca_vehiculo, modelo, anio)
);

CREATE TABLE ProductoModeloVehiculo (
    producto_id INT NOT NULL,
    modelo_vehiculo_id INT NOT NULL,
    PRIMARY KEY (producto_id, modelo_vehiculo_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id),
    FOREIGN KEY (modelo_vehiculo_id) REFERENCES ModeloVehiculo(modelo_vehiculo_id)
);

CREATE TABLE Inventario (
    tienda_id INT NOT NULL,
    producto_id INT NOT NULL,
    existencias INT NOT NULL DEFAULT 0 CHECK (existencias >= 0),
    PRIMARY KEY (tienda_id, producto_id),
    FOREIGN KEY (tienda_id) REFERENCES Tienda(tienda_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);

CREATE TABLE Venta (
    venta_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    metodo_pago VARCHAR(30) NOT NULL,
    tienda_id INT NOT NULL,
    empleado_id INT NOT NULL,
    cliente_id INT,
    FOREIGN KEY (tienda_id) REFERENCES Tienda(tienda_id),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id),
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE DetalleVenta (
    venta_id INT NOT NULL,
    num_linea INT NOT NULL,
    producto_id INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_venta DECIMAL(10, 2) NOT NULL CHECK (precio_venta >= 0),
    PRIMARY KEY (venta_id, num_linea),
    FOREIGN KEY (venta_id) REFERENCES Venta(venta_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);

CREATE TABLE Servicio (
    servicio_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE AtencionServicio (
    atencion_servicio_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    observaciones VARCHAR(255),
    tienda_id INT NOT NULL,
    empleado_id INT NOT NULL,
    servicio_id INT NOT NULL,
    cliente_id INT,
    FOREIGN KEY (tienda_id) REFERENCES Tienda(tienda_id),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id),
    FOREIGN KEY (servicio_id) REFERENCES Servicio(servicio_id),
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);
```

##### db\_db\_hidalgo\_carrion:

```sql
CREATE DATABASE db_hidalgo_carrion;

CREATE TABLE Zona (
    zona_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE Mesa (
    zona_id INT NOT NULL,
    num_mesa INT NOT NULL CHECK (num_mesa > 0),
    capacidad INT NOT NULL CHECK (capacidad > 0),
    PRIMARY KEY (zona_id, num_mesa),
    FOREIGN KEY (zona_id) REFERENCES Zona(zona_id)
);

CREATE TABLE Turno (
    turno_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE,
    hora_inicio TIME NOT NULL,
    hora_fin TIME NOT NULL
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    puesto VARCHAR(50) NOT NULL CHECK (puesto IN ('mesero', 'cajero', 'cocinero')),
    turno_id INT NOT NULL,
    FOREIGN KEY (turno_id) REFERENCES Turno(turno_id)
);

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    rfc VARCHAR(13) UNIQUE,
    correo_electronico VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE Categoria (
    categoria_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Platillo (
    platillo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    precio_actual DECIMAL(10, 2) NOT NULL CHECK (precio_actual >= 0),
    categoria_id INT NOT NULL,
    FOREIGN KEY (categoria_id) REFERENCES Categoria(categoria_id)
);

CREATE TABLE Comanda (
    comanda_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    estado VARCHAR(20) NOT NULL CHECK (estado IN ('en preparacion', 'servida', 'pagada')),
    metodo_pago VARCHAR(30),
    zona_id INT NOT NULL,
    num_mesa INT NOT NULL,
    empleado_id INT NOT NULL,
    cliente_id INT,
    FOREIGN KEY (zona_id, num_mesa) REFERENCES Mesa(zona_id, num_mesa),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id),
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE DetalleComanda (
    comanda_id INT NOT NULL,
    num_linea INT NOT NULL,
    platillo_id INT NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_venta DECIMAL(10, 2) NOT NULL CHECK (precio_venta >= 0),
    PRIMARY KEY (comanda_id, num_linea),
    FOREIGN KEY (comanda_id) REFERENCES Comanda(comanda_id),
    FOREIGN KEY (platillo_id) REFERENCES Platillo(platillo_id)
);
```

##### db\_db\_starbucks\_mx:

```sql
CREATE DATABASE db_starbucks_mx;

CREATE TABLE Sucursal (
    sucursal_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL,
    tipo_sucursal VARCHAR(30) NOT NULL CHECK (tipo_sucursal IN ('Normal', 'Drive-Thru', 'Reserve', 'Pick-up')),
    horario_apertura TIME NOT NULL,
    horario_cierre TIME NOT NULL
);

CREATE TABLE EntidadBancaria (
    entidad_bancaria_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE SucursalEntidadBancaria (
    sucursal_id INT NOT NULL,
    entidad_bancaria_id INT NOT NULL,
    PRIMARY KEY (sucursal_id, entidad_bancaria_id),
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id),
    FOREIGN KEY (entidad_bancaria_id) REFERENCES EntidadBancaria(entidad_bancaria_id)
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    puesto VARCHAR(50) NOT NULL,
    sucursal_id INT NOT NULL,
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id)
);

CREATE TABLE TipoProducto (
    tipo_producto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE Producto (
    producto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    descripcion VARCHAR(255),
    tipo_producto_id INT NOT NULL,
    FOREIGN KEY (tipo_producto_id) REFERENCES TipoProducto(tipo_producto_id)
);

CREATE TABLE TamanoProducto (
    producto_id INT NOT NULL,
    nombre_tamano VARCHAR(30) NOT NULL,
    precio_actual DECIMAL(10, 2) NOT NULL CHECK (precio_actual >= 0),
    PRIMARY KEY (producto_id, nombre_tamano),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);

CREATE TABLE Inventario (
    sucursal_id INT NOT NULL,
    producto_id INT NOT NULL,
    existencias INT NOT NULL DEFAULT 0 CHECK (existencias >= 0),
    PRIMARY KEY (sucursal_id, producto_id),
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id),
    FOREIGN KEY (producto_id) REFERENCES Producto(producto_id)
);

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    correo_electronico VARCHAR(150) NOT NULL UNIQUE,
    nivel_rewards VARCHAR(20) NOT NULL DEFAULT 'Green' CHECK (nivel_rewards IN ('Green', 'Gold')),
    puntos_estrellas_acumuladas INT NOT NULL DEFAULT 0 CHECK (puntos_estrellas_acumuladas >= 0)
);

CREATE TABLE Cupon (
    cupon_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    descripcion VARCHAR(255) NOT NULL,
    fecha_vigencia DATE NOT NULL,
    estado VARCHAR(20) NOT NULL DEFAULT 'disponible' CHECK (estado IN ('disponible', 'canjeado', 'expirado')),
    cliente_id INT NOT NULL,
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE Venta (
    venta_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    metodo_pago VARCHAR(30) NOT NULL,
    sucursal_id INT NOT NULL,
    empleado_id INT NOT NULL,
    cliente_id INT,
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id),
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id)
);

CREATE TABLE DetalleVenta (
    venta_id INT NOT NULL,
    num_linea INT NOT NULL,
    producto_id INT NOT NULL,
    nombre_tamano VARCHAR(30) NOT NULL,
    cantidad INT NOT NULL CHECK (cantidad > 0),
    precio_venta DECIMAL(10, 2) NOT NULL CHECK (precio_venta >= 0),
    PRIMARY KEY (venta_id, num_linea),
    FOREIGN KEY (venta_id) REFERENCES Venta(venta_id),
    FOREIGN KEY (producto_id, nombre_tamano) REFERENCES TamanoProducto(producto_id, nombre_tamano)
);
```

##### db\_db\_dhl\_logistica\_mx:

```sql
CREATE DATABASE db_dhl_logistica_mx;

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    correo_electronico VARCHAR(150) NOT NULL UNIQUE,
    direccion VARCHAR(200) NOT NULL
);

CREATE TABLE Destinatario (
    destinatario_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    direccion_entrega VARCHAR(200) NOT NULL
);

CREATE TABLE Servicio (
    servicio_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_servicio VARCHAR(100) NOT NULL UNIQUE,
    tarifa_base DECIMAL(10, 2) NOT NULL CHECK (tarifa_base >= 0),
    tiempo_entrega_estimado VARCHAR(50) NOT NULL
);

CREATE TABLE TipoSucursal (
    tipo_sucursal_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_tipo VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Sucursal (
    sucursal_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_sucursal VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL,
    telefono VARCHAR(20),
    horario VARCHAR(100),
    tipo_sucursal_id INT NOT NULL,
    FOREIGN KEY (tipo_sucursal_id) REFERENCES TipoSucursal(tipo_sucursal_id)
);

CREATE TABLE Vehiculo (
    placas VARCHAR(15) PRIMARY KEY,
    marca VARCHAR(50) NOT NULL,
    modelo VARCHAR(50) NOT NULL,
    capacidad_carga DECIMAL(10, 2) NOT NULL CHECK (capacidad_carga > 0)
);

CREATE TABLE Repartidor (
    repartidor_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    sucursal_id INT NOT NULL,
    placas VARCHAR(15) NOT NULL,
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id),
    FOREIGN KEY (placas) REFERENCES Vehiculo(placas)
);

CREATE TABLE Envio (
    numero_guia VARCHAR(30) PRIMARY KEY,
    fecha_hora_registro TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    direccion_recoleccion VARCHAR(200) NOT NULL,
    estado_actual VARCHAR(50) NOT NULL,
    cliente_id INT NOT NULL,
    destinatario_id INT NOT NULL,
    servicio_id INT NOT NULL,
    repartidor_id INT,
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id),
    FOREIGN KEY (destinatario_id) REFERENCES Destinatario(destinatario_id),
    FOREIGN KEY (servicio_id) REFERENCES Servicio(servicio_id),
    FOREIGN KEY (repartidor_id) REFERENCES Repartidor(repartidor_id)
);

CREATE TABLE Paquete (
    numero_guia VARCHAR(30) NOT NULL,
    numero_paquete INT NOT NULL CHECK (numero_paquete > 0),
    peso DECIMAL(8, 2) NOT NULL CHECK (peso > 0),
    largo DECIMAL(8, 2) NOT NULL CHECK (largo > 0),
    ancho DECIMAL(8, 2) NOT NULL CHECK (ancho > 0),
    alto DECIMAL(8, 2) NOT NULL CHECK (alto > 0),
    descripcion_contenido VARCHAR(255) NOT NULL,
    valor_declarado DECIMAL(12, 2) NOT NULL DEFAULT 0 CHECK (valor_declarado >= 0),
    PRIMARY KEY (numero_guia, numero_paquete),
    FOREIGN KEY (numero_guia) REFERENCES Envio(numero_guia)
);

CREATE TABLE EventoRastreo (
    numero_guia VARCHAR(30) NOT NULL,
    evento_rastreo_id INT NOT NULL,
    fecha_hora_evento TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    estado VARCHAR(50) NOT NULL,
    descripcion VARCHAR(255) NOT NULL,
    sucursal_id INT NOT NULL,
    PRIMARY KEY (numero_guia, evento_rastreo_id),
    FOREIGN KEY (numero_guia) REFERENCES Envio(numero_guia),
    FOREIGN KEY (sucursal_id) REFERENCES Sucursal(sucursal_id)
);
```

##### db\_db\_club\_britania:

```sql
CREATE DATABASE db_club_britania;

CREATE TABLE TipoMembresia (
    tipo_membresia_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_tipo VARCHAR(50) NOT NULL UNIQUE CHECK (nombre_tipo IN ('Individual', 'Grupal', 'Familiar')),
    numero_integrantes INT NOT NULL CHECK (numero_integrantes > 0),
    costo_mensual DECIMAL(10, 2) NOT NULL CHECK (costo_mensual >= 0)
);

CREATE TABLE Membresia (
    membresia_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_inicio DATE NOT NULL,
    fecha_vencimiento DATE NOT NULL,
    estatus VARCHAR(20) NOT NULL CHECK (estatus IN ('activa', 'vencida', 'suspendida', 'cancelada')),
    tipo_membresia_id INT NOT NULL,
    CHECK (fecha_vencimiento >= fecha_inicio),
    FOREIGN KEY (tipo_membresia_id) REFERENCES TipoMembresia(tipo_membresia_id)
);

CREATE TABLE Socio (
    socio_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    correo_electronico VARCHAR(150) NOT NULL UNIQUE,
    fecha_nacimiento DATE NOT NULL,
    es_titular BOOLEAN NOT NULL DEFAULT FALSE,
    membresia_id INT NOT NULL,
    FOREIGN KEY (membresia_id) REFERENCES Membresia(membresia_id)
);

CREATE TABLE Pago (
    pago_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_pago TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    monto DECIMAL(10, 2) NOT NULL CHECK (monto > 0),
    concepto VARCHAR(30) NOT NULL CHECK (concepto IN ('mensualidad', 'evento', 'clase')),
    metodo_pago VARCHAR(30) NOT NULL,
    socio_id INT NOT NULL,
    FOREIGN KEY (socio_id) REFERENCES Socio(socio_id)
);

CREATE TABLE Instalacion (
    instalacion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_instalacion VARCHAR(100) NOT NULL,
    tipo_instalacion VARCHAR(50) NOT NULL,
    capacidad INT NOT NULL CHECK (capacidad > 0)
);

CREATE TABLE Reservacion (
    reservacion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha DATE NOT NULL,
    hora_inicio TIME NOT NULL,
    hora_fin TIME NOT NULL,
    estatus VARCHAR(20) NOT NULL CHECK (estatus IN ('reservado', 'asistio', 'cancelado')),
    socio_id INT NOT NULL,
    instalacion_id INT NOT NULL,
    CHECK (hora_fin > hora_inicio),
    FOREIGN KEY (socio_id) REFERENCES Socio(socio_id),
    FOREIGN KEY (instalacion_id) REFERENCES Instalacion(instalacion_id)
);

CREATE TABLE Actividad (
    actividad_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_actividad VARCHAR(100) NOT NULL,
    tipo_actividad VARCHAR(50) NOT NULL,
    cupo INT NOT NULL CHECK (cupo > 0)
);

CREATE TABLE Inscripcion (
    inscripcion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_inscripcion DATE NOT NULL DEFAULT CURRENT_DATE,
    estatus VARCHAR(20) NOT NULL CHECK (estatus IN ('activa', 'baja', 'finalizada')),
    socio_id INT NOT NULL,
    actividad_id INT NOT NULL,
    FOREIGN KEY (socio_id) REFERENCES Socio(socio_id),
    FOREIGN KEY (actividad_id) REFERENCES Actividad(actividad_id)
);

CREATE TABLE Instructor (
    instructor_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    especialidad VARCHAR(100) NOT NULL
);

CREATE TABLE Sesion (
    actividad_id INT NOT NULL,
    num_sesion INT NOT NULL CHECK (num_sesion > 0),
    dia_semana VARCHAR(15) NOT NULL CHECK (dia_semana IN ('Lunes', 'Martes', 'Miercoles', 'Jueves', 'Viernes', 'Sabado', 'Domingo')),
    hora_inicio TIME NOT NULL,
    hora_fin TIME NOT NULL,
    instalacion_id INT NOT NULL,
    instructor_id INT NOT NULL,
    PRIMARY KEY (actividad_id, num_sesion),
    CHECK (hora_fin > hora_inicio),
    FOREIGN KEY (actividad_id) REFERENCES Actividad(actividad_id),
    FOREIGN KEY (instalacion_id) REFERENCES Instalacion(instalacion_id),
    FOREIGN KEY (instructor_id) REFERENCES Instructor(instructor_id)
);

CREATE TABLE Torneo (
    torneo_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_torneo VARCHAR(150) NOT NULL,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE NOT NULL,
    categoria VARCHAR(50) NOT NULL,
    CHECK (fecha_fin >= fecha_inicio)
);

CREATE TABLE Participacion (
    participacion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_registro DATE NOT NULL DEFAULT CURRENT_DATE,
    posicion_final INT CHECK (posicion_final > 0),
    socio_id INT NOT NULL,
    torneo_id INT NOT NULL,
    UNIQUE (socio_id, torneo_id),
    FOREIGN KEY (socio_id) REFERENCES Socio(socio_id),
    FOREIGN KEY (torneo_id) REFERENCES Torneo(torneo_id)
);

CREATE TABLE Contratante (
    contratante_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    correo_electronico VARCHAR(150) NOT NULL,
    socio_id INT UNIQUE,
    FOREIGN KEY (socio_id) REFERENCES Socio(socio_id)
);

CREATE TABLE Evento (
    evento_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tipo_evento VARCHAR(50) NOT NULL,
    fecha_evento DATE NOT NULL,
    hora_inicio TIME NOT NULL,
    hora_fin TIME NOT NULL,
    numero_invitados INT NOT NULL CHECK (numero_invitados > 0),
    costo_total DECIMAL(12, 2) NOT NULL CHECK (costo_total >= 0),
    instalacion_id INT NOT NULL,
    contratante_id INT NOT NULL,
    CHECK (hora_fin > hora_inicio),
    FOREIGN KEY (instalacion_id) REFERENCES Instalacion(instalacion_id),
    FOREIGN KEY (contratante_id) REFERENCES Contratante(contratante_id)
);
```

##### db\_db\_ayuntamiento\_accesos\_multiples:

```sql
CREATE DATABASE db_ayuntamiento_accesos_multiples;

CREATE TABLE Ciudadano (
    ciudadano_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    curp VARCHAR(18) NOT NULL UNIQUE,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    direccion VARCHAR(200) NOT NULL,
    correo_electronico VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE TarjetaAcceso (
    num_tarjeta VARCHAR(30) PRIMARY KEY,
    fecha_emision DATE NOT NULL DEFAULT CURRENT_DATE,
    fecha_expiracion DATE NOT NULL,
    estatus VARCHAR(20) NOT NULL DEFAULT 'activa' CHECK (estatus IN ('activa', 'expirada', 'bloqueada')),
    ciudadano_id INT NOT NULL,
    CHECK (fecha_expiracion > fecha_emision),
    FOREIGN KEY (ciudadano_id) REFERENCES Ciudadano(ciudadano_id)
);

CREATE TABLE Establecimiento (
    establecimiento_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    tipo_establecimiento VARCHAR(50) NOT NULL,
    direccion VARCHAR(200) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE Turno (
    turno_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_turno VARCHAR(50) NOT NULL UNIQUE,
    hora_inicio TIME NOT NULL,
    hora_fin TIME NOT NULL
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    telefono VARCHAR(20),
    puesto VARCHAR(50) NOT NULL,
    establecimiento_id INT NOT NULL,
    turno_id INT NOT NULL,
    FOREIGN KEY (establecimiento_id) REFERENCES Establecimiento(establecimiento_id),
    FOREIGN KEY (turno_id) REFERENCES Turno(turno_id)
);

CREATE TABLE OrganizacionExterna (
    organizacion_externa_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_organizacion VARCHAR(150) NOT NULL,
    tipo_organizacion VARCHAR(50) NOT NULL,
    telefono VARCHAR(20),
    correo_electronico VARCHAR(150) NOT NULL UNIQUE
);

CREATE TABLE ProgramaActividad (
    programa_actividad_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_actividad VARCHAR(150) NOT NULL,
    tipo_actividad VARCHAR(30) NOT NULL CHECK (tipo_actividad IN ('curso', 'evento', 'clase libre')),
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE NOT NULL,
    cupo_maximo INT NOT NULL CHECK (cupo_maximo > 0),
    establecimiento_id INT NOT NULL,
    empleado_id INT,
    organizacion_externa_id INT,
    CHECK (fecha_fin >= fecha_inicio),
    CHECK (empleado_id IS NOT NULL OR organizacion_externa_id IS NOT NULL),
    FOREIGN KEY (establecimiento_id) REFERENCES Establecimiento(establecimiento_id),
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id),
    FOREIGN KEY (organizacion_externa_id) REFERENCES OrganizacionExterna(organizacion_externa_id)
);

CREATE TABLE Inscripcion (
    inscripcion_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_registro DATE NOT NULL DEFAULT CURRENT_DATE,
    estatus VARCHAR(20) NOT NULL DEFAULT 'activa' CHECK (estatus IN ('activa', 'cancelada', 'finalizada')),
    ciudadano_id INT NOT NULL,
    programa_actividad_id INT NOT NULL,
    UNIQUE (ciudadano_id, programa_actividad_id),
    FOREIGN KEY (ciudadano_id) REFERENCES Ciudadano(ciudadano_id),
    FOREIGN KEY (programa_actividad_id) REFERENCES ProgramaActividad(programa_actividad_id)
);

CREATE TABLE RegistroAcceso (
    registro_acceso_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    tipo_acceso VARCHAR(30) NOT NULL CHECK (tipo_acceso IN ('entrada general', 'clase', 'aplicacion de descuento')),
    num_tarjeta VARCHAR(30) NOT NULL,
    establecimiento_id INT NOT NULL,
    FOREIGN KEY (num_tarjeta) REFERENCES TarjetaAcceso(num_tarjeta),
    FOREIGN KEY (establecimiento_id) REFERENCES Establecimiento(establecimiento_id)
);
```

##### db\_db\_teatro\_operaciones\_coatzacoalcos:

```sql
CREATE DATABASE db_teatro_operaciones_coatzacoalcos;

CREATE TABLE Organizador (
    organizador_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    razon_social VARCHAR(150) NOT NULL,
    representante_responsable VARCHAR(150) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    tipo VARCHAR(50) NOT NULL
);

CREATE TABLE Renta (
    renta_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE NOT NULL,
    tarifa_aplicada DECIMAL(12, 2) NOT NULL CHECK (tarifa_aplicada >= 0),
    estatus VARCHAR(20) NOT NULL CHECK (estatus IN ('pendiente', 'autorizada', 'cancelada', 'finalizada')),
    organizador_id INT NOT NULL,
    CHECK (fecha_fin >= fecha_inicio),
    FOREIGN KEY (organizador_id) REFERENCES Organizador(organizador_id)
);

CREATE TABLE Evento (
    evento_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_evento VARCHAR(150) NOT NULL,
    tipo_evento VARCHAR(50) NOT NULL,
    fecha_hora TIMESTAMP NOT NULL,
    renta_id INT NOT NULL,
    FOREIGN KEY (renta_id) REFERENCES Renta(renta_id)
);

CREATE TABLE Servicio (
    servicio_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_servicio VARCHAR(100) NOT NULL UNIQUE,
    descripcion VARCHAR(255)
);

CREATE TABLE RentaServicio (
    renta_id INT NOT NULL,
    servicio_id INT NOT NULL,
    PRIMARY KEY (renta_id, servicio_id),
    FOREIGN KEY (renta_id) REFERENCES Renta(renta_id),
    FOREIGN KEY (servicio_id) REFERENCES Servicio(servicio_id)
);

CREATE TABLE Empleado (
    empleado_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    puesto VARCHAR(50) NOT NULL
);

CREATE TABLE Mantenimiento (
    mantenimiento_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha DATE NOT NULL DEFAULT CURRENT_DATE,
    descripcion VARCHAR(255) NOT NULL,
    costo DECIMAL(10, 2) NOT NULL CHECK (costo >= 0),
    empleado_id INT NOT NULL,
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id)
);

CREATE TABLE Incidente (
    incidente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    fecha_hora TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    descripcion VARCHAR(255) NOT NULL,
    estado_resolucion VARCHAR(30) NOT NULL CHECK (estado_resolucion IN ('reportado', 'en proceso', 'resuelto')),
    empleado_id INT NOT NULL,
    FOREIGN KEY (empleado_id) REFERENCES Empleado(empleado_id)
);

CREATE TABLE Zona (
    zona_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre_zona VARCHAR(100) NOT NULL UNIQUE,
    capacidad INT NOT NULL CHECK (capacidad > 0)
);

CREATE TABLE Asiento (
    zona_id INT NOT NULL,
    num_asiento INT NOT NULL CHECK (num_asiento > 0),
    fila VARCHAR(10) NOT NULL,
    PRIMARY KEY (zona_id, num_asiento),
    FOREIGN KEY (zona_id) REFERENCES Zona(zona_id)
);

CREATE TABLE Cliente (
    cliente_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    apellidos VARCHAR(100) NOT NULL,
    correo_electronico VARCHAR(150) NOT NULL UNIQUE,
    telefono VARCHAR(20)
);

CREATE TABLE Boleto (
    boleto_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    precio DECIMAL(10, 2) NOT NULL CHECK (precio >= 0),
    fecha_compra TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    estatus VARCHAR(20) NOT NULL CHECK (estatus IN ('pagado', 'reservado', 'cancelado', 'usado')),
    origen_taquilla VARCHAR(30) NOT NULL,
    evento_id INT NOT NULL,
    cliente_id INT NOT NULL,
    zona_id INT NOT NULL,
    num_asiento INT NOT NULL,
    UNIQUE (evento_id, zona_id, num_asiento),
    FOREIGN KEY (evento_id) REFERENCES Evento(evento_id),
    FOREIGN KEY (cliente_id) REFERENCES Cliente(cliente_id),
    FOREIGN KEY (zona_id, num_asiento) REFERENCES Asiento(zona_id, num_asiento)
);
```

# **Práctica 7 – Northwind**

#### 1. Investigue los antecedentes de la base de datos Northwind.

La base de datos **Northwind** (originalmente conocida como *Northwind Traders*) fue creada por **Microsoft** a mediados de la década de 1990, apareciendo inicialmente en productos como **Microsoft Access 95 y Access 97**. Su propósito fundamental fue servir como una base de datos de ejemplo estándar para enseñar, probar y demostrar las capacidades de diseño relacional, formularios, informes y consultas SQL a desarrolladores, estudiantes y administradores de bases de datos.

El modelo de negocio sobre el cual se construyó representa las operaciones comerciales de una empresa ficticia de importación y exportación de alimentos gourmet y productos especializados. A través de su esquema relacional (compuesto por tablas clásicas como *Customers*, *Orders*, *Order Details*, *Products*, *Suppliers*, *Employees*, *Categories* y *Shippers*), Northwind simula de manera integral el ciclo comercial de una distribuidora: desde la gestión de inventario y proveedores hasta el procesamiento de pedidos, envíos y facturación a clientes internacionales.

Con la llegada de **SQL Server 2000**, Microsoft lanzó una versión ampliada del esquema (con tablas adicionales como *Region* y *Territories*) mediante el script oficial instnwnd.sql, consolidándose como el estándar de referencia para tutoriales de SQL, pruebas de rendimiento y documentación de tecnologías de acceso a datos como ADO.NET y LINQ. Aunque posteriormente Microsoft introdujo bases de datos de ejemplo más complejas como *AdventureWorks* (a partir de SQL Server 2005) y *WideWorldImporters* para mostrar características empresariales avanzadas, Northwind se mantuvo vigente por su claridad didáctica.

Debido a su estructura equilibrada, intuitiva y completamente normalizada, la comunidad de software libre y diversos fabricantes de motores de bases de datos adaptaron y portaron el esquema de Northwind a prácticamente todos los sistemas gestores modernos, incluyendo **PostgreSQL**, MySQL, SQLite y Oracle. Hoy en día, además de contar con ediciones renovadas en Microsoft Access (como *Northwind 2.0*), sigue siendo una de las bases de datos de muestra más utilizadas en el ámbito académico para practicar consultas SQL, uniones (*joins*), subconsultas y funciones de agregación.

#### 2. Agregue el diagrama del modelo relacional de la base de datos Northwind

![](assets/captura-197.png)

#### 3. Investiga cuales son los DB Clients más populares. Elige el de tu preferencia. Recomendaciones: DBeaver, HeidiSQL

**DBeaver** es uno de los clientes de bases de datos universales más utilizados a nivel mundial gracias a su naturaleza multiplataforma (disponible para Windows, macOS y Linux) y su modelo de código abierto en la versión Community Edition. Desarrollado en Java, destaca por soportar prácticamente cualquier sistema gestor de bases de datos mediante controladores JDBC —incluyendo PostgreSQL, MySQL, Oracle, SQL Server y bases de datos NoSQL en su versión Enterprise—. Entre sus principales fortalezas se encuentran su editor SQL avanzado con autocompletado inteligente, la generación automática de diagramas entidad-relación (ERD), el comparador de esquemas, la exportación e importación de datos en múltiples formatos y una administración visual muy completa de tablas, índices, vistas y permisos.

**HeidiSQL** es un cliente ligero, gratuito y de código abierto enfocado principalmente en entornos Windows (aunque puede ejecutarse en Linux y macOS mediante capas de compatibilidad como Wine). Originalmente diseñado para MySQL y MariaDB, amplió su soporte hacia Microsoft SQL Server, PostgreSQL y SQLite. Su principal atractivo radica en su bajo consumo de memoria RAM, su velocidad de arranque casi instantánea y una interfaz directa y sencilla que facilita la edición rápida de registros en cuadrícula, la gestión de usuarios y privilegios, la generación de volcados SQL y la administración básica de múltiples sesiones sin la sobrecarga de herramientas empresariales pesadas.

Dentro del ecosistema orientado específicamente o con fuerte afinidad hacia PostgreSQL, destaca **pgAdmin** (actualmente en su generación pgAdmin 4), que es la plataforma oficial de administración y desarrollo de código abierto para este motor. Su arquitectura permite ejecutarlo tanto como aplicación de escritorio como en modo servidor web accesible desde el navegador. Ofrece un control granular sobre todas las características propias de PostgreSQL, integrando paneles de monitoreo de rendimiento en tiempo real, un editor de consultas con planes de ejecución gráficos (Graphical EXPLAIN), diseñador de diagramas ERD, depurador de procedimientos almacenados en PL/pgSQL y asistentes para respaldos con pg\_dump.

Otra alternativa de gran relevancia en el entorno de PostgreSQL y el desarrollo moderno es **DataGrip**, el entorno integrado de desarrollo (IDE) para bases de datos creado por JetBrains. Aunque es un software comercial de pago (con licencias gratuitas para estudiantes y docentes), goza de enorme popularidad entre desarrolladores profesionales por su motor de análisis estático de código SQL, refactorización segura de esquemas, detección automática de errores antes de ejecutar consultas, integración nativa con sistemas de control de versiones como Git y soporte profundo para las extensiones y sintaxis avanzadas de PostgreSQL.

Por otro lado, **TablePlus** y **Postico** representan opciones nativas modernas con un fuerte enfoque en la experiencia de usuario y el rendimiento. TablePlus (disponible en macOS, Windows y Linux) sobresale por su interfaz minimalista, rápida y segura con soporte de múltiples pestañas y edición en línea, funcionando de manera excelente con PostgreSQL. En el caso exclusivo de macOS, Postico se ha consolidado como uno de los clientes favoritos para quienes trabajan únicamente con PostgreSQL, apostando por una interfaz limpia, intuitiva y libre de menús complejos para consultar, filtrar y editar datos de forma ágil.

Finalmente, entre las opciones de código abierto orientadas a la simplicidad y el flujo de trabajo ágil con PostgreSQL se encuentra **Beekeeper Studio**, un cliente multiplataforma moderno con una interfaz limpia y enfocada en escribir consultas SQL, gestionar conexiones seguras mediante túneles SSH y visualizar datos sin distracciones. Asimismo, para quienes prefieren trabajar directamente desde la terminal o entornos con pocos recursos gráficos, **psql** sigue siendo el cliente interactivo oficial por línea de comandos de PostgreSQL, insustituible por su velocidad, sus metacomandos de inspección rápida y su capacidad para automatizar scripts administrativos.

#### 4. Abra el DB Client de su preferencia y realice la conexión al servidor PostgreSQL

![](assets/captura-198.png)

#### 5. Descargue de Internet el script de la BD Northwind para Postgresql de:

<https://github.com/pthom/northwind_psql>

#### 6. Cree la base de datos Northwind en el servidor, asigne los privilegios al usuario `<nickname>`

![](assets/captura-199.png)

![](assets/captura-200.png)

![](assets/captura-201.png)

![](assets/captura-202.png)

#### 7. Muestra la estructura de cada una de las tablas de Northwind. Coloque como comentario al inicio de cada consulta su nombre completo, matrícula y el número del ejercicio. Recuerda realizar las consultas en SQL89 y SQL92.

![](assets/captura-203.png)

![](assets/captura-204.png)

![](assets/captura-205.png)

![](assets/captura-206.png)

![](assets/captura-207.png)

![](assets/captura-208.png)

![](assets/captura-209.png)

![](assets/captura-210.png)

![](assets/captura-211.png)

![](assets/captura-212.png)

![](assets/captura-213.png)

![](assets/captura-214.png)

![](assets/captura-215.png)

![](assets/captura-216.png)

#### 8. Recupere la lista de los empleados

```sql
-- Recupere la lista de los empleados
-- s25018144 Moises Geronimo Torres Gonzalez.

SELECT *
FROM employees;
```

![](assets/captura-217.png)

#### 9. Muestra la lista de los empleados ordenados por su fecha de nacimiento

```sql
-- Muestra la lista de los empleados ordenados por su fecha de nacimiento
-- s25018144 Moises Geronimo Torres Gonzalez.

SELECT
	e.employee_id,
	e.first_name,
	e.last_name,
	e.title,
	e.birth_date
FROM
	employees e
ORDER BY
	e.birth_date ASC;
```

![](assets/captura-218.png)

#### 10. Muestra los empleados que son de Londres

```sql
-- Muestra los empleados que son de Londres
-- s25018144 Moises Geronimo Torres Gonzalez.

SELECT
	e.employee_id,
	e.first_name,
	e.last_name,
	e.title,
	e.city
FROM
	employees e
WHERE e.city = 'London';
```

![](assets/captura-219.png)

#### 11. Muestra los empleados que son “Sales Representative” y son de “London”

![](assets/captura-220.png)

#### 12. Muestra cuántos empleados hay por país

![](assets/captura-221.png)

#### 13. Muestre las órdenes del empleado “Margaret”.

##### SQL 89:

![](assets/captura-222.png)

##### SQL 92:

```sql
-- Muestre las órdenes del empleado “Margaret”.
-- s25018144 Moises Geronimo Torres Gonzalez.
SELECT
	e.first_name,
	o.order_id
FROM
	employees e
	JOIN orders o
		ON e.employee_id = o.employee_id
WHERE
	LOWER(e.first_name) = LOWER('Margaret');
```

#### 14. Muestra el número de órdenes por empleado

##### SQL 89:

![](assets/captura-223.png)

##### SQL92:

![](assets/captura-224.png)

#### 15. Muestra las órdenes de 1998

##### SQL89:

![](assets/captura-225.png)

##### SQL92:

![](assets/captura-226.png)

#### 16. Muestre las órdenes de 1997 de Nancy

##### SQL89:

![](assets/captura-227.png)

##### SQL92:

![](assets/captura-228.png)

#### 17. Muestre las órdenes de Nancy y Michael

##### SQL89:

![](assets/captura-229.png)

##### SQL92:

![](assets/captura-230.png)

#### 18. Muestre las órdenes del empleado Roberto y Anne de 1996 y 1997

##### SQL89:

![](assets/captura-231.png)

##### SQL92:

![](assets/captura-232.png)

#### 19. Calcule el campo importe multiplicando el precio unitario por la cantidad de cada producto y muestre el importe de todas las órdenes de mayor a menor

##### SQL89:
![](assets/Pasted%20image%2020261202104008.png)
##### SQL92:
![](assets/Pasted%20image%2020261202103952.png)
#### 20. Muestra las órdenes de los clientes de Francia

##### SQL89:
![](assets/Pasted%20image%2020261204105832.png)

##### SQL92:
![](assets/Pasted%20image%2020261204105718.png)

#### 21. Muestra la cantidad de productos por proveedor

##### SQL89:
![](assets/Pasted%20image%2020261204110815.png)

##### SQL92:
![](assets/Pasted%20image%2020261204110800.png)
#### 22. Muestre los productos del proveedor Tokyo Traders

##### SQL89:
![](assets/Pasted%20image%2020261204111209.png)

##### SQL92:
![](assets/Pasted%20image%2020261204111159.png)
#### 23. Muestra los productos de proveedores Alemanes

##### SQL89:
![](assets/Pasted%20image%2020261204111640.png)

##### SQL92:
![](assets/Pasted%20image%2020261204111628.png)

#### 24. Muestra la cantidad de productos por categoría

##### SQL89:
![](assets/Pasted%20image%2020261204113232.png)

##### SQL92:
![](assets/Pasted%20image%2020261204113223.png)

#### 25. Muestra los productos de las categorías: condimentos y seafood

##### SQL89:
![](assets/Pasted%20image%2020261204113723.png)

##### SQL92:
![](assets/Pasted%20image%2020261204113737.png)

#### 26. Lectura

<http://www.w3resource.com/sql/subqueries/understanding-sql-subqueries.php>

#### 27. Muestre el o los productos más costosos (anidado)

![](assets/Pasted%20image%2020261204114519.png)
#### 28. Muestre los productos con stock cero por categoría
##### SQL89:
![](assets/Pasted%20image%2020261204115200.png)
##### SQL92:
![](assets/Pasted%20image%2020261204115214.png)
#### 29. Muestre los productos descontinuados por categoría
##### SQL89:
![](assets/Pasted%20image%2020261204115819.png)
##### SQL92:
![](assets/Pasted%20image%2020261204115837.png)
#### 30. Muestra el número de órdenes atendidas por transportista
##### SQL89:
![](assets/Pasted%20image%2020261204121112.png)
##### SQL92:
![](assets/Pasted%20image%2020261204121123.png)
#### 31. Muestra el número de órdenes de Speedy Express de 1998.
##### SQL89:
![](assets/Pasted%20image%2020261204121553.png)
##### SQL92:
![](assets/Pasted%20image%2020261204121604.png)
#### 32. Muestre el importe de las órdenes con el nombre del cliente.
##### SQL89:
![](assets/Pasted%20image%2020261204130836.png)
##### SQL92:
![](assets/Pasted%20image%2020261204130848.png)
#### 33. Recupera las 5 órdenes con más productos vendidos
##### SQL89:
![](assets/Pasted%20image%2020261204131902.png)
##### SQL92:
![](assets/Pasted%20image%2020261204131914.png)
#### 34. Muestre el importe de las órdenes de clientes que hayan comprado tofu
##### SQL89:
![](assets/Pasted%20image%2020261204135139.png)
##### SQL92:
![](assets/Pasted%20image%2020261204135154.png)
#### 35. Investiga si todos los productos han sido vendidos

##### a. Respuesta: Todos los productos han sido vendidos, demuéstralo

![](assets/Pasted%20image%2020261204142642.png)

![](assets/Pasted%20image%2020261204142710.png)

Estas consultas devuelven la cantidad de productos vendidos tanto en la tabla products como en orders, como el numero es el mismo no hay un producto que no se haya vendido.

La siguiente consulta es demostrando lo mismo usando RIGHT JOIN:

![](assets/Pasted%20image%2020261204143025.png)

##### b. Busca el producto más vendido	(60)
![](assets/Pasted%20image%2020261204145534.png)
##### c. Busca el producto menos vendido 	(9)
![](assets/Pasted%20image%2020261204145639.png)

##### d. Modificar el detalle de las órdenes, actualiza los registros en donde aparezca el menos vendido por el más vendido.¿Se puede?¿Por qué?

Sí, es técnicamente posible porque el producto destino existe y no rompe la llave foránea, pero solo si ninguna orden contiene ambos productos.

##### e. Muestra el producto que no ha sido vendido
![](assets/Pasted%20image%2020261204150720.png)

![](assets/Pasted%20image%2020261204150732.png)
#### 36. Recupera todas las órdenes que tienen tofu. ¿Qué otros productos se compraron junto con el tofu? ¿Cuál es él o los productos más vendidos con tofu?
![](assets/Pasted%20image%2020261210202626.png)

![](assets/Pasted%20image%2020261210202657.png)

![](assets/Pasted%20image%2020261210202832.png)

#### 37. Recupere el importe total de la compra por cliente
![](assets/Pasted%20image%2020261210202905.png)

#### 38. Cuales son los clientes que no han comprado (LEFT, RIGHT, NOT IN)
![](assets/Pasted%20image%2020261210202934.png)

![](assets/Pasted%20image%2020261210202958.png)

![](assets/Pasted%20image%2020261210203017.png)

#### 39. Recupere las ventas por empleado de mayor a menor

![](assets/Pasted%20image%2020261210203034.png)

#### 40. Recupere las ventas por año
![](assets/Pasted%20image%2020261210203105.png)

#### 41. Recupere el importe total de las ventas por empleado por año
![](assets/Pasted%20image%2020261210203234.png)

#### 42. Calcule el porcentaje de ventas por empleado en 1997 (año, nombre, porcentaje)
![](assets/Pasted%20image%2020261210203306.png)

#### 43. ¿Quién es el vendedor con más ventas en el 1996?
![](assets/Pasted%20image%2020261210203918.png)

#### 44. En qué año se obtuvo el mayor total de ventas
![](assets/Pasted%20image%2020261210203943.png)
#### 45. Muestre el total de compras por cliente por año
![](assets/Pasted%20image%2020261210205123.png)

#### 46. Recupere los 5 clientes con los totales de compra más altos
![](assets/Pasted%20image%2020261210205140.png)

#### 47. Muestre los importes totales por productos
![](assets/Pasted%20image%2020261210205210.png)

#### 48. ¿Cuál es el producto más vendido?
![](assets/Pasted%20image%2020261210205236.png)

#### 49. Muestre los importes totales por categoría
![](assets/Pasted%20image%2020261210205254.png)
#### 50. Muestre los productos transportados por United Package
![](assets/Pasted%20image%2020261210205317.png)

#### 51. Muestre los productos consumidos por Mexicanos de 1996 y 1997
![](assets/Pasted%20image%2020261210205424.png)
#### 52. Muestre los empleados por región
![](assets/Pasted%20image%2020261210205439.png)
#### 53. Muestre los ingresos totales por región
![](assets/Pasted%20image%2020261210205453.png)

#### 54. Calcule el promedio de importe por orden para 1996, 1997, 1998
![](assets/Pasted%20image%2020261210205551.png)

#### 55. Muestre los productos vendidos por los empleados del sur y transportados por Speedy Express
![](assets/Pasted%20image%2020261210205647.png)

#### 56. ¿Cuántas órdenes atiende en promedio un empleado? ¿Cuántos empleados están por arriba del promedio?¿Quienes son?
![](assets/Pasted%20image%2020261210205707.png)

![](assets/Pasted%20image%2020261210205740.png)

![](assets/Pasted%20image%2020261210205755.png)
#### 57. ¿Cuántos empleados han superado el promedio de órdenes atendidas?
![](assets/Pasted%20image%2020261210205813.png)

#### 58. Calcula el precio promedio de los productos
![](assets/Pasted%20image%2020261210205916.png)
#### 59. ¿Cuáles  productos tienen un precio en un margen del 10% superior al promedio general?
![](assets/Pasted%20image%2020261210205937.png)

#### 60. Muestre las órdenes atendidas por empleados de la región norte que son transportadas por Speedy Express de clientes de USA y Alemania de la categoría Seafood
![](assets/Pasted%20image%2020261210210016.png)

#### 61. Muestre cuántos productos hay por categoría
![](assets/Pasted%20image%2020261210210036.png)

#### 62. Muestre el proveedor con más productos
![](assets/Pasted%20image%2020261210210054.png)
#### 63. Muestre el proveedor con más clientes
![](assets/Pasted%20image%2020261210210111.png)

#### 64. Muestre el total de las órdenes por el país de los cliente
![](assets/Pasted%20image%2020261210210130.png)

#### 65. Muestre el nombre de los empleados y su edad
![](assets/Pasted%20image%2020261210210151.png)

#### 66. ¿Cuántas órdenes por año de la empleada Nancy tienen un importe mayor a 50?
![](assets/Pasted%20image%2020261210210338.png)

#### 67. Muestre las categorías de los productos vendidos por Michael que tienen un importe mayor en la orden de $80
![](assets/Pasted%20image%2020261210210353.png)

#### 68. ¿Quién es el vendedor con menos ventas?
![](assets/Pasted%20image%2020261210210422.png)

#### 69. ¿Qué productos se pueden recomendar a los clientes que compran Tofu?
![](assets/Pasted%20image%2020261210210446.png)

#### 70. ¿Cuál es la probabilidad de qué el cliente que compró X , compre Y? (ML)
![](assets/Pasted%20image%2020261210210547.png)

#### 71. ¿Qué productos se pueden recomendar a los clientes que compran SeaFood?
![](assets/Pasted%20image%2020261210210617.png)

#### 72. Si un cliente compra el producto “producto mas vendido” ¿Qué otros productos compró y en qué cantidad? ¿Cual es el porcentaje de probabilidad que compré otro?
![](assets/Pasted%20image%2020261210210700.png)

![](assets/Pasted%20image%2020261210210802.png)
#### 73. Recupere los productos que inicien con la letra ‘B’
![](assets/Pasted%20image%2020261210210836.png)
#### 74. ¿Cuál es el producto con el nombre más largo?
![](assets/Pasted%20image%2020261210210853.png)

#### 75. ¿Cuál es el vendedor con el nombre más corto?
![](assets/Pasted%20image%2020261210210913.png)

#### 76. Recupere los productos que tienen 7 letras
![](assets/Pasted%20image%2020261210213515.png)

#### 77. ¿Quién es el empleado más joven y más viejo? en el mismo script (Union, sin union)
![](assets/Pasted%20image%2020261210213619.png)

![](assets/Pasted%20image%2020261210213933.png)
#### 78. Recupere el código postal con más órdenes de tofu
![](assets/Pasted%20image%2020261210213951.png)
#### 79. Calcule el total del importe de las ventas de 1997 por empleado
![](assets/Pasted%20image%2020261210214009.png)
#### 80. Recupere el total del importe de las ventas de 1997 de Nancy
![](assets/Pasted%20image%2020261210214026.png)

#### 81. Recupere el total del importe de las ventas de 1997 de Nancy por mes
![](assets/Pasted%20image%2020261210214048.png)

#### 82. Recupere el total del importe de las ventas de 1997 de Nancy por mes. Agregue una meta del incremento del 10% para cada mes
![](assets/Pasted%20image%2020261210214106.png)
#### 83. Recupere el total del importe de las ventas de 1998 de Nancy por mes
![](assets/Pasted%20image%2020261210214131.png)

#### 84. Recupere el total del importe de las ventas de 1997 y 1998 de Nancy por mes. Indique cuáles meses alcanzaron la meta
![](assets/Pasted%20image%2020261210214208.png)
#### 85. Agregue el campo gender en la tabla employees, e inserte los datos correspondientes
![](assets/Pasted%20image%2020261210214228.png)
![](assets/Pasted%20image%2020261210214324.png)
#### 86. Recupere el cliente que más dinero ha gastado en cada categoría. Muestre la categoría, el cliente y el total gastado
![](assets/Pasted%20image%2020261210214342.png)

#### 87. Calcular cuánto ha vendido cada empleado en cada territorio.
![](assets/Pasted%20image%2020261210214427.png)
#### 88. Producto más vendido por región
![](assets/Pasted%20image%2020261210214459.png)
#### 89. Recupere el total del importe de las ventas de los empleados. Calcule el porcentaje de ventas. Agrupe por género ¿Quién vende más Female o Male? Calcula los porcentajes de cada uno.
![](assets/Pasted%20image%2020261210214526.png)

![](assets/Pasted%20image%2020261210214547.png)

#### 90. Recupere una lista de los productos que más crecieron en ventas de 1996 en comparación con 1998. Ordene de mayor a menor en el crecimiento.
![](assets/Pasted%20image%2020261210214617.png)
