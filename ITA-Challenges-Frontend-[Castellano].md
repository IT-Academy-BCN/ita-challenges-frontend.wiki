# Ita Challenges Frontend

Ita Challenges es una pagina de retos de código para estudiantes de la It Academy. El objetivo es practicar código mediante retos que se dividen por niveles de dificultad y tipo de lenguaje. Una vez elegido el reto, se mostrará el detalle de este reto, el editor de código dónde escribir la respuesta, retos relacionados y, una vez enviada la solución, se mostraran soluciones a este reto realizadas por otros participantes. Cada usuario recibirá una puntuación de su respuesta y podrá hacer un seguimiento de su progreso en su perfil.

* [Aspectos funcionales](#aspectosFuncionales)
	- [Listado de retos](#llistatReptes)
	- [Detalle y opciones  de un reto](#detallRepte)

* [Aspectos técnicos](#aspectostecnicos)
	- [Diagrama Layout 'Ita Challenge'](#layout)


## <a name="aspectosFuncionales">Aspectos funcionales</a>

## <a name="llistatReptes">Listado de reptes</a>

En la página de retos, el usuario puede acceder al listado de retos. 
Estos se pueden filtrar en el menú lateral por:
* Lenguaje: Javascript, Java, Python i PHP.
* Dificultad: Fácil, media y difícil.
* Progreso: No empezados, Falta completar y Completados

Este listado también se puede ordenar por popularidad o fecha.

![StarterCopmonent](images/wiki/figma-starter.png)

## <a name="detallRepte">Detall i opcions  d'un repte</a>

Al clicar un reto se accede al detalle de este reto. Hay cuatro pestañas:

* Detalles: Se muestra la explicación del reto. Cuande se ha hecho login se muestra un editor de código y mediante un botón de check se muestra o se esconde el texto explicativo.

* Soluciones: Se muestran soluciones de otros usuarios a este mismo reto.

* Recursos: Se ofrecen recursos que pueden ayudar a la resolución del reto.

* Relacionado: Es muestren otros retos con características similares. 

Para poder enviar la solución del reto se ha de hacer login o registrarse si no se ha hecho previamente.

Para poder ver las soluciones del reto de otros participantes el usuario ha de haber enviado previamente la solución de este reto.

![ChallengeCopmonent](images/wiki/figma-challenge.png)


### <a name="layout">Diagrama Layout 'Ita Challenge'</a>

![new_layout_IT_challenge3](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/53a649f1-113d-43d9-a440-60a801cc2533)



## <a name="aspectosTecnicos">Aspectos técnicos</a>


La API contiene los siguientes endpoints:


### <a name="architecture">Arquitectura</a>


### <a name="jerarquiaClases">Jerarquía de clases</a>



