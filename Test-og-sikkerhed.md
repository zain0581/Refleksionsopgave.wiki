# Test og Sikkerhed i C# med xUnit

Velkommen til vores GitHub Wiki-side, der udforsker testning og sikkerhed i C# ved hjælp af xUnit. Denne vejledning dækker grundlæggende koncepter inden for testning og sikkerhed i C# og demonstrerer brugen af xUnit, et populært testrammeværk til .NET-applikationer.

## Testning i C# med xUnit

### Hvad er xUnit?

**xUnit** er et open-source testrammeværk til .NET-applikationer, der bruges til at skrive og køre automatiserede tests i C#. xUnit følger principperne for behavior-driven development (BDD) og gør det muligt for udviklere at skrive tests til deres kodebase for at sikre, at den opfører sig som forventet.

### Fordele ved xUnit:

- **Letforståelig Syntax:** xUnit har en enkel og letforståelig syntax, hvilket gør det nemt at skrive tests, selv for begyndere.

- **Stærk Integration med .NET-platformen:** xUnit er fuldt integreret med .NET-platformen og understøtter testning af forskellige .NET-applikationstyper.

- **Parallelt Kørsel af Tests:** xUnit understøtter parallel kørsel af tests, hvilket kan reducere samlet testtid for større projekter.

### Eksempel på en xUnit Test:

Her er et eksempel på en simpel xUnit-test i C#:

```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }
}

public class CalculatorTests
{
    [Fact]
    public void Add_ShouldReturnCorrectSum()
    {
        // Arrange
        Calculator calculator = new Calculator();

        // Act
        int result = calculator.Add(2, 3);

        // Assert
        Assert.Equal(5, result);
    }
}
