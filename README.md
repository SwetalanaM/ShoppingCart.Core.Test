
# Shopping Cart Engine | C# | TDD | Design Patterns

![C#](https://img.shields.io/badge/Language-C%23-blue)
![.NET](https://img.shields.io/badge/.NET-6.0-purple)
![xUnit](https://img.shields.io/badge/Testing-xUnit-green)
![TDD](https://img.shields.io/badge/Approach-TDD-orange)

## Overview

A C# shopping cart business logic engine developed using
Test-Driven Development (TDD), demonstrating object-oriented
design, extensible promotional rules, automated unit testing
and separation of concerns.

The project implements shopping basket management, promotional
discount processing and bill generation.

## Features

- Add and remove products from a shopping basket
- Manage product quantities
- Calculate shopping basket subtotals
- Apply Buy Two, Get One Free promotions
- Support mix-and-match promotional offers
- Identify eligible products for discounts
- Calculate discounts using the lowest eligible product price
- Process multiple promotional handlers
- Generate final bills after applying discounts

## Technologies

- C#
- .NET 6
- xUnit
- Moq
- Coverlet
- LINQ
- Git and GitHub

## Architecture and Design Patterns

The solution separates domain models, business logic,
promotional offer processing and automated tests.

### Chain of Responsibility Pattern

Promotional offers are implemented using the Chain of
Responsibility design pattern.

The abstract OfferHandler class defines the common contract
for promotional handlers and allows handlers to be chained
together.

BuyTwoGetOneFreeOfferHandler implements a specific
promotional rule, while OfferHandlerProcess coordinates
the execution of registered handlers.

This design provides a foundation for introducing additional
promotional rules without modifying the existing billing logic.

### Design Principles

- Separation of concerns
- Interface-based programming
- Encapsulation
- Abstraction and inheritance
- Single Responsibility Principle
- Open/Closed Principle

## Project Structure

```text
ShoppingCart.Core.Test/
├── ShoppingCart.Core/
│   ├── Domain/
│   │   ├── Product.cs
│   │   ├── OfferItem.cs
│   │   ├── BillDiscount.cs
│   │   └── ShoppingBill.cs
│   └── Processor/
│       ├── IShoppingBasket.cs
│       ├── ShoppingBasket.cs
│       ├── Bill/
│       └── Offer/
├── ShoppingCart.Core.Test/
│   ├── BillTest/
│   ├── OfferTest/
│   └── ShoppingCartTest/
├── ShoppingCart.Core.Test.sln
└── README.md
```

## Automated Testing

The solution contains 19 xUnit test methods covering
shopping basket operations, promotional offer processing
and bill generation.

Tests follow the Arrange, Act, Assert approach.

### Test Scenarios

| Scenario | Expected Behaviour |
|---|---|
| Empty basket | Generate a zero-value bill |
| Add different products | Maintain separate basket entries |
| Add identical products | Increase product quantity |
| Billing without offers | Calculate standard bill |
| Three eligible items | Apply one promotional discount |
| Two eligible items | Do not apply a discount |
| Mixed eligible products | Apply the lowest eligible price |
| Ineligible products | Exclude from promotional calculation |
| Multiple offer handlers | Process registered handlers |

## Getting Started

### Prerequisites

- .NET 6 SDK
- Git

### Clone the Repository

```bash
git clone https://github.com/SwetalanaM/ShoppingCart.Core.Test.git
cd ShoppingCart.Core.Test
```

### Build and Run Tests

```bash
dotnet restore
dotnet build
dotnet test
```

### Collect Code Coverage

```bash
dotnet test --collect:"XPlat Code Coverage"
```

## Future Enhancements

- Upgrade to a supported .NET LTS version
- Improve input validation
- Use decimal for monetary calculations
- Extend edge-case test coverage
- Add additional promotional rules
- Configure GitHub Actions for continuous integration

## About the Author

Swetalana Mohanty

Senior Full-Stack Software Engineer with 16 years of
professional software development experience.

Technical expertise includes C#, ASP.NET Core, Angular,
TypeScript, SQL Server, REST APIs and enterprise
application development.

GitHub: https://github.com/SwetalanaM
