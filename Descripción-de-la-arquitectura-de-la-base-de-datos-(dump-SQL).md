 Descripción de la arquitectura de la base de datos (dump SQL).
 
![](https://github.com/ancasabu20841/ttghr/blob/master/schema.svg)


Tabla "applications":
Almacena solicitudes de empleo realizadas por los candidatos.
Campos:
id: Identificador único de la solicitud (clave primaria).
candidate_id: Identificador del candidato que realizó la solicitud.
job_id: Identificador del trabajo al que se aplicó.
created_at: Fecha y hora de creación de la solicitud.
updated_at: Fecha y hora de la última actualización de la solicitud.
Índices:
candidate_id: Índice para mejorar el rendimiento de consultas que involucran el campo candidate_id.
job_id: Índice para mejorar el rendimiento de consultas que involucran el campo job_id.
Tabla "candidates":
Almacena información sobre los candidatos.
Campos:
id: Identificador único del candidato (clave primaria).
first_name: Nombre del candidato.
last_name: Apellido del candidato.
email: Correo electrónico del candidato (debe ser único).
password: Contraseña del candidato.
phone: Número de teléfono del candidato.
cv: Ruta al currículum vitae del candidato.
user_id: Identificador del usuario asociado al candidato.
created_at: Fecha y hora de creación del registro.
updated_at: Fecha y hora de la última actualización del registro.
Índices:
email: Índice único para garantizar la unicidad del correo electrónico.
user_id: Índice para mejorar el rendimiento de consultas que involucran el campo user_id.
Tabla "employers":
Almacena información sobre los empleadores.
Campos:
id: Identificador único del empleador (clave primaria).
company_name: Nombre de la empresa empleadora.
address: Dirección de la empresa.
email: Correo electrónico del empleador (debe ser único).
password: Contraseña del empleador.
phone: Número de teléfono del empleador.
user_id: Identificador del usuario asociado al empleador.
created_at: Fecha y hora de creación del registro.
updated_at: Fecha y hora de la última actualización del registro.
Índices:
email: Índice único para garantizar la unicidad del correo electrónico.
user_id: Índice para mejorar el rendimiento de consultas que involucran el campo user_id.
Tabla "jobs":
Almacena información sobre los trabajos disponibles.
Campos:
id: Identificador único del trabajo (clave primaria).
employer_id: Identificador del empleador que publicó el trabajo.
title: Título del trabajo.
description: Descripción del trabajo.
available: Indica si el trabajo está disponible (1) o no (0).
created_at: Fecha y hora de creación del registro.
updated_at: Fecha y hora de la última actualización del registro.
Índices:
employer_id: Índice para mejorar el rendimiento de consultas que involucran el campo employer_id.
Tabla "users":
Almacena información sobre los usuarios del sistema.
Campos:
id: Identificador único del usuario (clave primaria).
name: Nombre del usuario.
email: Correo electrónico del usuario (debe ser único).
user_type: Tipo de usuario.
email_verified_at: Fecha y hora en la que se verificó el correo electrónico del usuario.
password: Contraseña del usuario.
remember_token: Token para recordar al usuario en sesiones posteriores.
created_at: Fecha y hora de creación del registro.
updated_at: Fecha y hora de la última actualización del registro.
Índices:
email: Índice único para garantizar la unicidad del correo electrónico.