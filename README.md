# Maurice Sinon portfolio

Deze repository bevat een React-portfoliofrontend en een ASP.NET Core-backend
met Entity Framework Core, SQL Server en ASP.NET Core Identity.

## Lokale ontwikkeling in twee terminals

Start eerst SQL Server Express. Vervolgens start je vanuit de
repository-root in terminal 1 de API:

```powershell
cd api
dotnet restore
dotnet ef database update
dotnet run
```

De API start standaard op `http://localhost:5106`. Swagger is lokaal beschikbaar
op `http://localhost:5106/swagger`.

Start in terminal 2 de React-app:

```powershell
cd frontend\client
npm install
npm run dev
```

De React-app start op `http://127.0.0.1:5173`. Vite stuurt aanvragen onder
`/api` door naar `http://localhost:5106`, zodat React dezelfde lokale origin
en dezelfde HttpOnly Identity-cookie gebruikt als de API.

Voor de productie-build:

```powershell
npm run build
```

## Lokaal uitvoeren met Docker Compose

Vereisten: Docker Desktop met Docker Compose. Maak een lokaal configuratiebestand
aan en vul de voorbeeldwachtwoorden aan:

```powershell
Copy-Item .env.example .env
```

Start daarna vanuit de repository-root de frontend, API en SQL Server samen:

```powershell
docker compose up --build -d
docker compose ps
```

Open de React-website op <http://localhost:8080>. De frontend-container serveert
de productiebuild en stuurt `/api` door naar de API-container. De API is voor
directe lokale controle ook bereikbaar op <http://localhost:8081>.

Controleer bijvoorbeeld de openbare projectenlijst en een rechtstreekse React-
detailroute:

```powershell
Invoke-RestMethod http://localhost:8080/api/projects
Invoke-WebRequest http://localhost:8080/projects/1
```

De SQL Server-data staat in het benoemde volume
`mauricesinongithubio_portfolio_database`. `docker compose down` verwijdert de
containers maar behoudt dit volume; start daarna opnieuw met
`docker compose up -d` om gegevensbehoud te controleren. Gebruik
`docker compose down -v` alleen als je de lokale database en alle testgegevens
bewust wilt verwijderen. Stop de services met `docker compose down`.

## GitHub Actions en Azure-deployment

`.github/workflows/deploy.yml` start automatisch op pushes naar `main` en kan
ook handmatig via **Actions → Test, publish, and deploy → Run workflow** worden
gestart. De `checks`-job voert eerst de backendtests en React-build uit. Alleen
na succes publiceert de volgende job de twee images naar Azure Container
Registry en werkt de bestaande Azure Container Apps bij.

Configureer in GitHub **Settings → Secrets and variables → Actions** deze
repository- of `production`-environment variables:

- `ACR_NAME`: naam van het Azure Container Registry.
- `ACR_LOGIN_SERVER`: registry-host, bijvoorbeeld `mijnregistry.azurecr.io`.
- `AZURE_RESOURCE_GROUP`: resourcegroep van de Container Apps.
- `AZURE_API_CONTAINER_APP`: naam van de bestaande API Container App.
- `AZURE_API_HOSTNAME`: alleen de API-app-hostnaam, zonder `https://` of pad.
- `AZURE_FRONTEND_CONTAINER_APP`: naam van de bestaande frontend Container App.
- `AZURE_API_UPSTREAM`: HTTPS-FQDN van de API Container App, zonder routepad.

Voeg daarnaast de secret `AZURE_CREDENTIALS` toe met de JSON-credentials van
een Azure service principal die images naar ACR mag pushen en de Container Apps
mag bijwerken. De workflow maakt geen Azure-infrastructuur of database aan:
configureer eerst de Container Apps, de databaseverbinding/secrets en de
registry-pullrechten. Stel de databaseverbinding in als Container App secret
en verwijs `ConnectionStrings__Portfolio` naar die secret. De frontend gebruikt
één origin en Nginx stuurt `/api` server-side door naar `AZURE_API_UPSTREAM`.
De workflow zet de API op `Production`; authenticatie- en CSRF-cookies krijgen
daar `Secure`, terwijl lokale HTTP-ontwikkeling dat niet vereist.

## Backend starten

Vereisten:

- .NET SDK 10
- SQL Server Express (de standaardconfiguratie gebruikt de instantie
  `.\SQLEXPRESS`)

De lokale connection string staat in
[api/appsettings.Development.json](./api/appsettings.Development.json). Deze
repository gebruikt de lokaal geïnstalleerde SQL Server Express-instantie
`.\SQLEXPRESS`. Voor andere omgevingen moet
`ConnectionStrings__Portfolio` via environment variables of secret storage
worden ingesteld; productieconfiguratie staat niet in Git.
De API past bij het starten de aanwezige EF Core-migrations toe. Maak de
database vooraf of tijdens de eerste start aan met:

```powershell
cd api
dotnet restore
dotnet ef database update
dotnet run
```

De migration bevat zowel de portfolio-tabellen als de ASP.NET Core
Identity-tabellen. De tests gebruiken een aparte InMemory-database.

Open daarna `http://localhost:5106/swagger`. Swagger UI toont alle
CRUD-endpoints.

## Gebruikers, rollen en authenticatie

Publieke `GET`-requests blijven beschikbaar. `POST`, `PUT` en `DELETE` voor
projecten en blogposts vereisen een authenticatiecookie van een gebruiker met
de rol `Editor` of `Admin`, plus een CSRF-token. Een aangemelde gebruiker met
alleen de rol `Gast` krijgt `403 Forbidden`; een anonieme gebruiker krijgt
`401 Unauthorized`. De API controleert deze rollen zelf met de policy
`EditorOrAdmin`.

Configureer lokale Identity-gebruikers buiten Git met environment variables:

```powershell
$env:Identity__Admin__Username = "admin"
$env:Identity__Admin__Password = "<sterk lokaal wachtwoord>"
$env:Identity__Editor__Username = "editor"
$env:Identity__Editor__Password = "<sterk lokaal wachtwoord>"
dotnet run
```

In de `Development`-omgeving maakt de seeder deze gebruikers aan en kent hij
respectievelijk de rollen `Admin` en `Editor` toe. Iedere gebruiker die via
`POST /api/auth/register` wordt geregistreerd, krijgt uitsluitend de rol
`Gast`. Een publieke registratie kan dus nooit zelf `Editor` of `Admin`
worden. De drie rollen worden bij het opstarten aangemaakt als ze nog niet
bestaan. Na een rolwijziging moet de gebruiker opnieuw inloggen.

Zet nooit een plaintext-wachtwoord, wachtwoordhash of andere sleutel in
`appsettings.json` of in de repository. Voor de aparte lokale adminpagina
kan ook `Admin__Username` en `Admin__PasswordHash` worden gebruikt; die
authenticatie levert een `Admin`-rolclaim en blijft compatibel met dezelfde
schrijfpolicy. De beheerpagina staat op
`http://localhost:5106/admin.html` wanneer de developmentserver op de
standaardpoort draait.

De beheerpagina gebruikt dezelfde API-origin en HttpOnly/SameSite cookie-auth,
plus een apart CSRF-token voor wijzigende requests. In development gebruikt de
app gewone cookie-namen omdat de standaardserver via HTTP draait; op HTTPS
kunnen deze cookies met een `__Host-`-prefix en `Secure` worden aangescherpt.
De tests gebruiken een
geïsoleerde InMemory-database en testen login, autorisatie, CSRF en
requestvalidatie:

```powershell
dotnet test .\tests\MauriceSinon.Api.Tests.csproj
```

## CORS en production configuratie

CORS staat niet meer open voor alle origins. Development staat alleen de
gebruikelijke lokale frontendpoorten toe. De basisconfiguratie staat de
GitHub Pages-origin `https://mausin123457.github.io` toe. Voeg een nieuwe
frontend-origin alleen toe via `Cors:AllowedOrigins` in de configuratie van de
betreffende omgeving. Ook al gebruikt Github Pages geen back end, is dit toch
toegevoegd om te laten zien hoe dit in een echte productie omgeving zou werken.

De API gebruikt `ConnectionStrings__Portfolio` en de Identity- of
adminconfiguratie voor productiegeheimen.

## Frontend en API

De React-app bevindt zich in `frontend/client`. De publieke project- en
blogpagina's laden hun gegevens via GET-routes uit de eigen API. In development
gebruikt React `/api` en Vite de proxy naar `http://localhost:5106`.

Voor een apart gehoste frontend kan `VITE_API_URL` worden ingesteld, bijvoorbeeld:

```powershell
$env:VITE_API_URL = "https://api.example.com"
npm run dev
```

Deze omgeving-URL is geen geheime sleutel en mag alleen een publieke
API-origin bevatten. React gebruikt geen wachtwoord, secret of admin-key in
frontendcode, localStorage of sessionStorage.

Identity gebruikt in development een HttpOnly-cookie. Wijzigende API-verzoeken
versturen het CSRF-token uit het `maurice-csrf`-cookie als
`X-CSRF-TOKEN`-header. Voor HTTPS-deployment moeten cookies `Secure`,
`SameSite=None` indien de origins cross-site zijn en, indien toepasbaar,
een `__Host-`-prefix worden overwogen. CORS moet dan expliciet de juiste
productie-origin bevatten.

Swagger is alleen beschikbaar als de ASP.NET-host in de `Development`
environment draait. Een GitHub Pages-deployment verandert de environment van
de API niet, omdat GitHub Pages de API niet uitvoert; de apart gehoste API moet
zelf met de gewenste environment worden geconfigureerd.

## Architectuur

De backend is een gelaagde monolith met twee herkenbare verticale slices:
één voor projecten en één voor blogposts. Beide slices lopen van de frontend of
Swagger via respectievelijk `ProjectEndpoints` of `BlogPostEndpoints` naar de
bijbehorende service, input- en output-DTO's, entiteit en uiteindelijk de
`PortfolioDbContext` en SQL Server. De endpoints zijn verantwoordelijk voor
routes, model binding, autorisatie en HTTP-resultaten, terwijl de services de
use cases, databasequery's en DTO-mapping uitvoeren. De database-entiteiten
staan in `api/Models`, de context in `api/Data`, de services in `api/Services`
en de DTO's in `api/Dtos`. De routes ontvangen hun services via dependency
injection en gebruiken de DbContext niet rechtstreeks. Authenticatie, CSRF,
CORS, configuratie en de DbContext zijn gedeelde infrastructuur voor beide
slices; de project- en blogpostlogica zelf blijft per resource gescheiden.

## API-routes

Voor beide resources zijn de vijf CRUD-routes beschikbaar:

| Resource | Alle items | Eén item | Aanmaken | Wijzigen | Verwijderen |
| --- | --- | --- | --- | --- | --- |
| Projecten | `GET /api/projects` | `GET /api/projects/{id}` | `POST /api/projects` | `PUT /api/projects/{id}` | `DELETE /api/projects/{id}` |
| Blogposts | `GET /api/blogposts` | `GET /api/blogposts/{id}` | `POST /api/blogposts` | `PUT /api/blogposts/{id}` | `DELETE /api/blogposts/{id}` |

Een onbekend id geeft bij GET, PUT en DELETE HTTP 404. Een succesvolle POST
geeft HTTP 201 met een link naar het nieuwe item.

| Routegroep | Toegang | Succes | Belangrijke afwijzingen |
| --- | --- | --- | --- |
| `GET /api/projects`, `GET /api/projects/{id}` | Iedereen | `200` | onbekend id: `404` |
| `GET /api/blogposts`, `GET /api/blogposts/{id}` | Iedereen | `200` | onbekend id: `404` |
| `POST`, `PUT`, `DELETE /api/projects...` | Editor of Admin + CSRF | `201` of `204` | anoniem: `401`, Gast: `403` |
| `POST`, `PUT`, `DELETE /api/blogposts...` | Editor of Admin + CSRF | `201` of `204` | anoniem: `401`, Gast: `403` |
| `POST /api/auth/register` | Iedereen | `201` en rol Gast | dubbele naam: `409`, ongeldige invoer: `400` |
| `POST /api/auth/login` | Iedereen | `200` en Identity-cookie | ongeldig wachtwoord: `401` |

De HTTP-dekking staat in het xUnit-project
`tests/MauriceSinon.Api.Tests.csproj`. `AdminApiTests` controleert de tien
CRUD-routecombinaties, publieke GETs, validatie, onbekende ids, `401`/`403`,
CSRF en schrijven als Editor en Admin. De volledige project-CRUD-cyclus
`Identity_admin_can_complete_project_crud_cycle` gebruikt specifiek de
Identity-login en controleert aanmaken, wijzigen, ophalen en verwijderen.
`Identity_admin_can_create_a_blog_post` controleert bovendien dat de
blogpostgegevens na `POST` via `GET` teruggelezen kunnen worden.
`AuthApiTests` controleert registratie, de Guest-rol, login, cookies, logout en
de afwijzing van elevated rollen bij publieke registratie. De suite bevat
momenteel 30 tests.

### Testmatrix

De belangrijkste routegevallen zijn als volgt aan concrete xUnit-tests
gekoppeld:

| Route/geval | Verwacht resultaat | Test |
| --- | --- | --- |
| `GET /api/projects` en onbekend project-ID | `200` en `404` | `Public_project_get_routes_return_expected_results` |
| `GET /api/blogposts` en bestaand blogpost-ID | `200` | `Public_blog_post_get_routes_return_expected_results` |
| `POST /api/projects` zonder login | `401` | `Write_without_authentication_returns_unauthorized` |
| `POST /api/projects` als Gast | `403` | `Guest_cannot_write_projects` |
| `POST /api/projects` als Editor | `201` | `Editor_can_create_a_project` |
| `POST /api/blogposts` als Identity Admin | `201` en opgeslagen gegevens | `Identity_admin_can_create_a_blog_post` |
| Volledige project-CRUD als Admin | `201`, `204`, `200`, `204`, daarna `404` | `Admin_can_complete_project_crud_cycle` |
| Volledige blogpost-CRUD als Admin | `201`, `204`, `200`, `204`, daarna `404` | `Admin_can_complete_blog_post_crud_cycle` |
| Volledige project-CRUD via Identity | `201`, `204`, `200`, `204`, daarna `404` | `Identity_admin_can_complete_project_crud_cycle` |
| `PUT`/`DELETE` met onbekend project-ID | `404` | `Updating_unknown_project_returns_not_found`, `Deleting_unknown_project_returns_not_found` |
| `PUT`/`DELETE` met onbekend blogpost-ID | `404` | `Updating_unknown_blog_post_returns_not_found`, `Deleting_unknown_blog_post_returns_not_found` |

Voer de volledige suite uit vanuit de repository-root:

```powershell
dotnet test .\tests\MauriceSinon.Api.Tests.csproj
```

Een geslaagde run eindigt met `Failed: 0` en `Passed: 30` (het exacte aantal
kan stijgen wanneer later extra tests worden toegevoegd).

## Onderbouwing architectuur

Minimal API past bij deze kleine portfolio-API omdat de routes compact en
direct leesbaar zijn. `MapGet`, `MapPost`, `MapPut` en `MapDelete` bepalen het
HTTP-contract; de services bevatten de use cases voor projecten en blogposts.
Daardoor blijft een HTTP-detail, zoals `Results.NotFound()`, gescheiden van de
EF Core-query. Dezelfde opbouw is voor beide resources gebruikt, zodat een
nieuw endpoint voorspelbaar blijft.

Bij een nieuw veld in `Project` of `BlogPost` voeg ik het veld toe aan de
entiteit, configureer ik eventueel de lengte in `PortfolioDbContext`, en voeg
ik het toe aan de relevante input- en output-DTO. Daarna pas ik de mapping in
de service aan. EF Core vertaalt de LINQ-query naar SQL en de aanwezige EF
Core-migraties maken of wijzigen de database. In de tests wordt hiervoor
bewust een aparte InMemory-database gebruikt.

Een monolith past bij deze portfolio omdat de frontend en twee eenvoudige
datastromen één samenhangende applicatie vormen. Bij het scenario waarin een
bezoeker een nieuw project toevoegt, bindt Minimal API het verzoek aan een
input-DTO, voert de service de use case uit en slaat EF Core het project op in
SQL Server. Twee microservices zouden voor deze beperkte schaal extra deployment- en
communicatiecomplexiteit toevoegen. Deze keuze sluit aan bij de Microsoft Learn
bron [Create a Minimal API with ASP.NETCore](https://learn.microsoft.com/aspnet/core/tutorials/min-web-api).

Docker testen ;)