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

### API Kommunikation:

Alle disse GUI-elementer kommunikerer med backenden via API-kald. Disse kald bruger Angular's `HttpClientModule` til at sende asynkrone anmodninger til serveren. API'et tilbyder forskellige endepunkter til at håndtere forespørgsler relateret til bøger.

### Teknisk Implementering og Databasestruktur:

**Database Struktur:**

![Database Schema](URL_TIL_DIT_BILLEDE)

Dette diagram viser den overordnede struktur af databasen, inklusive tabeller for brugere, bøger og deres egenskaber.

Denne integration af GUI og API muliggør en brugervenlig og effektiv oplevelse for både brugere og administratorer, idet de nemt kan søge, tilføje, opdatere og slette bøger i bibliotekets samling.

*[Notér: Husk at inkludere det faktiske link til dit billede i stedet for "URL_TIL_DIT_BILLEDE".]*


# GUI-Programmering med Angular til Biblioteksstyringssystemer

Velkommen til vores GitHub Wiki-side dedikeret til GUI-programmering ved brug af Angular-frameworket til biblioteksstyringssystemer. Angular er et kraftfuldt og bredt anvendt front-end-framework, der giver udviklere mulighed for at opbygge dynamiske og responsive brugergrænseflader. I denne vejledning vil vi udforske, hvordan man udnytter Angular til at skabe interaktive og brugervenlige grænseflader til din biblioteksstyringsapplikation.

## Getting Started with Angular

Angular er baseret på TypeScript og tilbyder en komponentbaseret arkitektur. Her er nogle centrale begreber at forstå, når du arbejder med Angular:

### Komponenter og Skabeloner

I Angular er brugergrænsefladen opbygget ved hjælp af komponenter. Komponenter er de grundlæggende byggeklodser i en Angular-applikation og består af skabeloner, stilarter og logik. Skabeloner definerer UI'ets struktur, mens stilarterne giver udseendet.

### Databinding

Angular tilbyder kraftfulde databinding-funktioner, der giver mulighed for at binde komponentegenskaber til DOM-elementer. To-vejs databinding sikrer, at ændringer i UI'en afspejler sig tilbage i komponenten og omvendt.

### Direktiver og Rør

Direktiver bruges til at manipulere DOM'en og tilføje adfærd til elementer. Rør tillader dig at transformere data, før det vises i UI'et. Angular tilbyder indbyggede direktiver og rør og mulighed for at oprette brugerdefinerede.

## Centrale Funktioner til Biblioteksstyrings-UI'er

### Dynamiske UI-opdateringer

Databindingen i Angular sikrer, at UI'en opdateres dynamisk, når den underliggende data ændres. Dette er særligt nyttigt for realtidsopdateringer, som f.eks. visning af tilgængelige bøger eller opdatering af brugerprofiler.

### Routing

Angulas kraftfulde router muliggør oprettelse af en single-page application (SPA)-oplevelse. Du kan navigere mellem forskellige visninger (f.eks. bogliste, brugerprofil) uden fulde sideindlæsninger, hvilket giver en smidig brugeroplevelse.

### Formularer og Validering

Angular tilbyder robuste mekanismer til formularhåndtering, herunder formularvalidering og fejlhåndtering. Du kan oprette komplekse formularer til opgaver som brugerregistrering eller bogtjek og sikre dataintegritet.

## CRUD-Funktioner i Biblioteksstyringssystemet

For at gøre vores biblioteksstyringsapplikation komplet har vi implementeret CRUD-funktioner:

- **Opret (Create):** Tilføj nye bøger til biblioteket med relevant information.
- **Læs (Read):** Søg efter bøger, vis detaljer om bøger og se tilgængelighed.
- **Opdater (Update):** Rediger oplysninger om eksisterende bøger eller opdater status.
- **Slet (Delete):** Fjern bøger fra biblioteket efter behov.

Her er et billede, der viser et eksempel på vores CRUD-funktionalitet:
![image](https://github.com/zain0581/Refleksionsopgave/assets/97877518/7c631527-b8d5-4900-a53a-ca47cc221a29)

Disse funktioner giver bibliotekarer mulighed for nemt at administrere bibliotekets ressourcer og giver brugerne mulighed for at interagere med biblioteket på en sømløs måde.

Husk at erstatte "URL_TIL_DIT_BILLEDE" med den faktiske webadresse til dit billedes placering på internettet.
