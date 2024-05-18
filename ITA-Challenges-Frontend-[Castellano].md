## Challenge Project
ITA Challenges es una aplicación de la plataforma educativa IT Academy, diseñada para que los alumnos accedan a retos de programación, participen en actividades educativas y sigan su progreso, con el propósito de mejorar sus habilidades de programación. Desarrollada por Juniors Developers de IT Academy, la aplicación ofrece una interfaz intuitiva y eficiente.

Esta herramienta está dirigida a desarrolladores y otros profesionales de la comunidad IT Academy, incluyendo a alumnos que buscan perfeccionar sus habilidades y a mentores que proporcionan orientación y feedback. ITA Challenges fomenta el aprendizaje continuo y el desarrollo técnico a través de retos estructurados por niveles de dificultad y tipo de lenguaje.
<hr>



### Instalación

Los procedimientos para llevar a cabo la instalación están detallados en el siguiente [enlace](https://github.com/IT-Academy-BCN/ita-challenges-frontend).


### Configuración

Entre las principales herramientas y dependencias utilizadas se encuentran las siguientes:

- [Angular CLI](https://angular.io/cli) versión 17.1.2.
- [Node.js](https://nodejs.org/) versión 20.10.0.
- [npm](https://www.npmjs.com/) versión 10.2.3.
- [TypeScript](https://www.typescriptlang.org/) versión 5.2.2.
- [Bootstrap](https://getbootstrap.com/) versión 5.2.3.
- [Codemirror](https://codemirror.net/) versión 6.0.1.
- [Ngx-cookie-service](https://www.npmjs.com/package/ngx-cookie-service) versión 17.1.0.
- [Jest](https://jestjs.io/) versión 29.5.0.

Para más detalles sobre las dependencias específicas y sus versiones, consulta el archivo [package.json](https://github.com/IT-Academy-BCN/ita-challenges-frontend) del proyecto.


### Directrices de Codificación

Las directrices de codificación para el proyecto ITA Challenges se encuentran detalladas en el archivo [GUIDELINES_ES.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend/blob/develop/GUIDELINES_ES.md).


### Estructura del Proyecto
ITA Challenges se ha basado en un layout que cumple con los estándares del desarrollo web y ha sido creado con una arquitectura escalable.

#### 1. Diagrama Layout 'ITA Challenges'
A continuación se representa la estructura y disposición de los componentes clave de la aplicación:

![new_layout_IT_challenge3](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/53a649f1-113d-43d9-a440-60a801cc2533)


#### 2. Arquitectura 'ITA Challenges'
En el siguiente gráfico se detallan los elementos que conforman la aplicación:
<div align="center">

![Arquitectura-'ITA-Challenges](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/113106963/2ee7e211-4596-47f6-84a4-da217383b297)

</div>


### Components (Joaquin)
  - Análisis de distintos componentes


### Services


### Interceptors (Eli)


### Helpers (Eli)

### API's consumidas (Francesc)
  - **ITA-Challenges**
      
    Permite obtener los retos de programación, asi como aportar y validar las soluciones propuestas por los usuarios. Puedes encontrar más información sobre esta API en el siguiente [enlace](http://dev.ita-challenges.eurecatacademy.org:9080/swagger-ui/index.html?urls.primaryName=Challenge%20OpenAPI%20Definition).

  - **ITA-Wiki**
      
    [enlace](https://dev.itawiki.eurecatacademy.org/api/v1/api-docs).

  - **ITA-SSO**



### Testing

Para obtener detalles sobre las pruebas del proyecto ITA Challenges, se puede revisar el archivo [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend).


### Deployment

Encuentra instrucciones detalladas sobre cómo desplegar la aplicación ITA Challenges en el archivo [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend).



### FAQs

Explora respuestas a preguntas frecuentes sobre el proyecto ITA Challenges en el archivo [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend).


<hr>

# Nueva estructura para la WIKI:

- Introduccion
- Getting Started (Instalación y Configuración)
    - Versiones empleadas
    - See README para instalación, etc

- Code Overview (Estructura del Proyecto)
    - Estructura de folding, modulos , etc

Coding Guidelines (see README Guidelines)

- Components
    - Análisis de distintos componentes

- Services

- Interceptors

- Helpers

- API's consumidas
    - ITA-Challenges
      * Permite obtener los retos de programación, asi como aportar y validar las soluciones que los usuarios proponen (http://dev.ita-challenges.eurecatacademy.org:9080/swagger-ui/index.html?urls.primaryName=Challenge%20OpenAPI%20Definition)

    - ITA-Wiki
    - ITA-SSO

- Testing (see README.md)

- Deployment (see README.md)

- FAQs (see README.md)



<hr>

# Ita Challenges Frontend

Ita Challenges es una pagina de retos de código para estudiantes de la It Academy. El objetivo es practicar código mediante retos que se dividen por niveles de dificultad y tipo de lenguaje. Una vez elegido el reto, se mostrará el detalle de este reto, el editor de código dónde escribir la respuesta, retos relacionados y, una vez enviada la solución, se mostraran soluciones a este reto realizadas por otros participantes. Cada usuario recibirá una puntuación de su respuesta y podrá hacer un seguimiento de su progreso en su perfil.

* [Aspectos funcionales](#aspectosFuncionales)
	- [Listado de retos](#llistatReptes)
	- [Detalle y opciones  de un reto](#detallRepte)

* [Aspectos técnicos](#aspectostecnicos)
	- [Diagrama Layout 'Ita Challenge'](#layout)


## <a name="aspectosFuncionales">Aspectos funcionales</a>

## <a name="llistatReptes">Listado de retos</a>

En la página de retos, el usuario puede acceder al listado de retos. 
Estos se pueden filtrar en el menú lateral por:
* Lenguaje: Javascript, Java, Python i PHP.
* Dificultad: Fácil, media y difícil.
* Progreso: No empezados, Falta completar y Completados

Este listado también se puede ordenar por popularidad o fecha.

![figma-starter](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/17b9cccf-9684-4e64-b9ea-64079f25b8d2)

## <a name="detallRepte">Detalle y opciones de un reto</a>

Al clicar un reto se accede al detalle de este reto. Hay cuatro pestañas:

* Detalles: Se muestra la explicación del reto. Cuande se ha hecho login se muestra un editor de código y mediante un botón de check se muestra o se esconde el texto explicativo.

* Soluciones: Se muestran soluciones de otros usuarios a este mismo reto.

* Recursos: Se ofrecen recursos que pueden ayudar a la resolución del reto.

* Relacionado: Es muestren otros retos con características similares. 

Para poder enviar la solución del reto se ha de hacer login o registrarse si no se ha hecho previamente.

Para poder ver las soluciones del reto de otros participantes el usuario ha de haber enviado previamente la solución de este reto.

![figma-challenge](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/ad33bcc5-4949-42d8-b39a-34c0b3b799da)


### <a name="layout">Diagrama Layout 'Ita Challenge'</a>

![new_layout_IT_challenge3](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/53a649f1-113d-43d9-a440-60a801cc2533)

