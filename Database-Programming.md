# Database Programmering med ASP.NET og Entity Framework

Velkommen til vores GitHub Wiki-side, der udforsker Database Programmering med ASP.NET og Entity Framework. Database programmering er afgørende for udviklingen af ​​databaser og er ofte central for mange webapplikationer. Denne vejledning vil dække, hvordan man programmerer databaser ved hjælp af ASP.NET og Entity Framework samt introducere begrebet Entity-Relationship (ER) diagrammer.

## Introduktion til Database Programmering med ASP.NET

Database programmering med ASP.NET involverer oprettelse, opdatering, sletning og søgning af data i en database. ASP.NET tilbyder forskellige værktøjer og teknologier til at arbejde med databaser, og en af ​​de mest anvendte er Entity Framework.

## Hvad er Entity Framework?

**Entity Framework** er et objekt-relationalt mapper (ORM) værktøj udviklet af Microsoft. Det giver udviklere mulighed for at arbejde med databaser ved hjælp af objektorienterede koncepter, hvilket gør det lettere at håndtere og manipulere data. Entity Framework kan integreres med ASP.NET-applikationer og giver en abstraktion af databaseoperationer.

### Fordele ved Entity Framework:

- **Objektorienteret Programmering:** Entity Framework lader udviklere arbejde med databaser som objekter, hvilket gør det mere naturligt for dem, der allerede er bekendt med objektorienteret programmering.

- **Abstraktion af Databasen:** Entity Framework abstraherer kompleksiteten af ​​at skrive SQL-forespørgsler og tilbyder en mere struktureret tilgang til at arbejde med databaser.

- **Øget Produktivitet:** Ved at reducere mængden af ​​boilerplate-kode øger Entity Framework produktiviteten ved udviklingen af databaserelaterede funktioner.

## Entity-Relationship (ER) Diagrammer

**Entity-Relationship (ER) diagrammer** er visuelle repræsentationer af datastrukturen i en database. De viser, hvordan forskellige entiteter i databasen er relateret til hinanden. ER-diagrammer bruges til at designe og planlægge databaser ved at illustrere tabeller, relationer og nøgler.

### Elementer i et ER-diagram:

- **Entiteter:** Representerer objekter eller koncepter såsom kunder, produkter eller ordrer.

- **Relationer:** Angiver, hvordan entiteterne er forbundet. Relationer kan være én-til-én, én-til-mange eller mange-til-mange.

- **Nøgler:** Identificerer entiteter og deres relationer unikt. Primærnøgler og fremmednøgler er centrale elementer i et ER-diagram.

## Implementering af Databaser med ASP.NET og Entity Framework

Når du arbejder med ASP.NET og Entity Framework, oprettes og administreres databaser ved hjælp af kode. Entiteter repræsenteres som klasser, og relationer defineres ved at angive nøgler og navigations egenskaber. Entity Framework tager sig af SQL-generering og databaseinteraktion i baggrunden.

Følgende er et eksempel på, hvordan en entitet og dens relation kan defineres ved hjælp af Entity Framework i ASP.NET:

```csharp
public class Book
{
        public int Id { get; set; }
        public string Title { get; set; }
        public string Description { get; set; }
        public DateTime ReleaseDate { get; set; }
        public List<Genre> Genre { get; set; }
        public List<ReservedBook> ReservedBook { get; set; }
        public List<BorrowedBook> BorrowedBook { get; set; }
}

public class Genre
{
        public int Id { get; set; }
        public string Name { get; set; }
        public List<Book> Book { get; set; }
}


## Billede af ER/DIAGRAM

![db_diagram](https://github.com/zain0581/Refleksionsopgave/assets/97877518/f4f6f003-f5e4-44ef-8b3d-0c0a2a3d0bc2)


