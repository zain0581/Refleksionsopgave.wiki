its related to Asp.net web api 





# Frontend Implementering

Til frontend vil vi bruge Angular til at oprette brugergrænsefladen til biblioteksstyringsapplikationen. Angular giver os en komponentbaseret arkitektur, og vi vil oprette følgende komponenter:

- **Autentifikationskomponent:** Ansvarlig for brugerintegration, login og håndtering af autentifikationsopgaver.
- **Dashboard-komponent:** Viser et overblik over brugerens bøger og porteføljepræstation.
- **Tilføj Bogkomponent:** Tillader brugere at tilføje nye bøger til deres portefølje ved at angive relevante oplysninger.
- **Rediger Bogkomponent:** Giver brugerne mulighed for at opdatere mængden og købsprisen for deres eksisterende beholdninger.
- **Porteføljeanalysekomponent:** Leverer indblik og grafisk repræsentation af brugerens porteføljepræstation.

# Backend Implementering (ASP.NET Web API)

I backend-implementeringen vil vi bruge ASP.NET Web API til at håndtere HTTP-anmodninger fra frontend og udføre de nødvendige operationer.

- **Autentifikationscontroller:** Håndterer brugerregistrering, login og autentifikationsopgaver.
- **Bogcontroller:** Håndterer CRUD-operationer for styring af brugerens bogportefølje.

# Database Implementering (SQL Server med Entity Framework)

Til databasestyring vil vi bruge SQL Server og Entity Framework. Vi vil oprette følgende tabeller:

- **Brugertabel:** Gemmer brugeroplysninger, inklusive brugernavn, adgangskoder og autentificering.
- **Bogtabel:** Gemmer oplysninger om forskellige bøger, såsom titel, forfatter og antal tilgængelige eksemplarer.

# Ekstern API-integration

Vi vil integrere med en ekstern API, der giver realtidsoplysninger om bøger. Denne API vil blive brugt til at hente de seneste priser og præstationsmålinger for forskellige bøger.

# Autentifikation og Sikkerhed

Brugerautentifikation vil implementere sessionsopbevaring for at håndtere brugersessioner sikkert og forhindre uautoriseret adgang til følsomme oplysninger.

# Fejlhåndtering og Validering

Applikationen vil omfatte fejlhåndteringsmekanismer for at håndtere uventede fejl og give meningsfulde fejlbeskeder til brugerne. Indtastningsvalidering vil blive håndhævet for at sikre dataintegritet og forhindre ugyldige data i at blive gemt i databasen.

# Databasestruktur

Eksempel på tilgang til oprettelse af SQL Server-database med Entity Framework i ASP.NET Web API:

1. Opret en entitetsklasse for bog.
2. Opret DbContext-klasse og konfigurer forbindelsesstrengen.
3. Konfigurer forbindelsesstrengen i appsettings.json.
4. Konfigurer tjenestemetoden i opstarten.
5. Migration og oprettelse af database.
