
# Ita Challenges Frontend

Ita Challenges és una pàgina de reptes de codi per a estudiants de la It Academy. L'objectiu és practicar codi mitjançant reptes que es divideixen per nivells de dificultat i tipus de llenguatge. Un cop escollit el repte, es mostrarà el detall d'aquest repte, l'editor de codi a on escriure la resposta, reptes relacionats i, un cop enviada la solució, es mostraran solucions a aquest repte realitzades per altre participants. Cada usuari rebrà una puntuació de la seva resposta i podrà fer un seguiment del seu progrés en el seu perfil.

* [Aspectes funcionals](#aspectosfuncionales)
	- [Llistat de reptes](#llistatReptes)
	- [Detall i opcions d'un repte](#detallRepte)

* [Aspectes tècnics](#aspectostecnicos)
	- [Diagrama Layout 'Ita Challenge'](#layout)

Design are available at https://www.figma.com/file/ScWpDKxEB3wEGbztXMSJO3/Projectes-IT-Academy?type=design&node-id=559-2230&mode=design

## <a name="aspectosFuncionales">Aspectes funcionals</a>

## <a name="llistatReptes">Llistat de reptes</a>

A la pàgina de reptes, l'usuari pot accedir al llistat de reptes. 
Aquests es poden filtrer en el menú lateral per:
* Llenguatge: Javascript, Java, Python i PHP.
* Dificultat: Fàcil, mitjà i difícil.
* Progrès: No començats, Falta completar i Completats

Aquest llistat també es pot ordenar per popularitat o data.

![figma-starter](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/17b9cccf-9684-4e64-b9ea-64079f25b8d2)

## <a name="detallRepte">Detall i opcions d'un repte</a>

En clicar un repte s'accedeix al detall d'aquest repte. Hi ha quatre pestanyes:

* Detalls: Es mostra l'explicació del repte. quan s'ha fet login es mostra un editor de codi i mitjançat un bortò de check es mostra o s'amaga el text explicatiu.

* Solucions: Es mostren solucions d'altres usuaris a aquest mateix repte.

* Recursos: S'ofereixen recursos que poden ajudar a la resolució del repte.

* Relacionat: Es mostren altres reptes amb característiques similars. 

Per a poder enviar la solució del repte s'ha de fer login o registrar-se si no s'ha fet previament.

Per a poder veure les solucions del repte d'altres participants l'usuari ha d'haver enviat previament la solució d'aquest repte.

![ChallengeComponent](images/wiki/figma-challenge.png)

![figma-challenge](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/ad33bcc5-4949-42d8-b39a-34c0b3b799da)



### <a name="layout">Diagrama Layout 'Ita Challenge'</a>

![new_layout_IT_challenge3](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/53a649f1-113d-43d9-a440-60a801cc2533)




## <a name="aspectostecnicos">Aspectes tècnics</a>


L'API conté els següents endpoints:

[endpoints.xlsx](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14494146/endpoints.xlsx)


You can consult the JSON schemas in/out at:

* [auth.validate.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14095550/auth.validate.in.txt)

* [challenge.test.params.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296008/challenge.test.params.out.txt)

* [challenge.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/15090686/challenge.out.txt)

* [challenges.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-frontend/files/15231908/challenges.out.txt)

* [languages.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296011/languages.out.txt)

* [solution.challenge.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296012/solution.challenge.in.txt)

* [solution.challenge.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296013/solution.challenge.out.txt)

* [solution.challenges.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296014/solution.challenges.out.txt)

* [solution.user.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14010602/solution.user.in.txt)

* [solution.user.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296016/solution.user.out.txt)

* [solutions.user.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13296017/solutions.user.txt)

* [statistics.user.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/13949150/statistics.user.out.txt)

* [bookmark.user.in.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14010605/bookmark.user.in.txt)

* [bookmark.user.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14010606/bookmark.user.out.txt)

* [bookmarks.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14507284/bookmarks.out.txt)

* [version.out.txt](https://github.com/IT-Academy-BCN/ita-challenges-backend/files/14493903/version.out.txt)