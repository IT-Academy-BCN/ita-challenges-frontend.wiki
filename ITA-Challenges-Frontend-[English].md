## Challenge Project
ITA Challenges is an application from the IT Academy educational platform, designed for students to access programming challenges, participate in educational activities, and track their progress to improve their programming skills. Developed by Junior Developers at IT Academy, the application offers an intuitive and efficient interface.

This tool is aimed at developers and other professionals in the IT Academy community, including students seeking to enhance their skills and mentors who provide guidance and feedback. ITA Challenges promotes continuous learning and technical development through challenges structured by difficulty levels and programming languages.
<hr>

### Functional Aspects
For more details on the functional aspects of the application, see the following link: [Figma Design](https://www.figma.com/design/DynJHHUlOiqx3F5h9dtvAW/Projectes-IT-Academy?node-id=1-4&t=aGFZqvSBNWlH72rb-0).

#### 1. Challenge List

On the challenges page, the user can access the list of challenges.
These can be filtered in the sidebar by:
* Language: Javascript, Java, Python, and PHP.
* Difficulty: Easy, Medium, and Hard.
* Progress: Not Started, Incomplete, and Completed.

This list can also be sorted by popularity or date.

#### 2. Challenge Details and Options

Clicking on a challenge takes you to the details of that challenge. There are four tabs:

* Details: The challenge explanation is shown. When logged in, a code editor is displayed, and with a check button, the explanatory text can be shown or hidden.

* Solutions: Solutions from other users for this challenge are displayed.

* Resources: Resources that can help solve the challenge are offered.

* Related: Other challenges with similar characteristics are shown.

To submit a solution for the challenge, you must log in or register if you haven't done so previously.

To view other participants' solutions, the user must have previously submitted their solution for the challenge.

### Installation

The installation procedures are detailed in the following [link](https://github.com/IT-Academy-BCN/ita-challenges-frontend).

### Configuration

The main tools and dependencies used include:

- [Angular CLI](https://angular.io/cli) version 17.1.2.
- [Node.js](https://nodejs.org/) version 20.10.0.
- [npm](https://www.npmjs.com/) version 10.2.3.
- [TypeScript](https://www.typescriptlang.org/) version 5.2.2.
- [Bootstrap](https://getbootstrap.com/) version 5.2.3.
- [Codemirror](https://codemirror.net/) version 6.0.1.
- [Ngx-cookie-service](https://www.npmjs.com/package/ngx-cookie-service) version 17.1.0.
- [Jest](https://jestjs.io/) version 29.5.0.

For more details on the specific dependencies and their versions, see the project's [package.json](https://github.com/IT-Academy-BCN/ita-challenges-frontend) file.

### Coding Guidelines

The coding guidelines for the ITA Challenges project are detailed in the [GUIDELINES.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend/blob/develop/GUIDELINES.md) file.

### ITA Challenges Architecture
The following diagram details the elements that make up the application:
<div align="center">

![Arquitectura-'ITA-Challenges](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/113106963/435d3e10-a293-4a05-9d29-c43a66802fb8)

</div>


### Components
This project is based on a component architecture. Each component has its own responsibility and can be reused in different parts of the project. The most relevant components for the project are described below.

#### StarterComponent

The `StarterComponent` is located in the `starter.component.ts` file. It is responsible for the initial functionality of the application and handles the main logic of the home page.

**_Functionality_**

The `StarterComponent` manages the challenges in the application. This component interacts with the `StarterService` to retrieve the challenges and handle their pagination.

Additionally, this component also manages the challenge filtering functionality. Filters are handled through the `FiltersModalComponent`, which opens when the `openModal()` method is invoked.

#### ChallengeComponent

The `ChallengeComponent` is located in the `challenge.component.ts` file. It handles and presents the details of a specific challenge in the application.

**_Functionality_**

The main purpose of the `ChallengeComponent` is to load and display the details of a specific challenge. This includes information such as the challenge title, creation date, difficulty level, challenge details, proposed solutions, and the allowed programming languages for the challenge.

#### ChallengeCardComponent

The `ChallengeCardComponent` is located in the `challenge-card.component.ts` file. It is used to display the information of a challenge in a card format.

**_Functionality_**

The `ChallengeCardComponent` is used to display the information of a challenge in a card format wherever needed in the application. Each card contains the challenge title, associated programming languages, creation date, difficulty level, and challenge popularity. Clicking on a card redirects the user to the corresponding challenge details page.

#### ChallengeInfoComponent

The `ChallengeInfoComponent` is located in the `challenge-info.component.ts` file. This component is part of the challenges module and is used to display detailed information about a specific challenge.

**_Functionality_**

The `ChallengeInfoComponent` is used to display detailed information about a specific challenge. This includes the challenge description, examples, notes, popularity, allowed programming languages, and solutions. Additionally, it allows the user to submit a solution to the challenge and view related challenges.

<div align="center">

![components-ita-challenges](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/113106963/8e1e62b7-f05f-40ae-a183-92ec46a22aec)

</div>

#### ITA Challenges Layout Diagram
The following diagram represents the structure and layout of the key components of the application:

![new_layout_IT_challenge3](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/1706861/53a649f1-113d-43d9-a440-60a801cc2533)

### Services
The following diagram details the services that make up the application:

<div align="center">

![services-ita-challenges2](https://github.com/IT-Academy-BCN/ita-challenges-frontend/assets/113106963/32655cd3-7c64-435f-901a-ebd2286958fa)

</div>

### Interceptors
#### JWT Interceptor
The `JwtInterceptor` implements Angular's `HttpInterceptor` interface. It is used to intercept and potentially modify HTTP requests in the application. It retrieves the authentication token from the `TokenService` and checks if the request URL matches the one defined in the environment. If both conditions are met, it sends the request unmodified.

### Helpers
#### Cookie Encryption Helper
The Web Crypto API is used to encrypt and decrypt cookies. When executed, it generates a secret key using the password provided in the environment and stores it. Its methods include:

- **_generateSecretKey:_** Generates a secret key using the PBKDF2 algorithm and returns it. The key is derived from the provided password, using an SHA-256 hash and 1000 iterations.

- **_setSecureCookie:_** Encrypts the cookie value using the secret key and the AES-GCM algorithm, then saves the encrypted cookie. The encrypted value is converted to a string using the `btoa` function before being stored.

- **_getSecureCookie:_** Retrieves the encrypted cookie, decrypts it using the secret key and the AES-GCM algorithm, then returns the original cookie value.

### Consumed APIs
  - [**ITA-Challenges**](http://dev.ita-challenges.eurecatacademy.org:9080/swagger-ui/index.html?urls.primaryName=Challenge%20OpenAPI%20Definition)
      
    Maintains the repository of programming challenges and allows users to contribute and validate solutions to the proposed challenges.

  - [**ITA-Wiki**](https://dev.itawiki.eurecatacademy.org/api/v1/api-docs)
      
    Provides programming resources in various languages.

  - [**ITA-SSO**](https://dev.sso.itawiki.eurecatacademy.org/api/v1/api-docs)

    User management.

### Testing

For details on testing the ITA Challenges project, see the [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend) file.

### Deployment

Find detailed instructions on how to deploy the ITA Challenges application in the [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend) file.

### FAQs

Explore answers to frequently asked questions about the ITA Challenges project in the [README.md](https://github.com/IT-Academy-BCN/ita-challenges-frontend) file.
