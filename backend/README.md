# UNIverse – Backend

A UNIverse egyetemista közösségi platform szerveroldali alkalmazása. REST API-t szolgáltat az Angular frontendnek, MySQL adatbázisra épül, és JWT alapú, állapotmentes hitelesítést használ.

> Kapcsolódó dokumentumok: [Adatbázis](../DATABASE/README.md) · [Futtatás Dockerrel](../_UNIVERSE_RUN_LOCALLY/README.md) · [API tesztek (Postman)](../Documentation/tests/Api_test_postman.txt)

## Tartalom
1. [Technológiák](#technológiák)
2. [Architektúra](#architektúra)
3. [Csomagszerkezet](#csomagszerkezet)
4. [Hitelesítés és biztonság](#hitelesítés-és-biztonság)
5. [API végpontok](#api-végpontok)
6. [Adatbázis-kapcsolat](#adatbázis-kapcsolat)
7. [Hibakezelés](#hibakezelés)
8. [Futtatás](#futtatás)
9. [Konfiguráció](#konfiguráció)
10. [Tesztelés](#tesztelés)

## Technológiák

| Terület | Technológia |
|---|---|
| Nyelv / futtatás | Java 17 |
| Keretrendszer | Spring Boot 3.4.1 (Web, Data JPA, Security, Mail, Validation) |
| Build | Maven (Maven Wrapper) |
| Adatbázis | MySQL 8.4 |
| Hitelesítés | JWT (jjwt 0.12.6), BCrypt (cost 12) |
| Tesztelés | JUnit 5, Mockito, Spring Security Test |
| Csomagolás | Docker (multi-stage build, `eclipse-temurin:17-jre-alpine`) |

## Architektúra

Réteges (layered) felépítés: minden kérés a Controller → Service → Repository → Adatbázis útvonalat járja be.

A backend tervezési mintája az **MVC (Model–View–Controller)** szerinti réteges felépítés: a controller fogadja a kérést, a service végzi az üzleti logikát, a repository éri el az adatbázist.

![MVC felépítés a UNIverse backendben](docs/mvc-architektura.png)

Részletesebben, a szolgáltatások kapcsolataival:

```mermaid
flowchart LR
    FE["Angular frontend<br/>(localhost:4200 / :80)"] -->|HTTP + JSON| SEC

    subgraph BE["Spring Boot backend (:8080)"]
        direction LR
        SEC["Security filter chain<br/>CORS · JwtFilter"] --> CTRL["Controllers<br/>Auth · User · Group · Image"]
        CTRL --> SVC["Services<br/>Auth · Registration · User<br/>Group · Image · Email"]
        SVC --> REPO["Repositories<br/>Spring Data JPA<br/>+ stored procedure hívások"]
        CTRL -.->|kivétel| EXH["GlobalExceptionHandler"]
        SVC -.->|kivétel| EXH
    end

    REPO --> DB[("MySQL 8.4<br/>táblák · tárolt eljárások · függvények")]
    SVC --> FS[("Fájlrendszer<br/>uploads/images")]
    SVC --> SMTP["SMTP (Gmail)<br/>verifikációs email"]
```

Az üzleti adatműveletek jelentős része **MySQL tárolt eljárásokban** él (`registerUser`, `createGroup`, `createEvent`, `verifyUserByEmail`, …), a backend ezeket hívja `@Procedure`, `JdbcTemplate` illetve `SimpleJdbcCall` segítségével.

## Csomagszerkezet

Gyökér: `src/main/java/com/universe/backend`

| Csomag | Szerep |
|---|---|
| `controllers` | REST végpontok (`AuthController`, `UserController`, `GroupController`, `ImageController`) |
| `services` (`user`, `group`) | Üzleti logika: `AuthService`, `RegistrationService`, `UserService`, `GroupService`, `ImageService`, `EmailService` |
| `repositories` | Adatelérés: `UserProfilesRepository`, `GroupsRepository` |
| `modules` | JPA entitások (`UserProfiles`, `UsersBio`, `Groups`, `Posts`, `Event`, `Comment`, …) |
| `dto` | Bejövő adatok validált objektumai (`UserRegistrationDTO`, `UserLoginDTO`) |
| `config` | `SecurityConfig`, `JwtFilter`, `CustomUserPrincipal`, `FileUploadConfig` |
| `utils` | `JwtUtil` (belépési token), `JwtUtilForEmail` (email-verifikációs token) |
| `exceptions` | Egyedi kivételek és `GlobalExceptionHandler` |
| `content` | Statikus HTML válaszok (pl. sikeres regisztráció oldal) |

## Hitelesítés és biztonság

1. A felhasználó regisztrál (`POST /user/registration`), a jelszó BCrypttel hash-elve kerül az adatbázisba.
2. A rendszer verifikációs emailt küld; a linkre kattintva (`GET /user/verify?token=…`) a fiók aktiválódik.
3. Bejelentkezéskor (`POST /auth/login`) az `AuthService` ellenőrzi: létezik-e a felhasználó, nincs-e törölve, megerősítette-e az emailjét, helyes-e a jelszó. Siker esetén JWT-t ad vissza (10 óra érvényesség, `username` + `userId` claim).
4. A védett végpontokat a kliens `Authorization: Bearer <token>` fejlécben hívja; a `JwtFilter` validálja a tokent és beállítja a `CustomUserPrincipal`-t.

```mermaid
sequenceDiagram
    autonumber
    actor U as Felhasználó
    participant C as AuthController
    participant A as AuthService
    participant R as UserProfilesRepository
    participant J as JwtUtil
    participant F as JwtFilter
    participant G as GroupController

    U->>C: POST /auth/login {username, password}
    C->>A: login(dto)
    A->>R: login(username)
    R-->>A: UserProfiles
    A->>A: létezik? törölt? verifikált? BCrypt egyezik?
    A->>J: generateToken(username, userId)
    J-->>U: JWT

    U->>F: POST /groups/create + Authorization: Bearer JWT
    F->>J: validateToken + userId kinyerése
    F->>G: SecurityContext (CustomUserPrincipal)
    G-->>U: 200 OK
```

Egyéb beállítások: stateless session, CSRF kikapcsolva (token alapú API), CORS csak a megadott frontend origin-ekre (`localhost:4200`, `127.0.0.1:5500`, `localhost`).

## API végpontok

A részletes, kipróbálható dokumentáció: [Postman dokumentáció](https://documenter.getpostman.com/view/38925088/2sB2ca7L2k).

**Auth – `/auth`**

| Metódus | Útvonal | Auth | Leírás |
|---|---|---|---|
| POST | `/auth/login` | – | Bejelentkezés, JWT visszaadása |
| POST | `/auth/delete` | – | Profil törlése (jelszó-ellenőrzéssel) |

**Felhasználók – `/user`**

| Metódus | Útvonal | Auth | Leírás |
|---|---|---|---|
| POST | `/user/registration` | – | Regisztráció + verifikációs email |
| GET | `/user/verify?token=` | – | Email megerősítése |
| GET | `/user/id`, `/user/username` | – | ID ↔ felhasználónév |
| GET | `/user/name/{username}`, `/user/all` | – | Profil / összes profil |
| GET | `/user/common/contacttypes`, `categories`, `roles` | – | Választható törzsadatok |
| GET | `/user/get/event?eventId=` | – | Egy esemény lekérése |
| GET | `/user/get/events_interested_in`, `events_scheduled` | JWT¹ | A felhasználó eseményei |
| POST | `/user/name/{username}/follow`, `/unfollow`, `/user/isFollowed` | JWT | Követés |
| POST | `/user/update/desc` | JWT | Bemutatkozás módosítása |
| POST | `/user/add/contact`, `/add/role`, `/add/interest` | JWT | Elérhetőség, szerepkör, érdeklődés hozzáadása |

**Csoportok – `/groups`**

| Metódus | Útvonal | Auth | Leírás |
|---|---|---|---|
| GET | `/groups`, `/groups/search?name=`, `/groups/get?id=` | – | Listázás, keresés, lekérés |
| POST | `/groups/create` | JWT | Csoport létrehozása |
| POST | `/groups/name/{group}/follow`, `/unfollow`, `/groups/isGroupFollowed` | JWT | Csoport követése |
| GET/POST | `/groups/name/{group}/posts`, `/newpost` | – / JWT | Posztok listázása / létrehozása (multipart, opcionális kép) |
| POST | `/groups/name/{group}/events`, `/newevent` | – / JWT | Események listázása / létrehozása |
| POST | `/groups/event/add\|remove/interest`, `/add\|remove/participant` | JWT | Érdeklődés / részvétel |
| POST | `/groups/event/interested_users`, `/users_schedule` | – | Érdeklődők / résztvevők |
| POST/GET | `/groups/post/add/comment`, `/post/get/comment` | JWT / – | Kommentek |
| POST | `/groups/post/add/credit` | JWT | Kredit adása posztra |

**Képek – `/image`**

| Metódus | Útvonal | Auth | Leírás |
|---|---|---|---|
| POST | `/image/upload/profilepicture` | JWT | Profilkép feltöltése |
| POST | `/image/upload/postimage/{postId}` | JWT | Posztkép feltöltése |
| GET | `/image/get/profilepicture?id=`, `/get/postimage?postId=` | – | Képek lekérése |

¹ A `SecurityConfig` a `/user/get/**` útvonalat nyilvánosnak jelöli, de ezek a végpontok a bejelentkezett felhasználó azonosítóját igénylik.

## Adatbázis-kapcsolat

- Az ER-modell: [`../DATABASE/ER-modell/UNIverse_ER-modell.png`](../DATABASE/ER-modell/UNIverse_ER-modell.png), a táblák leírása: [`../DATABASE/SQL/tables/tables.md`](../DATABASE/SQL/tables/tables.md).
- A séma kezelése SQL scriptekkel történik, a Hibernate **nem** módosítja (`spring.jpa.hibernate.ddl-auto=none`).
- Az entitások (`modules`) a táblákra képződnek le; az írási műveletek többnyire tárolt eljárásokon keresztül futnak.

![ER modell](../DATABASE/ER-modell/UNIverse_ER-modell.png)

## Hibakezelés

A `GlobalExceptionHandler` (`@RestControllerAdvice`) egy helyen fordítja HTTP státuszra a kivételeket:

| Kivétel | Státusz |
|---|---|
| `UserAlreadyExistsException` | 409 Conflict |
| `UserNonExistsException`, `UserWrongPasswordException`, `UserIsDeletedExistsException` | 400 Bad Request |
| `AuthenticationFailedException`, `UserNotVerifyedException` | 401 Unauthorized |
| `EntityNotFoundException`, `GroupNotFoundException` | 404 Not Found |
| `MessagingException` (email) | 500 |
| minden más `Exception` | 500 |

## Futtatás

### Dockerrel (ajánlott)
A teljes rendszer (adatbázis + backend + frontend) a [`_UNIVERSE_RUN_LOCALLY`](../_UNIVERSE_RUN_LOCALLY/README.md) mappából indítható a `_RUN.sh` fájllal (`docker-compose.yml`).

### Fejlesztői módban
Előfeltétel: JDK 17 és egy futó MySQL 8.4 `universe` adatbázissal, amelybe be van töltve a [`DATABASE/universe-database.sql`](../DATABASE/universe-database.sql).

```bash
# 1. Adatbázis indítása
docker run --name database -e MYSQL_ROOT_PASSWORD=passin -p 3306:3306 -d mysql:8.4
# 2. Séma és adatok betöltése (universe-database.sql)

# 3. application.properties: állítsd át az URL-t a localhost változatra
#    jdbc:mysql://localhost:3306/universe?serverTimezone=UTC

# 4. Indítás
cd backend
./mvnw spring-boot:run
```

Image építése: `docker build -t kamikou/universe:v1.0 .` (a `Dockerfile` többlépcsős, a tesztek a buildből ki vannak hagyva).

## Konfiguráció

Fő beállítások az `src/main/resources/application.properties` fájlban:

| Kulcs | Jelentés |
|---|---|
| `spring.datasource.*` | MySQL kapcsolat (Dockerben a host: `database`) |
| `jwt.secret`, `jwt.secret.mail` | Belépési és email-verifikációs JWT kulcs (min. 32 karakter) |
| `spring.mail.*` | SMTP beállítások a verifikációs emailhez |
| `app.base-url` | A verifikációs linkben használt alap URL |
| `spring.servlet.multipart.*` | Feltöltés: max. 5 MB / fájl, 10 MB / kérés |
| `file.upload-dir` | Képek helye (`./uploads/images`, alkönyvtárak: `profiles`, `posts`) |

> Az érzékeny értékek (JWT kulcsok, adatbázis- és SMTP-jelszó) Spring környezeti változókkal is felülírhatók, pl. `JWT_SECRET`, `SPRING_DATASOURCE_PASSWORD`.

## Tesztelés

### Unit tesztek
`src/test/java`, futtatás: `./mvnw test`. A `RegistrationServiceTest` (JUnit 5 + Mockito) a regisztráció szolgáltatást vizsgálja mockolt `JdbcTemplate` és `EmailService` mellett:

| Teszteset | Ellenőrzés |
|---|---|
| `registerUser_Successful` | sikeres regisztráció, az email kiküldése |
| `registerUser_DuplicateUser` | foglalt felhasználónév/email → `UserAlreadyExistsException` |
| `registerUser_EmailSendingFailed` | email hiba → `MessagingException` |
| `registerUser_PasswordEncryption` | a jelszó nem nyers szövegként kerül az adatbázisba |

### API tesztek (Postman)
Az összes végpont példa kérésekkel és válaszokkal itt található: <https://documenter.getpostman.com/view/38925088/2sB2ca7L2k>

Összefoglaló:
- **Csoportosítás:** a kollekció a backend moduljait követi: hitelesítés (`/auth`), felhasználók (`/user`), csoportok, posztok, események (`/groups`) és képek (`/image`).
- **Hitelesítés:** a védett végpontokhoz a bejelentkezéskor kapott JWT-t kell `Authorization: Bearer <token>` fejlécben küldeni.
- **Ellenőrzött esetek:** sikeres és hibás bejelentkezés, regisztráció, követés/kikövetés, csoport és esemény létrehozása, részvétel/érdeklődés jelzése, posztolás, kommentelés, képfeltöltés.
- **Hibaválaszok:** a státuszkódok a [hibakezelés](#hibakezelés) táblázat szerint alakulnak (pl. 409 foglalt felhasználó, 401 nem megerősített fiók, 404 ismeretlen csoport).

### Funkcionális tesztek
A frontenddel együtt végigjárt tesztforgatókönyv (regisztráció, email-verifikáció, bejelentkezés, követés, csoport/esemény létrehozása, részvétel, beállítások): [`Documentation/tests`](../Documentation/tests/).
