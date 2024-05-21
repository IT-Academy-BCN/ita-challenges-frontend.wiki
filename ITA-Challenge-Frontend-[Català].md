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

El `StarterComponent` es troba al fitxer `starter.component.ts`. És responsable de la funcionalitat inicial de l'aplicació i maneja la lògica principal de la pàgina d'inici.

 **_Funcionalitat_**

El `StarterComponent` s'encarrega de la gestió dels desafiaments (challenges) a l'aplicació. Aquest component interactua amb el servei `StarterService` per obtenir els desafiaments i manejar la paginació dels mateixos.

A més, aquest component també maneja la funcionalitat de filtrat dels desafiaments. Els filtres es manegen a través del component `FiltersModalComponent`, que s'obre quan s'invoca el mètode `openModal()`.

#### ChallengeComponent

El component `ChallengeComponent` es troba al fitxer `challenge.component.ts`. S'encarrega de manejar i presentar els detalls d'un desafiament específic a l'aplicació.

**_Funcionalitat_**

El propòsit principal del `ChallengeComponent` és carregar i mostrar els detalls d'un desafiament específic. Això inclou informació com el títol del desafiament, la data de creació, el nivell de dificultat, els detalls del desafiament, les solucions proposades i els llenguatges de programació permesos per al desafiament.

#### ChallengeCardComponent

El component `ChallengeCardComponent` es troba al fitxer `challenge-card.component.ts`. S'utilitza per mostrar la informació d'un desafiament en una targeta.

**_Funcionalitat_**

El component `ChallengeCardComponent` s'utilitza per mostrar la informació d'un desafiament en una targeta en el lloc de l'aplicació on es necessiti. Cada targeta conté el títol del desafiament, els llenguatges de programació associats, la data de creació, el nivell de dificultat i la popularitat del desafiament. En fer clic en una targeta, l'usuari és redirigit a la pàgina de detalls del desafiament corresponent.

#### ChallengeInfoComponent

El component `ChallengeInfoComponent` es troba al fitxer `challenge-info.component.ts`. Aquest component és part del mòdul de desafiaments i s'utilitza per mostrar informació detallada sobre un desafiament específic.

**_Funcionalitat_**

El component `ChallengeInfoComponent` s'utilitza per mostrar informació detallada sobre un desafiament específic. Això inclou la descripció del desafiament, exemples, notes, popularitat, llenguatges de programació permesos i solucions. A més, permet a l'usuari enviar una solució al desafiament i veure els desafiaments relacionats.

#### Diagrama Layout 'ITA Challenges'
A continuació es representa l'estructura i disposició dels components clau de l'aplicació:

![new_layout_IT_challenge3](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/53a649f1-113d-43d9-a440-60a801cc2533)

### Serveis
En el següent gràfic es detallen els serveis que conformen l'aplicació:

<div align="center">

![services-ita-challenges2](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/113106963/32655cd3-7c64-435f-901a-ebd2286958fa)

</div>

### Interceptors
#### JWT Interceptor
JwtInterceptor implementa la interfície HttpInterceptor d'Angular. S'utilitza per interceptar i potencialment modificar les sol·licituds HTTP a l'aplicació. Obté el token d'autenticació de TokenService i verifica si la URL de la sol·licitud es correspon amb la definida a l'entorn. Si ambdues condicions es compleixen, envia la sol·licitud sense modificacions.

### Helpers
#### Cookie Encryption Helper
S'utilitza l'API Web Crypto per encriptar i desencriptar cookies. Quan s'executa, genera una clau secreta utilitzant la contrasenya proporcionada a l'entorn i la guarda. Els seus mètodes són els següents:

- **_generateSecretKey:_** Genera una clau secreta utilitzant l'algoritme PBKDF2 i la retorna. La clau es deriva de la contrasenya proporcionada, utilitzant un hash SHA-256 i 1000 iteracions.

- **_setSecureCookie:_** Encripta el valor de la cookie utilitzant la clau secreta i l'algoritme AES-GCM, i després guarda la cookie encriptada. El valor encriptat es converteix en una cadena utilitzant la funció btoa abans de ser emmagatzemat.

- **_getSecureCookie:_** Obtè la cookie encriptada, la desencripta utilitzant la clau secreta i l'algoritme AES-GCM, i després retorna el valor original de la cookie.

### API's consumides
  - [**ITA-Challenges**](http://dev.ita-challenges.eurecatacademy.org:9080/swagger-ui/index.html?urls.primaryName=Challenge%20OpenAPI%20Definition)
      
    Manté el repositori de reptes de programació i permet als usuaris aportar i validar solucions als reptes proposats. 

  - [**ITA-Wiki**](https://dev.itawiki.eurecatacademy.org/api/v1/api-docs)
      
    Proporciona recursos de programació en diferents llenguatges.

  - [**ITA-SSO**](https://dev.sso.itawiki.eurecatacademy.org/api/v1/api-docs)

    Gestió d'usuaris.

### Testing

Per obtenir detalls sobre les proves del projecte ITA Challenges, es pot revisar el fitxer [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend).

### Deployment

Troba instruccions detallades sobre com desplegar l'aplicació ITA Challenges al fitxer [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend).

### FAQs

Explora respostes a preguntes freqüents sobre el projecte ITA Challenges al fitxer [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend).

