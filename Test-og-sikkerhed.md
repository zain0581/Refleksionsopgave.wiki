# Test og Sikkerhed i C# med xUnit

Velkommen til vores GitHub Wiki-side, der udforsker testning og sikkerhed i C# ved hjælp af xUnit. Denne vejledning dækker grundlæggende koncepter inden for testning og sikkerhed i C# og demonstrerer brugen af xUnit, et populært testrammeværk til .NET-applikationer.

## Testning i C# med xUnit

### Hvad er xUnit?

**xUnit** er et open-source testrammeværk til .NET-applikationer, der bruges til at skrive og køre automatiserede tests i C#. xUnit følger principperne for behavior-driven development (BDD) og gør det muligt for udviklere at skrive tests til deres kodebase for at sikre, at den opfører sig som forventet.

### Fordele ved xUnit:

- **Letforståelig Syntax:** xUnit har en enkel og letforståelig syntax, hvilket gør det nemt at skrive tests, selv for begyndere.

- **Stærk Integration med .NET-platformen:** xUnit er fuldt integreret med .NET-platformen og understøtter testning af forskellige .NET-applikationstyper.

- **Parallelt Kørsel af Tests:** xUnit understøtter parallel kørsel af tests, hvilket kan reducere samlet testtid for større projekter.



## Testning af BookRepository 

I denne vejledning vil vi demonstrere, hvordan man udfører testning af en `BookRepository` klasse ved hjælp af xUnit. Vi antager, at du allerede har oprettet en `BookRepository` klasse, der implementerer databaselogikken. Vi vil skrive en testmetode, der tester `GetAllBooks` metoden i `BookRepository`.

Følgende kodeeksempel viser, hvordan du kan udføre testning af `GetAllBooks` metoden ved hjælp af en in-memory database til formålet.


```csharp
using Microsoft.EntityFrameworkCore;
using H3_Library.DAL.Database;
using H3_Library.DAL.Entities;
using H3_Library.DAL.Repositories;
using Xunit;
using System.Threading.Tasks;

namespace H3_Library.XTest
{
    public class BookRepositoryTests
    {
        [Fact]
        public async Task GetAllBooks_ShouldReturnListOfBooks()
        {
            // Arrange
            var dbContextOptions = new DbContextOptionsBuilder<DatabaseContext>()
                .UseInMemoryDatabase(databaseName: "TestDatabase")
                .Options;

            using (var context = new DatabaseContext(dbContextOptions))
            {
                // Initialize your in-memory database with test data
                // Add books with required properties (Description, Title)
                context.Book.Add(new Book { Description = "Sample Description 1", Title = "Sample Title 1" });
                context.Book.Add(new Book { Description = "Sample Description 2", Title = "Sample Title 2" });
                context.SaveChanges();

                var repository = new BookRepository(context); // Assuming you have a BookRepository class implementing your repository

                // Act
                var result = await repository.GetAllBooks();

                // Assert
                Assert.NotNull(result);
                Assert.True(result.Count > 0);
            }
        }
    }
}

I denne testmetode anvender vi UseInMemoryDatabase til at oprette en in-memory database til testformål. Vi initialiserer derefter denne database med et par bogposter og tester, om GetAllBooks metoden returnerer en liste med bøger.
