 Descripción de la arquitectura de la base de datos (dump SQL).
 
![](https://github.com/ancasabu20841/ttghr/blob/master/schema.svg)


# Tabla "applications"
`Almacena solicitudes de empleo realizadas por los candidatos.`

**Campos:**

`id: Identificador único de la solicitud (clave primaria).`

`candidate_id: Identificador del candidato que realizó la solicitud.`

`job_id: Identificador del trabajo al que se aplicó.`

`created_at: Fecha y hora de creación de la solicitud.`

`updated_at: Fecha y hora de la última actualización de la solicitud.`

**Índices:**

`candidate_id: Relación con la tabla de candidatos.`

`job_id: Relación con la tabla de trabajos.`


# Tabla "candidates"
`Almacena información sobre los candidatos.`

**Campos:**
`id: Identificador único del candidato (clave primaria).`

`first_name: Nombre del candidato.`

`last_name: Apellido del candidato.`

`email: Correo electrónico del candidato (debe ser único).`

`password: Contraseña del candidato.`

`phone: Número de teléfono del candidato.`

`cv: Ruta al currículum vitae del candidato.`

`user_id: Identificador del usuario asociado al candidato.`

`created_at: Fecha y hora de creación del registro.`

`updated_at: Fecha y hora de la última actualización del registro.`


** Índices:**
`email: Índice único para garantizar la unicidad del correo electrónico.`
`user_id: Índice con la tabla de usuarios.`


