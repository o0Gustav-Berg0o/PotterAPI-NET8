# Potter API - .NET Web API

A RESTful Web API built with .NET 8 that provides Harry Potter data including books, characters, spells, and Hogwarts houses.

## Features

- **Books**: Get information about all 8 Harry Potter books
- **Characters**: Access character data with relationships (parent-child)
- **Houses**: Retrieve Hogwarts house information with colors
- **Spells**: Browse through Harry Potter spells and their uses
- **Random endpoints**: Get random items from any collection

## API Endpoints

### Books
- `GET /api/books` - Get all books
- `GET /api/books/{id}` - Get a specific book
- `GET /api/books/random` - Get a random book

### Characters
- `GET /api/characters` - Get all characters
- `GET /api/characters/{id}` - Get a specific character
- `GET /api/characters/random` - Get a random character

### Houses
- `GET /api/houses` - Get all houses
- `GET /api/houses/{id}` - Get a specific house
- `GET /api/houses/random` - Get a random house

### Spells
- `GET /api/spells` - Get all spells
- `GET /api/spells/{id}` - Get a specific spell
- `GET /api/spells/random` - Get a random spell

## Database Schema

The database uses a normalized relational model with the following tables:
- **Books**: Core book information
- **Houses**: Hogwarts houses
- **HouseColors**: House color associations (normalized)
- **Characters**: Character information with house relationships
- **CharacterChildren**: Parent-child relationships between characters
- **Spells**: Spell names and uses

### ERD Diagram

See `PotterAPI.mermaid` for the entity relationship diagram.

## Tech Stack

- **.NET 8**: Web API framework
- **Entity Framework Core 8**: ORM for database access
- **SQL Server**: Database engine
- **Swagger/OpenAPI**: API documentation

## Getting Started

### Prerequisites
- .NET 8 SDK
- SQL Server (or LocalDB)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/o0Gustav-Berg0o/PotterAPI-NET8.git
cd PotterAPI-NET8
```

2. Update the connection string in `appsettings.json`:
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=YOUR_SERVER;Database=PotterDB;..."
}
```

3. Create the database:
```bash
# Run the SQL script
sqlcmd -S YOUR_SERVER -i Database/Schema.sql
```

4. Run the application:
```bash
dotnet restore
dotnet run
```

5. Access Swagger UI at: `http://localhost:5000/swagger`

## Project Structure

```
PotterAPI/
├── Controllers/          # API Controllers
│   ├── BooksController.cs
│   ├── CharactersController.cs
│   ├── HousesController.cs
│   └── SpellsController.cs
├── Models/              # Entity models
│   ├── Book.cs
│   ├── Character.cs
│   ├── CharacterChild.cs
│   ├── House.cs
│   ├── HouseColor.cs
│   └── Spell.cs
├── DTOs/                # Data Transfer Objects
│   ├── BookDto.cs
│   ├── CharacterDto.cs
│   ├── HouseDto.cs
│   └── SpellDto.cs
├── Data/                # Database context
│   ├── PotterDbContext.cs
│   └── DataSeeder.cs
├── Database/            # SQL scripts
│   └── Schema.sql
└── Program.cs           # Application entry point
```

## Original API

This project is based on the Potter API by Federico Perin:
- Repository: https://github.com/fedeperin/potterapi
- Live API: https://potterapi-fedeperin.vercel.app

## License

MIT License