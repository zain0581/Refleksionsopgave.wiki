Its related unit testing concept for this



# Biblioteksstyringssystem - GUI-Programmering med Angular

Velkommen til vores GitHub Wiki-side, der udforsker GUI-programmering med Angular-frameworket til biblioteksstyringssystemer. Her vil vi udforske, hvordan man udnytter Angular til at skabe interaktive og brugervenlige brugergrænseflader (GUI) til din biblioteksstyringsapplikation.

## Introduktion til Angular

Angular er et moderne og kraftfuldt front-end-framework, der anvendes til at udvikle dynamiske og responsive brugergrænseflader. Dette framework er baseret på TypeScript og anvender en komponentbaseret arkitektur til opbygning af webapplikationer.

### Nøglefunktioner i Angular:

- **Komponenter:** Grundlæggende byggeklodser til brugergrænsefladen. Komponenter består af skabeloner, stilarter og logik.

- **Databinding:** Muliggør effektiv udveksling af data mellem komponenter og visningen. To-vejs databinding sikrer, at ændringer i brugergrænsefladen afspejles i komponenten og omvendt.

- **Routing:** Tillader oprettelse af single-page applications (SPA) ved at navigere mellem forskellige visninger uden fulde sideindlæsninger.

## Centrale Funktioner til Biblioteksstyrings-UI

### Dynamiske UI-opdateringer

Databindingen i Angular sikrer, at UI'en opdateres dynamisk, når den underliggende data ændres. Dette er særligt nyttigt for realtidsopdateringer, som f.eks. visning af tilgængelige bøger eller opdatering af brugerprofiler.

### Routing

Angulas kraftfulde router muliggør oprettelse af en single-page application (SPA)-oplevelse. Du kan navigere mellem forskellige visninger (f.eks. bogliste, brugerprofil) uden fulde sideindlæsninger, hvilket giver en smidig brugeroplevelse.

### Formularer og Validering

Angular tilbyder robuste mekanismer til formularhåndtering, herunder formularvalidering og fejlhåndtering. Du kan oprette komplekse formularer til opgaver som brugerregistrering eller bogtjek og sikre dataintegritet.

## Implementering af GUI og API Kommunikation

### GUI-Elementer og Funktioner:

- **Søgefunktion:** Brugere kan søge efter bøger ved hjælp af titel via en søgebjælke. Denne søgefunktion er implementeret ved hjælp af `getBookDTOSearchBar(title: string)` til at kommunikere med backenden og hente relevante søgeresultater.

- **Visning af Bøger:** Bøger vises baseret på forskellige kriterier som navn og ID. Dette opnås ved hjælp af `getBookByName(title: string)` og `getBookById(id: number)`.

- **Administrative Funktioner:** Administratoren kan oprette, redigere og slette bøger fra biblioteket. Dette udføres gennem `createBook(book: Book)`, `updateBook(book: Book)` og `deleteBook(id: number)`.

- **DTO Håndtering:** Data Transfer Objects (DTOs) anvendes til at overføre data mellem frontend og backend mere effektivt. Metoder som `getBookDTOByName(title: string)`, `getBookDTOById(id: number)`, `createBookDTO(book: Book)` og `updateBookDTO(book: Book)` håndterer denne kommunikation.

### API Kommunikation og Tjenester:

- **API-Endepunkter:** Kommunikationen med backenden håndteres via API-forespørgsler. Angular's `HttpClientModule` bruges til at sende asynkrone anmodninger til serveren. API'et tilbyder forskellige endepunkter til at håndtere forespørgsler relateret til bøger og brugeroplysninger.

- **Tjenester:** Angular-tjenester bruges til at organisere og genbruge kode. Tjenester håndterer API-kald og forretningslogik, såsom bogoprettelse, -opdatering og -sletning. Tjenesterne sikrer en struktureret og vedligeholdelsesvenlig kodebase.

## Teknisk Implementering og Databasestruktur:

**Database Struktur:**

![Database Schema](URL_TIL_DIT_BILLEDE)

Dette diagram viser den overordnede struktur af databasen, inklusive tabeller for brugere, bøger og deres egenskaber.

## Eksempel på CRUD-Funktionalitet:

Her er et eksempel på, hvordan CRUD-operationer udføres i vores biblioteksstyringsapplikation:

- **Opret (Create):** En ny bog tilføjes til biblioteket ved at udfylde relevante oplysninger og klikke på "Gem". Denne handling udløser `createBookDTO(book: Book)` API-kaldet til oprettelse af bogen i databasen.

- **Læs (Read):** Brugere kan søge efter bøger ved hjælp af søgefunktionen. Resultaterne vises dynamisk, og brugere kan klikke på en bog for at se flere detaljer, inklusive tilgængelighed og forfatteroplysninger.

- **Opdater (Update):** Hvis en bogoplysning skal ændres, kan administratorerne klikke på "Rediger" for den pågældende bog. Ændringerne gemmes ved at udløse `updateBookDTO(book: Book)` API-kaldet, hvilket opdaterer bogens data i databasen.

- **Slet (Delete):** Hvis en bog skal fjernes fra biblioteket, kan administratoren klikke på "Slet". Dette udløser `deleteBook(id: number)` API-kaldet, som fjerner bogen fra databasen.

### Eksempel på GUI med CRUD-Funktionalitet:
![frontend](https://github.com/zain0581/Refleksionsopgave/assets/97877518/f17c9ccc-76b0-4afe-b90f-ff006c69f71a)

Disse funktioner giver bibliotekarer mulighed for nemt at administrere bibliotekets ressourcer, og brugerne kan interagere med biblioteket på en intuitiv og problemfri måde.

*[Notér: Husk at inkludere det faktiske link til dit billede i stedet for "URL_TIL_DIT_BILLEDE". Tilpas yderligere teksten og tilføj flere eksempler efter behov for at fuldføre dokumentationen.]*

 