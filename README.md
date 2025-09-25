Victimas Minas Anti-personas

# 

**RENE VILLAZON BASTIDAS**

**S2**

**PEDRO FELIPE GÓMEZ BONILLA**

**CAMPUSLANDS**

**CAJASAN\
RUTA NODE**

**BUCARAMANGA**

**2025**

Tabla de Contenidos

>[Introducción](#introducción)
>
>[Caso de Estudio](#caso-de-estudio)
>
>[Planificación](#planificación)
>
> [Construcción del Modelo Conceptual
>](#construcción-del-modelo-conceptual)
>
> [Descripción](#descripción)
>
> [Gráfica](#gráfica)
>
> [Descripción Técnica](#descripción-técnica)
>
> [Construcción del Modelo Lógico](#construcción-del-modelo-lógico)
>
> [Descripción](#descripción-1)
>
> [Gráfica](#gráfica-1)
>
> [Descripción Técnica](#descripción-técnica-1)
>
> [Normalización del Modelo Lógico](#normalización-del-modelo-lógico)
>
> [Primera Forma Normal (1FN)](#primera-forma-normal-1fn)
>
> [Descripción](#descripción-2)
>
> [Gráfica](#gráfica-2)
>
> [Descripción Técnica](#descripción-técnica-2)
>
> [Segunda Forma Normal (2FN)](#segunda-forma-normal-2fn)
>
> [Descripción](#descripción-3)
>
> [Gráfica](#gráfica-3)
>
> [Descripción Técnica](#descripción-técnica-3)
>
> [Tercera Forma Normal (3FN)](#tercera-forma-normal-3fn)
>
> [Descripción](#descripción-4)
>
> [Gráfica](#gráfica-4)
>
> [Descripción Técnica](#descripción-técnica-4)
>
> [Construcción del Modelo Físico](#construcción-del-modelo-físico)
>
> [Descripción](#descripción-5)
>
> [Código](#código)
>
> [Descripción Técnica](#descripción-técnica-5)
>
> [Diagrama E-R](#diagrama-e-r)
>
> [Descripción](#descripción-6)
>
> [Gráfica](#gráfica-5)
>
> [Descripción Técnica](#descripción-técnica-6)
>
> [Tablas](#tablas)
>
> [Descripción](#descripción-7)
>
> [Gráfica](#gráfica-6)
>
> [Descripción Técnica](#descripción-técnica-7)
>
> [Relaciones entre Tablas](#relaciones-entre-tablas)
>
> [Descripción](#descripción-8)
>
> [Gráfica](#gráfica-7)
>
> [Descripción Técnica](#descripción-técnica-8)
>
> [Inserción de Datos](#inserción-de-datos)
>
> [Descripción](#descripción-9)
>
> [Gráfica](#gráfica-8)
>
> [Descripción Técnica](#descripción-técnica-9)
>
>[Referencias](#referencias)

# 

# Introducción

El presente proyecto tiene como propósito diseñar, modelar e implementar un Sistema de Informacion orientado al registro, organización y análisis de la información relacionada con las víctimas de minas antipersonales en el territorio colombiano. En este trabajo se describe el proceso de análisis de requerimientos, construcción del modelo conceptual, aplicación de técnicas de normalización para obtener un modelo lógico optimizado y, finalmente, el desarrollo del modelo físico mediante la implementación en un sistema gestor de bases de datos. La base de datos resultante busca garantizar integridad, consistencia y accesibilidad de los datos, permitiendo consultas9o que contribuyan al seguimiento, prevención y atención de incidentes relacionados con minas antipersonales.

# 


# Caso de Estudio

El Departamento Administrativo de la Presidencia de la República (DAPRE), a través del portal datos.gov.co, publica un conjunto de datos abiertos que proporciona información sobre los establecimientos educativos oficiales y privados del país según los estudios recopilados desde el año 1991 hasta el día decimonoveno del mes primero al año 2024 por el Departamento Administrativo Nacional de Estadística (DANE). Este conjunto incluye variables como el nombre del establecimiento, código DANE, ubicación geográfica (departamento y municipio), sector (rural o urbano) y estado de funcionamiento.

Aunque los datos están en disposición al público, se encuentran en formato CSV para un total de doce mil trecientos noventa registros, impidiendo la facilidad en los proceso de interpretación y análisis por parte de los usuarios. Además, no es permitido visualizarlos de manera organizada y consultar esta información de manera interactiva y estructurada, limitando su manejo apropiado por cada segregación.

# Planificación

## Construcción del Modelo Conceptual

Un modelo conceptual es una descripción de alto nivel de las necesidades de información que subyacen al diseño de una base de datos. Representa los conceptos principales de tu base de datos y las relaciones entre ellos. A menudo se representa gráficamente mediante un diagrama de flujo u otro tipo de diagrama.

### Descripción

El modelo conceptual representa de manera abstracta la información necesaria para registrar, organizar y analizar **eventos** ocurridos en diferentes ubicaciones geográficas y en distintos contextos.  

En el centro del modelo se encuentra la entidad **EVENTO**, que concentra la información principal y se relaciona con múltiples entidades auxiliares que le proporcionan contexto:  

- **Ubicación geográfica** mediante **DEPARTAMENTO → MUNICIPIO → ÁREA** y **SITIO** (asociado a una **UBICACIÓN** con coordenadas).  
- **Clasificación del evento** mediante catálogos como **TIPO DE EVENTO**, **ACTIVIDAD**, **CONDICIÓN**, **ESTADO**, **GÉNERO**, **GRUPO ÉTNICO** y **RANGO DE EDAD**.  
- **Información temporal** mediante la entidad **FECHA**, que guarda el mes y año de ocurrencia.  

### Gráfica
<img src="./media/Minas.drawio (1).png" >

### Descripción Técnica

<code style="color:red;">DEPARTAMENTO</code>
- <code style="color:red;">idDepartamento</code>: Identificador único del departamento (PK).  
- <code style="color:red;">codDepartamento</code>: Código oficial del departamento.  
- <code style="color:red;">nombre</code>: Nombre del departamento.  

---

<code style="color:red;">MUNICIPIO</code>
- <code style="color:red;">idMunicipio</code>: Identificador único del municipio (PK).  
- <code style="color:red;">idDepartamento</code>: Identificador del departamento al que pertenece (FK).  
- <code style="color:red;">codMunicipio</code>: Código oficial del municipio.  
- <code style="color:red;">nombre</code>: Nombre del municipio.  

---

<code style="color:red;">AREA</code>
- <code style="color:red;">idArea</code>: Identificador único del área (PK).
- <code style="color:red;">idMunicipio</code>: Identificador del municipio al que pertenece (FK).  
- <code style="color:red;">nombre</code>: Nombre del área.  

---

<code style="color:red;">EVENTO</code>
- <code style="color:red;">idEvento</code>: Identificador único del evento (PK).
- <code style="color:red;">idMunicipio</code>: Identificador del municipio asociado (FK).  
- <code style="color:red;">idArea</code>: Identificador del área asociada (FK).  
- <code style="color:red;">idRangeEdad</code>: Identificador del rango de edad (FK).  
- <code style="color:red;">idSitio</code>: Identificador del sitio donde ocurre el evento (FK).  
- <code style="color:red;">idGrupoEtnico</code>: Identificador del grupo étnico asociado (FK).  
- <code style="color:red;">idActividad</code>: Identificador de la actividad (FK).  
- <code style="color:red;">idFecha</code>: Identificador de la fecha del evento (FK).  
- <code style="color:red;">idTipoEvento</code>: Identificador del tipo de evento (FK).  
- <code style="color:red;">idCondicion</code>: Identificador de la condición (FK).  
- <code style="color:red;">idGenero</code>: Identificador del género (FK).  
- <code style="color:red;">idEstado</code>: Identificador del estado (FK).  

---

<code style="color:red;">RANGOEDAD</code>
- <code style="color:red;">idRangeEdad</code>: Identificador único del rango de edad (PK).
- <code style="color:red;">rango</code>: Valor booleano o descriptor del rango de edad.  

---

<code style="color:red;">GRUPOETNICO</code>
- <code style="color:red;">idGrupoEtnico</code>: Identificador único del grupo étnico (PK).
- <code style="color:red;">descripcion</code>: Descripción o nombre del grupo étnico.  

---

<code style="color:red;">GENERO</code>
- <code style="color:red;">idGenero</code>: Identificador único del género (PK).  
- <code style="color:red;">descripcion</code>: Descripción del género (masculino, femenino, otro).  

---

<code style="color:red;">ESTADO</code>
- <code style="color:red;">idEstado</code>: Identificador único del estado (PK).  
- <code style="color:red;">descripcion</code>: Estado o condición del evento.  

---

<code style="color:red;">CONDICION</code>
- <code style="color:red;">idCondicion</code>: Identificador único de la condición (PK).  
- <code style="color:red;">descripcion</code>: Descripción de la condición asociada al evento.  

---

<code style="color:red;">TIPOEVENTO</code>
- <code style="color:red;">idTipoEvento</code>: Identificador único del tipo de evento (PK).  
- <code style="color:red;">descripcion</code>: Descripción del tipo de evento.  

---

<code style="color:red;">ACTIVIDAD</code>
- <code style="color:red;">idActividad</code>: Identificador único de la actividad (PK).  
- <code style="color:red;">descripcion</code>: Descripción de la actividad realizada.  

---

<code style="color:red;">UBICACION</code>
- <code style="color:red;">idUbicacion</code>: Identificador único de la ubicación (PK).  
- <code style="color:red;">latitud</code>: Coordenada de latitud.  
- <code style="color:red;">longitud</code>: Coordenada de longitud.  

---

<code style="color:red;">SITIO</code>
- <code style="color:red;">idSitio</code>: Identificador único del sitio (PK).  
- <code style="color:red;">idUbicacion</code>: Identificador de la ubicación geográfica (FK).  
- <code style="color:red;">descripcion</code>: Descripción del sitio.  

---

<code style="color:red;">FECHA</code>
- <code style="color:red;">idFecha</code>: Identificador único de la fecha (PK).  
- <code style="color:red;">mes</code>: Mes en que ocurre el evento.  
- <code style="color:red;">ano</code>: Año en que ocurre el evento.  

## Construcción del Modelo Lógico

es una representación que define cómo se organizan y estructuran los datos dentro de una base de datos. Este modelo se centra en las entidades, atributos y relaciones entre los datos, proporcionando un esquema claro que facilita la comprensión y gestión de la información.

### Descripción

El modelo lógico propuesto representa un sistema para registrar y gestionar **eventos**, considerando su ubicación geográfica, características sociodemográficas y contexto.  
Cada **evento** se describe mediante un conjunto de atributos y está relacionado con varias entidades que permiten caracterizarlo de manera detallada, tales como el municipio, el área, el sitio donde ocurrió, el rango de edad de los involucrados, su grupo étnico, género, condición y estado.  

La estructura general sigue un enfoque **jerárquico** y **normalizado**:  
- Se definen entidades para **catálogos de referencia** (género, grupo étnico, estado, condición, tipo de evento, actividad).
- Se manejan **entidades geográficas** (departamento, municipio, área, sitio, ubicación) que permiten ubicar espacialmente los eventos.  
- Se incluye una **entidad fecha** para registrar el periodo de ocurrencia (mes y año).  

El modelo busca garantizar integridad, consistencia y facilidad de consulta para análisis estadístico y generación de reportes.

### Gráfica

```mermaid
erDiagram
	direction TB
	AREA {
		int idArea PK ""  
		int idMunicipio FK ""  
		varchar nombre  ""  
	}
	GRUPOETNICO {
		int idGrupoEtnico PK ""  
		varchar descripcion  ""  
	}
	GENERO {
		int idGenero PK ""  
		varchar descripcion  ""  
	}
	ESTADO {
		int idEstado PK ""  
		varchar descripcion  ""  
	}
	CONDICION {
		int idCondicion PK ""  
		varchar descripcion  ""  
	}
	TIPOEVENTO {
		int idTipoEvento PK ""  
		varchar descripcion  ""  
	}
	ACTIVIDAD {
		int idActividad PK ""  
		varchar descripcion  ""  
	}
	UBICACION {
		int idUbicacion PK ""  
		varchar latitud  ""  
		varchar longitud  ""  
	}
	FECHA {
		int idFecha PK ""  
		int mes  ""  
		int ano  ""  
	}
	EVENTO {
		int idEvento PK ""  
		int idMunicipio FK ""  
		int idArea FK ""  
		int idRangeEdad FK ""  
		int idSitio FK ""  
		int idGrupoEtnico FK ""  
		int idActividad FK ""  
		int idFecha FK ""  
		int idTipoEvento FK ""  
		int idCondicion FK ""  
		int idGenero FK ""  
		int idEstado FK ""  
	}
	RANGOEDAD {
		int idRangeEdad PK ""  
		boolean rango  ""  
	}
	MUNICIPIO {
		int idMunicipio PK ""  
		int idDepartamento FK ""  
		int codMunicipio  ""  
		varchar nombre  ""  
	}
	DEPARTAMENTO {
		int idDepartamento PK ""  
		int codDepartamento  ""  
		varchar nombre  ""  
	}
	SITIO {
		int idSitio PK ""  
		int idUbicacion  ""  
		varchar descripcion  ""  
	}

	DEPARTAMENTO||--o{MUNICIPIO:"  "
	MUNICIPIO||--o{AREA:"  "
	MUNICIPIO||--o{EVENTO:"  "
	AREA||--o{EVENTO:"  "
	RANGOEDAD||--o{EVENTO:"  "
	SITIO||--o{EVENTO:"  "
	GRUPOETNICO||--o{EVENTO:"  "
	GENERO||--o{EVENTO:"  "
	ESTADO||--o{EVENTO:"  "
	CONDICION||--o{EVENTO:"  "
	TIPOEVENTO||--o{EVENTO:"  "
	ACTIVIDAD||--o{EVENTO:"  "
	UBICACION||--o{SITIO:"  "
	FECHA||--o{EVENTO:"  "

```


### Descripción Técnica

El modelo lógico se compone de las siguientes entidades y relaciones:

### Entidades y Atributos

- <code style="color:red">**DEPARTAMENTO**</code>  
  - <code style="color:red">idDepartamento</code> `INT` PK 
  - <code style="color:red">codDepartamento</code> `INT`  
  - <code style="color:red">nombre</code> `VARCHAR(100)`  

- <code style="color:red">**MUNICIPIO**</code>  
  - <code style="color:red">idMunicipio</code> `INT` PK 
  - <code style="color:red">idDepartamento</code> `INT`FK  
  - <code style="color:red">codMunicipio</code> `INT`  
  - <code style="color:red">nombre</code> `VARCHAR(100)`  

- <code style="color:red">**AREA**</code>  
  - <code style="color:red">idArea</code> `INT` PK 
  - <code style="color:red">idMunicipio</code> `INT`FK  
  - <code style="color:red">nombre</code> `VARCHAR(100)`  

- <code style="color:red">**UBICACION**</code>  
  - <code style="color:red">idUbicacion</code> `INT` PK 
  - <code style="color:red">latitud</code> `VARCHAR(20)`  
  - <code style="color:red">longitud</code> `VARCHAR(20)`  

- <code style="color:red">**SITIO**</code>  
  - <code style="color:red">idSitio</code> `INT` PK 
  - <code style="color:red">idUbicacion</code> `INT`FK  
  - <code style="color:red">descripcion</code> `VARCHAR(150)`  

- <code style="color:red">**RANGOEDAD**</code>  
  - <code style="color:red">idRangeEdad</code> `INT` PK 
  - <code style="color:red">rango</code> `BOOLEAN`  

- <code style="color:red">**GRUPOETNICO**</code>  
  - <code style="color:red">idGrupoEtnico</code> `INT` PK 
  - <code style="color:red">descripcion</code> `VARCHAR(100)`  

- <code style="color:red">**GENERO**</code>  
  - <code style="color:red">idGenero</code> `INT` PK 
  - <code style="color:red">descripcion</code> `VARCHAR(50)`  

- <code style="color:red">**ESTADO**</code>  
  - <code style="color:red">idEstado</code> `INT` PK 
  - <code style="color:red">descripcion</code> `VARCHAR(50)`  

- <code style="color:red">**CONDICION**</code>  
  - <code style="color:red">idCondicion</code> `INT` PK 
  - <code style="color:red">descripcion</code> `VARCHAR(100)`  

- <code style="color:red">**TIPOEVENTO**</code>  
  - <code style="color:red">idTipoEvento</code> `INT` PK 
  - <code style="color:red">descripcion</code> `VARCHAR(100)`  

- <code style="color:red">**ACTIVIDAD**</code>  
  - <code style="color:red">idActividad</code> `INT` PK
  - <code style="color:red">descripcion</code> `VARCHAR(100)`  

- <code style="color:red">**FECHA**</code>  
  - <code style="color:red">idFecha</code> `INT` PK
  - <code style="color:red">mes</code> `INT`  
  - <code style="color:red">ano</code> `INT`  

- <code style="color:red">**EVENTO**</code>  
  - <code style="color:red">idEvento</code> `INT` PK
  - <code style="color:red">idMunicipio</code> `INT`FK  
  - <code style="color:red">idArea</code> `INT`FK  
  - <code style="color:red">idRangeEdad</code> `INT`FK  
  - <code style="color:red">idSitio</code> `INT`FK  
  - <code style="color:red">idGrupoEtnico</code> `INT`FK  
  - <code style="color:red">idActividad</code> `INT`FK  
  - <code style="color:red">idFecha</code> `INT`FK  
  - <code style="color:red">idTipoEvento</code> `INT`FK  
  - <code style="color:red">idCondicion</code> `INT`FK  
  - <code style="color:red">idGenero</code> `INT`FK  
  - <code style="color:red">idEstado</code> `INT`FK  

## Normalización del Modelo Lógico

La normalización del modelo lógico es un proceso crucial en la gestión de bases de datos que busca optimizar la estructura de datos y mejorar la eficiencia de la información. Existen varias formas normales, cada una con sus propias reglas y objetivos:

### Primera Forma Normal (1FN)

En Primera Forma Normal cada columna de una tabla debe contener un único valor y no hay anidación de datos. Además, cada fila de una tabla debe ser única, lo que significa que no hay dos filas en una tabla que puedan tener los mismos valores en todas las columnas.

#### Descripción

La aplicación de la **Primera Forma Normal (1FN)** en el modelo lógico garantiza que todas las tablas cumplan con las siguientes condiciones:

- Cada **atributo es atómico**, es decir, no existen columnas con listas, conjuntos o valores compuestos.
- Cada **registro es único**, identificado por una **clave primaria** que no se repite.
- No existen **grupos de atributos repetidos** en la misma tabla.
- Cada valor de columna pertenece a un **único dominio** de datos.

De esta manera, se evita la redundancia dentro de cada registro y se asegura que la información esté correctamente estructurada para consultas y mantenimientos futuros.

#### Gráfica

#### Descripción Técnica

##### <code style="color:red;">DEPARTAMENTO</code>  
Cumple con 1FN porque todos sus atributos son atómicos, no existen valores multivaluados ni repetición de grupos de datos. Cada registro representa un único departamento.

##### <code style="color:red;">MUNICIPIO</code>  
Cumple con 1FN porque cada fila representa un municipio único, todos los atributos contienen valores indivisibles y no existen listas ni agrupaciones de valores en una misma columna.

##### <code style="color:red;">AREA</code>  
Cumple con 1FN porque los datos de cada área están normalizados y no existen atributos compuestos ni duplicidad de registros para la misma área.

##### <code style="color:red;">EVENTO</code>  
Cumple con 1FN ya que cada fila representa un único evento. Todos sus atributos son valores atómicos (referencias a otras tablas mediante FK) y no existen listas de valores dentro de un mismo campo.

##### <code style="color:red;">RANGOEDAD</code>  
Cumple con 1FN porque cada registro corresponde a un rango de edad único y no existen datos repetidos ni columnas con múltiples valores.

##### <code style="color:red;">GRUPOETNICO</code>  
Cumple con 1FN ya que cada fila representa un solo grupo étnico. Los datos son atómicos y no existen atributos multivaluados.

##### <code style="color:red;">GENERO</code>  
Cumple con 1FN porque cada registro es un género único y no hay valores repetidos en columnas ni grupos de datos duplicados.

##### <code style="color:red;">ESTADO</code>  
Cumple con 1FN porque cada fila representa un estado único de un evento y los atributos son indivisibles.

##### <code style="color:red;">CONDICION</code>  
Cumple con 1FN ya que cada condición se almacena en un registro único y sin valores compuestos.

##### <code style="color:red;">TIPOEVENTO</code>  
Cumple con 1FN porque cada fila describe un tipo de evento único, con datos atómicos y sin redundancia dentro de la tabla.

##### <code style="color:red;">ACTIVIDAD</code>  
Cumple con 1FN porque los datos de actividad son atómicos y cada registro es independiente y único.

##### <code style="color:red;">UBICACION</code>  
Cumple con 1FN porque cada registro contiene una única combinación de coordenadas latitud/longitud y no existen columnas con valores múltiples.

##### <code style="color:red;">SITIO</code>  
Cumple con 1FN porque cada registro es un sitio único y las columnas no contienen datos compuestos ni repetidos.

##### <code style="color:red;">FECHA</code>  
Cumple con 1FN ya que cada fila representa una única fecha y no existen columnas con listas de valores para meses o años.

### Segunda Forma Normal (2FN)

La **Segunda Forma Normal (2FN)** se alcanza cuando el modelo ya está en 1FN **y todos los atributos no clave dependen por completo de la clave primaria**, eliminando dependencias parciales.

#### Descripción

En el modelo lógico, todas las tablas cumplen 2FN porque:
- Cada tabla tiene **una clave primaria simple**, excepto EVENTO que usa una clave primaria compuesta de un solo campo (idEvento), por lo que no hay dependencias parciales.
- Todos los atributos dependen únicamente de su clave primaria y no de parte de ella.
- No existen atributos redundantes que dependan de una clave foránea o de un subconjunto de la clave primaria.

#### Gráfica

*(Se puede reutilizar el diagrama ER ya que no cambia la estructura en 2FN)*

#### Descripción Técnica

##### <code style="color:red;">DEPARTAMENTO</code>  
Cumple con 2FN porque todos los atributos (código y nombre) dependen únicamente de <code style="color:red;">idDepartamento</code>.

##### <code style="color:red;">MUNICIPIO</code>  
Cumple con 2FN porque sus atributos dependen completamente de <code style="color:red;">idMunicipio</code> y no hay dependencias parciales.

##### <code style="color:red;">AREA</code>  
Cumple con 2FN ya que todos los datos dependen de <code style="color:red;">idArea</code> y no hay dependencia parcial de <code style="color:red;">idMunicipio</code>.

##### <code style="color:red;">EVENTO</code>  
Cumple con 2FN porque cada atributo depende exclusivamente de <code style="color:red;">idEvento</code>, no existen dependencias de un subconjunto de columnas.

##### <code style="color:red;">RANGOEDAD</code>  
Cumple con 2FN ya que <code style="color:red;">rango</code> depende solo de <code style="color:red;">idRangeEdad</code>.

##### <code style="color:red;">GRUPOETNICO</code>  
Cumple con 2FN porque <code style="color:red;">descripcion</code> depende únicamente de <code style="color:red;">idGrupoEtnico</code>.

##### <code style="color:red;">GENERO</code>  
Cumple con 2FN ya que <code style="color:red;">descripcion</code> depende completamente de <code style="color:red;">idGenero</code>.

##### <code style="color:red;">ESTADO</code>  
Cumple con 2FN porque su descripción depende solo de <code style="color:red;">idEstado</code>.

##### <code style="color:red;">CONDICION</code>  
Cumple con 2FN ya que no existen dependencias parciales y la descripción depende solo de <code style="color:red;">idCondicion</code>.

##### <code style="color:red;">TIPOEVENTO</code>  
Cumple con 2FN porque <code style="color:red;">descripcion</code> depende únicamente de <code style="color:red;">idTipoEvento</code>.

##### <code style="color:red;">ACTIVIDAD</code>  
Cumple con 2FN ya que <code style="color:red;">descripcion</code> depende completamente de <code style="color:red;">idActividad</code>.

##### <code style="color:red;">UBICACION</code>  
Cumple con 2FN porque <code style="color:red;">latitud</code> y <code style="color:red;">longitud</code> dependen únicamente de <code style="color:red;">idUbicacion</code>.

##### <code style="color:red;">SITIO</code>  
Cumple con 2FN ya que <code style="color:red;">descripcion</code> depende solo de <code style="color:red;">idSitio</code> y no de <code style="color:red;">idUbicacion</code>.

##### <code style="color:red;">FECHA</code>  
Cumple con 2FN porque <code style="color:red;">mes</code> y <code style="color:red;">ano</code> dependen totalmente de <code style="color:red;">idFecha</code>.

---

### Tercera Forma Normal (3FN)

La **Tercera Forma Normal (3FN)** se logra cuando el modelo ya está en 2FN **y no existen dependencias transitivas**, es decir, ningún atributo no clave depende de otro atributo no clave.

#### Descripción

En el modelo lógico, todas las tablas cumplen 3FN porque:
- Ningún atributo no clave depende de otro atributo no clave.
- Las dependencias existentes son únicamente entre claves primarias y sus atributos dependientes.
- No existen atributos calculados ni columnas que deriven su valor de otros atributos no clave.

#### Gráfica

*(El mismo diagrama ER sigue representando correctamente la 3FN)*

#### Descripción Técnica

##### <code style="color:red;">DEPARTAMENTO</code>  
Cumple con 3FN porque no existen atributos que dependan de <code style="color:red;">codDepartamento</code> o <code style="color:red;">nombre</code>; todos dependen de la clave primaria.

##### <code style="color:red;">MUNICIPIO</code>  
Cumple con 3FN ya que <code style="color:red;">codMunicipio</code> y <code style="color:red;">nombre</code> dependen solo de <code style="color:red;">idMunicipio</code> y no de <code style="color:red;">idDepartamento</code>.

##### <code style="color:red;">AREA</code>  
Cumple con 3FN porque <code style="color:red;">nombre</code> depende únicamente de <code style="color:red;">idArea</code> y no de <code style="color:red;">idMunicipio</code>.

##### <code style="color:red;">EVENTO</code>  
Cumple con 3FN ya que todos los atributos son claves foráneas o la clave primaria <code style="color:red;">idEvento</code>, no hay dependencias transitivas entre atributos.

##### <code style="color:red;">RANGOEDAD</code>  
Cumple con 3FN porque <code style="color:red;">rango</code> depende solo de <code style="color:red;">idRangeEdad</code>.

##### <code style="color:red;">GRUPOETNICO</code>  
Cumple con 3FN ya que no hay atributos que dependan de <code style="color:red;">descripcion</code>.

##### <code style="color:red;">GENERO</code>  
Cumple con 3FN porque <code style="color:red;">descripcion</code> depende exclusivamente de <code style="color:red;">idGenero</code>.

##### <code style="color:red;">ESTADO</code>  
Cumple con 3FN ya que su descripción depende únicamente de la clave primaria.

##### <code style="color:red;">CONDICION</code>  
Cumple con 3FN porque no existen dependencias entre atributos no clave.

##### <code style="color:red;">TIPOEVENTO</code>  
Cumple con 3FN ya que no hay atributos que dependan de <code style="color:red;">descripcion</code>.

##### <code style="color:red;">ACTIVIDAD</code>  
Cumple con 3FN porque su descripción depende solo de <code style="color:red;">idActividad</code>.

##### <code style="color:red;">UBICACION</code>  
Cumple con 3FN ya que <code style="color:red;">latitud</code> y <code style="color:red;">longitud</code> dependen exclusivamente de la clave primaria.

##### <code style="color:red;">SITIO</code>  
Cumple con 3FN porque <code style="color:red;">descripcion</code> depende únicamente de <code style="color:red;">idSitio</code> y no de <code style="color:red;">idUbicacion</code>.

##### <code style="color:red;">FECHA</code>  
Cumple con 3FN ya que no existen dependencias transitivas entre <code style="color:red;">mes</code> y <code style="color:red;">ano</code>.

## Construcción del Modelo Físico

La construcción del **Modelo Físico** consiste en transformar el **modelo lógico** en un conjunto de sentencias SQL que permiten crear las tablas, columnas, claves primarias, claves foráneas y restricciones necesarias para almacenar la información en una base de datos relacional.  

En este paso se definen los **tipos de datos**, **longitudes de campos**, **restricciones de integridad** y **relaciones** entre las entidades previamente diseñadas en el modelo lógico. El resultado final es un **esquema físico implementable** en un sistema gestor de bases de datos (DBMS).

### Descripción

El modelo físico se diseñó para garantizar:
- **Integridad referencial** entre las tablas mediante el uso de **claves foráneas**.
- **Optimización en almacenamiento** usando tipos de datos apropiados para cada atributo.
- **Facilidad de mantenimiento y escalabilidad**, permitiendo futuras modificaciones sin romper la estructura.
- **Compatibilidad con MySQL**, asegurando que el script sea ejecutable en este gestor de base de datos.

### Código

```sql
-- Creación de la base de datos
CREATE DATABASE IF NOT EXISTS Situacion_Victimas_Minas_Antipersonales;

USE Situacion_Victimas_Minas_Antipersonales;

-- Eliminación de tablas por si acaso
DROP TABLE IF EXISTS EVENTO;
DROP TABLE IF EXISTS FECHA;
DROP TABLE IF EXISTS RANGOEDAD;
DROP TABLE IF EXISTS UBICACION;
DROP TABLE IF EXISTS ACTIVIDAD;
DROP TABLE IF EXISTS TIPOEVENTO;
DROP TABLE IF EXISTS CONDICION;
DROP TABLE IF EXISTS ESTADO;
DROP TABLE IF EXISTS GENERO;
DROP TABLE IF EXISTS GRUPOETNICO;
DROP TABLE IF EXISTS SITIO;
DROP TABLE IF EXISTS AREA;
DROP TABLE IF EXISTS MUNICIPIO;
DROP TABLE IF EXISTS DEPARTAMENTO;

-- Creación de las tablas
CREATE TABLE DEPARTAMENTO (
    idDepartamento INT PRIMARY KEY AUTO_INCREMENT,
    codDepartamento INT NOT NULL,
    nombre VARCHAR(255) NOT NULL
);

CREATE TABLE MUNICIPIO (
    idMunicipio INT PRIMARY KEY AUTO_INCREMENT,
    idDepartamento INT NOT NULL,
    codMunicipio INT NOT NULL,
    nombre VARCHAR(255) NOT NULL,
    FOREIGN KEY (idDepartamento) REFERENCES DEPARTAMENTO(idDepartamento)
);

CREATE TABLE AREA (
    idArea INT PRIMARY KEY AUTO_INCREMENT,
    idMunicipio INT NOT NULL,
    nombre VARCHAR(255) NOT NULL,
    FOREIGN KEY (idMunicipio) REFERENCES MUNICIPIO(idMunicipio)
);

CREATE TABLE SITIO (
    idSitio INT PRIMARY KEY AUTO_INCREMENT,
    descripcion VARCHAR(255) NOT NULL
);

CREATE TABLE GRUPOETNICO (
    idGrupoEtnico INT PRIMARY KEY AUTO_INCREMENT,
    descripcion VARCHAR(255) NOT NULL
);

CREATE TABLE GENERO (
    idGenero INT PRIMARY KEY AUTO_INCREMENT,
    descripcion VARCHAR(255) NOT NULL
);

CREATE TABLE ESTADO (
    idEstado INT PRIMARY KEY AUTO_INCREMENT,
    descripcion VARCHAR(255) NOT NULL
);

CREATE TABLE CONDICION (
    idCondicion INT PRIMARY KEY AUTO_INCREMENT,
    descripcion VARCHAR(255) NOT NULL
);

CREATE TABLE TIPOEVENTO (
    idTipoEvento INT PRIMARY KEY AUTO_INCREMENT,
    descripcion VARCHAR(255) NOT NULL
);

CREATE TABLE ACTIVIDAD (
    idActividad INT PRIMARY KEY AUTO_INCREMENT,
    descripcion VARCHAR(255) NOT NULL
);

CREATE TABLE UBICACION (
    idUbicacion INT PRIMARY KEY AUTO_INCREMENT,
    latitud VARCHAR(255) NOT NULL,
    longitud VARCHAR(255) NOT NULL
);

CREATE TABLE FECHA (
    idFecha INT PRIMARY KEY AUTO_INCREMENT,
    mes INT NOT NULL,
    ano INT NOT NULL
);

CREATE TABLE RANGOEDAD (
    idRangeEdad INT PRIMARY KEY AUTO_INCREMENT,
    rango BOOLEAN NOT NULL
);

CREATE TABLE EVENTO (
    idEvento INT PRIMARY KEY AUTO_INCREMENT,
    idMunicipio INT NOT NULL,
    idArea INT NOT NULL,
    idRangeEdad INT NOT NULL,
    idSitio INT NOT NULL,
    idGrupoEtnico INT NOT NULL,
    idActividad INT NOT NULL,
    idFecha INT NOT NULL,
    idTipoEvento INT NOT NULL,
    idCondicion INT NOT NULL,
    idGenero INT NOT NULL,
    idEstado INT NOT NULL,
    FOREIGN KEY (idMunicipio) REFERENCES MUNICIPIO(idMunicipio),
    FOREIGN KEY (idArea) REFERENCES AREA(idArea),
    FOREIGN KEY (idRangeEdad) REFERENCES RANGOEDAD(idRangeEdad),
    FOREIGN KEY (idSitio) REFERENCES SITIO(idSitio),
    FOREIGN KEY (idGrupoEtnico) REFERENCES GRUPOETNICO(idGrupoEtnico),
    FOREIGN KEY (idActividad) REFERENCES ACTIVIDAD(idActividad),
    FOREIGN KEY (idFecha) REFERENCES FECHA(idFecha),
    FOREIGN KEY (idTipoEvento) REFERENCES TIPOEVENTO(idTipoEvento),
    FOREIGN KEY (idCondicion) REFERENCES CONDICION(idCondicion),
    FOREIGN KEY (idGenero) REFERENCES GENERO(idGenero),
    FOREIGN KEY (idEstado) REFERENCES ESTADO(idEstado)
);
```
link de los inserts script: [Script SQL](./insertsSituacionVictimas.sql)