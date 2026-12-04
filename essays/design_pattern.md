---
layout: essay
type: essay
title: "Don't Reinvent the Wheel: Design Patterns in Manoa Carpool"
# All dates must be YYYY-MM-DD format!
date: 2026-12-03
published: true
labels:
  - Engineering
  - Reflection
  - Design Patterns
  - Final Project
---
<img width="200px" src="../img/hmmcat.jpeg">



# Don't Reinvent the Wheel: Design Patterns in Manoa Carpool

## Every Road Leads Somewhere

Imagine building a car from scratch. Instead of using existing designs for the engine, steering wheel, and braking system, you decide to invent everything yourself. While this might sound creative, it would require unnecessary time and effort to solve problems that engineers have already solved.

Software engineering works in a similar way. Developers often encounter problems that other developers have experienced before. Instead of starting from scratch, they can use established solutions known as **design patterns**.

Design patterns are reusable approaches to common software design problems. They are not specific pieces of code that developers simply copy and paste. Instead, they provide a general structure that developers can adapt to their application's needs.

Design patterns are commonly divided into three categories:

- **Creational Patterns:** Focus on how objects are created.
- **Structural Patterns:** Focus on how different components work together.
- **Behavioral Patterns:** Focus on how objects communicate and share responsibilities.

During the development of our final project, [Manoa Carpool](https://github.com/manoa-carpool/manoa-carpool), I realized that several of these patterns were already present in our code.

## One Engine, Many Passengers

One of my responsibilities in Manoa Carpool was working with the database and deploying our application through Vercel. Our application uses PostgreSQL with Prisma ORM to manage information such as user accounts, rides, requests, ratings, and reports.

Our `prisma.ts` file creates and exports a shared Prisma Client instance.

```typescript
const adapter = new PrismaPg({ connectionString });
const prisma = new PrismaClient({ adapter });

export { prisma };
```

Instead of creating a new Prisma Client every time a developer needs to access the database, other files can import the existing instance.

This follows a **Singleton-style pattern**, a creational pattern that focuses on sharing a single instance of an object. Although our implementation is not a strict Singleton that guarantees one instance across every server environment, it follows the same general idea of reusing an existing object.

I think of this as a carpool itself. Instead of having every passenger bring a separate vehicle, multiple passengers share one vehicle. Similarly, different parts of our application can share the same database client.

## Speaking the Same Language

Another interesting example appeared while I was developing the ride detail page. I wanted users to see the driving route between their pickup location and destination.

To accomplish this, our application uses Leaflet to display the map and OSRM to retrieve driving routes. However, these two systems use different coordinate formats. The route service returns longitude before latitude, while Leaflet expects latitude before longitude.

Our `RideRouteMap.tsx` component handles this difference through a simple conversion.

```typescript
setRoute(
  first.geometry.coordinates.map(
    ([lon, lat]) => [lat, lon]
  )
);
```

This demonstrates the idea behind the **Adapter pattern**, a structural design pattern that allows incompatible interfaces to work together.

Another example is our use of `PrismaPg`, which acts as a database adapter between Prisma Client and PostgreSQL.

An adapter is similar to a translator. Two people may have the same destination but speak different languages. Rather than forcing either person to learn an entirely new language, a translator allows them to communicate.

Without the coordinate conversion, our map could display an incorrect route. A small design decision can prevent a surprisingly large problem.

## Behind the Steering Wheel

When driving a car, we do not need to understand every mechanical process happening inside the engine. We simply press the accelerator, turn the steering wheel, or apply the brakes.

Our application uses a similar approach through the **Facade pattern**.

In `rideActions.ts`, we created server-side functions such as `createRide()` and `cancelRide()`.

When a driver posts a ride, the application calls:

```typescript
await createRide({ ...values, driverEmail });
```

Behind this simple function call, the server performs several operations:

1. Verifies the user's authentication.
2. Validates the submitted ride information.
3. Checks whether the selected locations are valid.
4. Retrieves the driver's database record.
5. Saves the ride to PostgreSQL.
6. Revalidates the affected pages.

The user interface does not need to manage each operation individually. It only needs to call the appropriate function.

This resembles the Facade pattern because it provides a simpler interface to a more complicated process. It also separates the user interface from database operations and security checks, making our application easier to maintain.

## Building with Spare Parts

Manoa Carpool also uses **component composition**, a common design approach in React.

Instead of developing every page as one large block of code, React allows developers to build interfaces using smaller components. These components can be combined, reused, and maintained separately.

For example, our driver page uses components such as `Card`, `Button`, `Form`, and `Badge`. Our ride detail page also separates the map into its own `RideRouteMap` component.

This allows us to modify the map without rewriting the entire ride detail page. Although component composition is not one of the traditional Gang of Four design patterns, it follows the same principle of organizing software into reusable and manageable parts.

This is particularly useful in a group project because different team members can work on separate components without constantly modifying the same files.

## The Road Ahead

Before taking ICS 314, I mostly focused on making my code work. However, working on Manoa Carpool taught me that functional code is only one part of software engineering. Code must also be understandable, maintainable, and flexible enough to support future changes.

Our application demonstrates several established design approaches, including Singleton-style resource sharing, the Adapter pattern, the Facade pattern, and component composition.

I also learned that developers do not necessarily need to memorize every design pattern before writing software. Sometimes, we naturally apply these ideas while solving practical problems. Understanding their names and purposes allows us to recognize these solutions and use them more intentionally in future projects.

Ultimately, design patterns are not about making software unnecessarily complicated. They are about learning from problems that have already been solved.

After all, if our goal is to help students get to UH Mānoa, there is no reason to reinvent the wheel along the way.

## References

- Refactoring.Guru. [What's a Design Pattern?](https://refactoring.guru/design-patterns/what-is-pattern)
- Refactoring.Guru. [Classification of Patterns](https://refactoring.guru/design-patterns/classification)
- Refactoring.Guru. [Singleton Design Pattern](https://refactoring.guru/design-patterns/singleton)
- Refactoring.Guru. [Adapter Design Pattern](https://refactoring.guru/design-patterns/adapter)
- Refactoring.Guru. [Facade Design Pattern](https://refactoring.guru/design-patterns/facade)
- Prisma Documentation. [Database Connections](https://www.prisma.io/docs/orm/prisma-client/setup-and-configuration/databases-connections)
- Next.js Documentation. [Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- React Documentation. [Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)

### Project Source Code

- [Manoa Carpool Repository](https://github.com/manoa-carpool/manoa-carpool)
- [Prisma Client Implementation](https://github.com/manoa-carpool/manoa-carpool/blob/main/src/lib/prisma.ts)
- [Ride Route Map](https://github.com/manoa-carpool/manoa-carpool/blob/main/src/components/RideRouteMap.tsx)
- [Ride Actions](https://github.com/manoa-carpool/manoa-carpool/blob/main/src/lib/rideActions.ts)
- [Driver Page](https://github.com/manoa-carpool/manoa-carpool/blob/main/src/app/drive/DriveClient.tsx)
