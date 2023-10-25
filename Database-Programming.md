            +---------------------------------------------------+
            |                   Library Database                 |
            +---------------------------------------------------+
                        |
                        V
            +-----------------------------------+
            |               Account             |
            +-----------------------------------+
            | AccountId (PK)                     |
            | FirstName                          |
            | LastName                           |
            | Email                              |
            | Password                           |
            | PhoneNumber                        |
            | CreateDate                         |
            | Role                               |
            +-----------------------------------+
                        |
                        V
            +-----------------------------------+
            |               Author              |
            +-----------------------------------+
            | AuthorId (PK)                      |
            | FirstName                          |
            | LastName                           |
            | DateOfBirth                        |
            +-----------------------------------+
                        |
                        V
            +-----------------------------------+
            |                Genre               |
            +-----------------------------------+
            | GenreId (PK)                       |
            | Name                              |
            +-----------------------------------+
                        |
                        V
            +-----------------------------------+
            |                Book                |
            +-----------------------------------+
            | BookId (PK)                        |
            | Title                              |
            | Description                        |
            | ReleaseDate                        |
            | AuthorId (FK)                      |
            +-----------------------------------+
                |              |
                V              V
    +-------------------+   +-------------------+
    |      BookGenre    |   |   BorrowedBook    |
    +-------------------+   +-------------------+
    | BookId (FK)       |   | BorrowId (PK)     |
    | GenreId (FK)      |   | BorrowDate        |
    |                   |   | DueDate           |
    +-------------------+   | BookId (FK)       |
                            | AccountId (FK)    |
                            +-------------------+

## Billede af ER/DIAGRAM

![db_diagram](https://github.com/zain0581/Refleksionsopgave/assets/97877518/f4f6f003-f5e4-44ef-8b3d-0c0a2a3d0bc2)


