
# Shopping Cart – Test-Driven Development (TDD)

![C#](https://img.shields.io/badge/Language-C%23-blue)
![.NET](https://img.shields.io/badge/.NET-6.0-purple)
![TDD](https://img.shields.io/badge/Approach-TDD-green)

## Project Overview

A C# shopping cart application developed using Test-Driven
Development (TDD), demonstrating business logic implementation,
automated unit testing and separation of concerns.

The application focuses on calculating shopping cart bills
with and without promotional offers.

## Key Features

- Shopping cart billing calculations
- Buy Two, Get One Free promotional offer
- Bill calculation without promotional offers
- Automated unit testing
- Separation of business logic and test code

## Technologies Used

- C#
- .NET 6
- Visual Studio 2022
- Unit Testing
- Test-Driven Development (TDD)
- Git and GitHub

## Development Approach

This project follows the Test-Driven Development methodology:

1. Red – Write a failing test for a business requirement.
2. Green – Implement the code required to pass the test.
3. Refactor – Improve code quality while ensuring tests pass.

The objective is to develop reliable, testable and maintainable
business logic.

## Project Structure

```text
ShoppingCart.Core.Test/
├── ShoppingCart.Core/
│   └── Shopping cart business logic
├── ShoppingCart.Core.Test/
│   └── Automated unit tests
├── ShoppingCart.Core.Test.sln
└── README.md
```

## Test Scenarios

| Scenario | Expected Behaviour |
|----------|-------------------|
| Billing without an offer | Calculate the standard bill |
| Buy Two, Get One Free | Apply the promotional discount |

## Getting Started

### Prerequisites

- .NET 6 SDK or a compatible development environment
- Visual Studio or Visual Studio Code
- Git

### Clone the Repository

```bash
git clone https://github.com/SwetalanaM/ShoppingCart.Core.Test.git
cd ShoppingCart.Core.Test
```

### Restore Dependencies

```bash
dotnet restore
```

### Build the Solution

```bash
dotnet build
```

### Run Unit Tests

```bash
dotnet test
```

## Skills Demonstrated

- Object-oriented programming
- Test-driven development
- Business rule implementation
- Automated unit testing
- Separation of concerns
- Maintainable code development

## About the Author

Swetalana Mohanty

Senior Full-Stack Software Engineer with 16 years of
professional software development experience.

Technical expertise:

- C# and ASP.NET Core
- Angular and TypeScript
- SQL Server
- REST API development
- Enterprise application development

GitHub: https://github.com/SwetalanaM
