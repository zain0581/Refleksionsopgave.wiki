# Testning af BookRepository i C# med xUnit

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
