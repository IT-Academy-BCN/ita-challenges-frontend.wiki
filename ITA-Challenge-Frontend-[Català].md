## Projecte de Desafiament

ITA Challenges és una aplicació de la plataforma educativa IT Academy, dissenyada perquè els alumnes accedeixin a desafiaments de programació, participin en activitats educatives i segueixin el seu progrés, amb la finalitat de millorar les seves habilitats de programació. Desenvolupada pels Juniors Developers de IT Academy, l'aplicació ofereix una interfície intuitiva i eficient.

Aquesta eina està dirigida a desenvolupadors i altres professionals de la comunitat IT Academy, incloent-hi alumnes que busquen perfeccionar les seves habilitats i mentors que proporcionen orientació i feedback. ITA Challenges fomenta l'aprenentatge continu i el desenvolupament tècnic a través de desafiaments estructurats per nivells de dificultat i tipus de llenguatge.

---

### Aspectes Funcionals

Per a més detalls sobre els aspectes funcionals de l'aplicació, estan detallats en el següent enllaç: [Disseny a Figma](https://www.figma.com/design/DynJHHUlOiqx3F5h9dtvAW/Projectes-IT-Academy?node-id=0-1&t=O8rjQCWiqog7cQn8-0).

#### 1. Llistat de Desafiament

A la pàgina de desafiaments, l'usuari pot accedir al llistat de desafiaments. Aquests es poden filtrar al menú lateral per:
- Llenguatge: Javascript, Java, Python i PHP.
- Dificultat: Fàcil, Mitjà i Difícil.
- Progrés: No començats, Falta completar i Completats.

Aquest llistat també es pot ordenar per popularitat o data.

#### 2. Detall i Opcions d'un Desafiament

En fer clic a un desafiament, s'accedeix al detall d'aquest. Hi ha quatre pestanyes:

- Detalls: Es mostra l'explicació del desafiament. Quan s'ha fet login es mostra un editor de codi i mitjançant un botó de verificació es mostra o s'amaga el text explicatiu.
- Solucions: Es mostren solucions d'altres usuaris a aquest mateix desafiament.
- Recursos: S'ofereixen recursos que poden ajudar a la resolució del desafiament.
- Relacionat: Es mostren altres desafiaments amb característiques similars.

Per poder enviar la solució del desafiament s'ha de fer login o registrar-se si no s'ha fet prèviament.

Per poder veure les solucions del desafiament d'altres participants l'usuari ha d'haver enviat prèviament la solució d'aquest desafiament.

### Instal·lació

Els procediments per dur a terme la instal·lació estan detallats en el següent [enllaç](https://github.com/IT-Academy-BCN/ita-challenges-frontend).

### Configuració

Entre les principals eines i dependències utilitzades es troben les següents:

- [Angular CLI](https://angular.io/cli) versió 17.1.2.
- [Node.js](https://nodejs.org/) versió 20.10.0.
- [npm](https://www.npmjs.com/) versió 10.2.3.
- [TypeScript](https://www.typescriptlang.org/) versió 5.2.2.
- [Bootstrap](https://getbootstrap.com/) versió 5.2.3.
- [Codemirror](https://codemirror.net/) versió 6.0.1.
- [Ngx-cookie-service](https://www.npmjs.com/package/ngx-cookie-service) versió 17.1.0.
- [Jest](https://jestjs.io/) versió 29.5.0.

Per a més detalls sobre les dependències específiques i les seves versions, consulta l'arxiu [package.json](https://github.com/IT-Academy-BCN/ita-challenges-frontend) del projecte.

### Directrius de Codificació

Les directrius de codificació per al projecte ITA Challenges es troben detallades a l'arxiu [GUIDELINES_ES.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend/blob/develop/GUIDELINES_ES.md).

### Arquitectura 'ITA Challenges'

En el següent gràfic es detallen els elements que conformen l'aplicació:

![Arquitectura-'ITA-Challenges](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/113106963/2ee7e211-4596-47f6-84a4-da217383b297)

### Components

Aquest projecte es basa en una arquitectura de components. Cada component té la seva pròpia responsabilitat i pot ser reutilitzat en diferents parts del projecte. Es descriuen els més rellevants per al projecte.

#### StarterComponent

El `StarterComponent` es troba a l'arxiu `starter.component.ts`. És responsable de la funcionalitat inicial de l'aplicació i gestiona la lògica principal de la pàgina d'inici.

**_Funcionalitat_**

El `StarterComponent` s'encarrega de la gestió dels desafiaments (challenges) a l'aplicació. Aquest component interactua amb el servei `StarterService` per obtenir els desafiaments i gestionar la paginació dels mateixos.

A més, aquest component també gestiona la funcionalitat de filtratge dels desafiaments. Els filtres es gestionen a través del component `FiltersModalComponent`, que s'obre quan es crida el mètode `openModal()`.

#### ChallengeComponent

El component `ChallengeComponent` es troba a l'arxiu `challenge.component.ts`. S'encarrega de gestionar i presentar els detalls d'un desafiament específic a l'aplicació.

**_Funcionalitat_**

El propòsit principal de `ChallengeComponent` és carregar i mostrar els detalls d'un desafiament específic. Això inclou informació com el títol del desafiament
