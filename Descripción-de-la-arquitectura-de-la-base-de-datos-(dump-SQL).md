 Descripción de la arquitectura de la base de datos (dump SQL).
 
![](https://github.com/ancasabu20841/ttghr/blob/master/schema.svg)


# Tabla "applications":
`Almacena solicitudes de empleo realizadas por los candidatos.`

** Campos:**

`id: Identificador único de la solicitud (clave primaria).`

`candidate_id: Identificador del candidato que realizó la solicitud.`

`job_id: Identificador del trabajo al que se aplicó.`

`created_at: Fecha y hora de creación de la solicitud.`

`updated_at: Fecha y hora de la última actualización de la solicitud.`

**Índices:**

`candidate_id: Relación con la tabla de candidatos.`

`job_id: Relación con la tabla de trabajos.`

