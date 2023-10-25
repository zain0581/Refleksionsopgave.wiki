# Database Programmering med ASP.NET og Entity Framework

Velkommen til vores GitHub Wiki-side, der udforsker Database Programmering med ASP.NET og Entity Framework. Denne vejledning dækker, hvordan man arbejder med databaser ved hjælp af ASP.NET og Entity Framework og introducerer begreberne Code First-tilgang og migrations.

## Introduktion til Database Programmering med ASP.NET

Database programmering med ASP.NET indebærer oprettelse, opdatering, sletning og søgning af data i en database. ASP.NET tilbyder forskellige værktøjer og teknologier til at arbejde med databaser, og en af de mest anvendte er Entity Framework.

## Hvad er Entity Framework?

**Entity Framework** er et objekt-relationalt mapper (ORM) værktøj udviklet af Microsoft. Det giver udviklere mulighed for at arbejde med databaser ved hjælp af objektorienterede koncepter, hvilket gør det lettere at håndtere og manipulere data. Entity Framework kan integreres med ASP.NET-applikationer og giver en abstraktion af databaseoperationer.

### Fordele ved Entity Framework:

- **Objektorienteret Programmering:** Entity Framework lader udviklere arbejde med databaser som objekter, hvilket gør det mere naturligt for dem, der allerede er bekendt med objektorienteret programmering.

- **Abstraktion af Databasen:** Entity Framework abstraherer kompleksiteten af ​​at skrive SQL-forespørgsler og tilbyder en mere struktureret tilgang til at arbejde med databaser.

- **Øget Produktivitet:** Ved at reducere mængden af ​​boilerplate-kode øger Entity Framework produktiviteten ved udviklingen af databaserelaterede funktioner.

## Code First Tilgang og Migrations

**Code First-tilgangen** i Entity Framework tillader udviklere at definere databasemodellen ved hjælp af kode, primært klasser og attributter, i stedet for at bruge en visuel designer eller XML-konfiguration. Denne tilgang giver mere kontrol over databasen og dens relationer og er især nyttig, når udviklerne allerede har en eksisterende domænemodel.

### Eksempel på Entiteter med Code First-tilgang:

```csharp
public class Book
{
    public int Id { get; set; }
    public string Title { get; set; }
    public string Description { get; set; }
    public DateTime ReleaseDate { get; set; }
    public List<Genre> Genres { get; set; }
    public List<ReservedBook> ReservedBooks { get; set; }
    public List<BorrowedBook> BorrowedBooks { get; set; }
}

public class Genre
{
    public int Id { get; set; }
    public string Name { get; set; }
    public List<Book> Books { get; set; }
}

## DatabaseContext Klasse

I Entity Framework Code First-tilgangen defineres databasen ved hjælp af en klasse kaldet DatabaseContext. Denne klasse er en underklasse af DbContext og indeholder egenskaber, der repræsenterer tabellerne i databasen. Her er et eksempel på en DatabaseContext-klasse:

```csharp
namespace H3_Library.DAL.Database
{
    public class DatabaseContext : DbContext
    {
        public DatabaseContext(DbContextOptions<DatabaseContext> options) : base(options)
        {
        }

        public DbSet<Book> Books { get; set; }
        public DbSet<Account> Accounts { get; set; }
        public DbSet<BorrowedBook> BorrowedBooks { get; set; }
        public DbSet<ReservedBook> ReservedBooks { get; set; }
        public DbSet<Author> Authors { get; set; }
        public DbSet<Genre> Genres { get; set; }
    }
}

Databaser programmeret ved hjælp af ASP.NET og Entity Framework med Code First-tilgang og migrations muliggør effektiv datamanipulation, versionering og vedligeholdelse af databaser over tid.

*[Bemærk: Yderligere detaljer og best practices for Code First-tilgang, migrations og DatabaseContext-klassen kan findes i officielle dokumentation og ressourcer.]*
