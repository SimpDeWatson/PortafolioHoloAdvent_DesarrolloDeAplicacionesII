# AXORA Academy · Archivo MySQL y lectura en Workbench

## Cómo elegir el material

- Para una instalación inicial, elija BASE_INICIAL_00_A_03.sql o los cuatro originales de instalación de 01_DESARROLLO/database. Ambos recorridos usan exactamente los mismos cuerpos SQL. No los ejecute dos veces.
- Para rastrear una modificación, busque su nombre de archivo en INDICE_SQL.csv. OBJETOS_DDL.csv señala líneas de creación o alteración, incluidos los índices dinámicos de 02. Son ocurrencias en textos de distintas fechas. Las repeticiones, las tablas temporales y las reversiones no representan objetos simultáneamente vigentes.
- Las relaciones, claves y restricciones están en 01_schema.sql y en las migraciones. Consulte también los dos juegos de COLUMNAS.csv, RELACIONES.csv y AXORA_EER.dbml del paquete 06. Los diagramas describen cortes históricos. El modelo final de Azure no se ha consultado.
- El código de aula en backend/src/main/resources/academico se conserva para practicar las actividades de los cursos. Es independiente de la instalación. Las consultas históricas de 04_DOCUMENTACION/BASE_DATOS_AXORA incluyen una reversión específica que queda fuera de la carga.

## Instalación inicial en un laboratorio independiente

1. En MySQL Workbench cree una conexión a una instancia desechable de MySQL 8.0.29 o posterior, con InnoDB y utf8mb4. Compruebe el servidor y el puerto. El nombre axora_academy debe estar libre. Si ya existe, deténgase y utilice otra instancia.
2. Use una cuenta autorizada para crear tablas, relaciones, índices, vistas y rutinas. Guarde sus credenciales fuera de los archivos de entrega. Abra File → Open SQL Script y elija BASE_INICIAL_00_A_03.sql.
3. Ejecute el archivo completo, incluidos los cambios de DELIMITER. Si prefiere separar pasos, abra en orden 00_create_database.sql, 01_schema.sql, 02_indexes.sql y 03_roles_seed.sql. Compruebe Action Output tras cada paso. Ante un error de DDL deténgase antes de continuar, ya que algunas sentencias confirman cambios automáticamente.
4. Actualice Schemas y expanda axora_academy. El DDL inicial define 35 tablas, cinco vistas y seis procedimientos. El archivo 02 incluye nueve sentencias de creación de índices condicionadas. Revise las columnas, las claves y las pestañas Foreign Keys e Indexes en el inspector de tablas.
5. Opcionalmente examine 04_demo_academico.sql en el laboratorio inicial. Para revisar el resultado consulte 05_queries_smoke_test.sql. Lea los requisitos de cada consulta 06 antes de usarla, porque algunas corresponden a versiones posteriores. Para una vista gráfica use Database → Reverse Engineer sobre la copia aislada.

## Límites de reproducción

El consolidado cubre la instalación inicial. El esquema de la entrega final requiere cambios posteriores. No existe un volcado final distribuible entre estos archivos. Los scripts 07 a 39 incluyen permisos para cuentas preexistentes, procedimientos con condiciones, instrucciones de reversión y pasos distintos que comparten prefijo. No los ejecute en bloque ni por orden alfabético. Revise el historial del esquema de destino y cada prerrequisito antes de seleccionar un paso.

33_rol_unico.sql contiene las siete definiciones CREATE TRIGGER localizadas. No se encontró una definición CREATE FUNCTION en los archivos recopilados. La migración 33 y 02_cohorte_universitaria.sql usan alias de dominio .invalid en esta copia. Esos controles de identidad no pueden validarse con los datos de la entrega. No los suprima. La cohorte exige cursos, cuentas y asignaciones previas. Las semillas y los scripts de retiro o verificación se conservan como material de estudio. No incluyen datos operativos de usuarios.

Las tablas de resultados personales, identificadores de muestras, respaldos privados, permisos de servidor y registros de integración permanecen fuera del paquete. Los enlaces de los informes históricos a esas evidencias internas no se distribuyen. No se ha ejecutado SQL durante la recopilación.
