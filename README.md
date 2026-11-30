1. **Project name**                                                                                                                                                          
**Online Bus Ticket Booking System** is a web application where passengers search trips, pick seats and get an e-ticket, and bus company admins manage routes, buses and schedules.

2. **Problem statement**                                                                                                                                                    
Travelers who buy tickets at the station often arrive to find the bus full, with no way to check seats beforehand.                                                          
• Wasted trips: passengers cannot see seat availability before leaving home.                                                                                               
• No seat choice: seats are assigned at the counter, so passengers cannot choose or preview them.                                                                             
• Queues and paper tickets: peak hours mean long lines, and paper tickets can be lost or sold twice.                                                                   
• Manual operations: companies track routes, schedules and sales by hand, which makes reports slow and error-prone.                                                         
3. **Objective**                                                                                                                                                            
Develop a web-based system that lets travelers book bus seats online and lets bus companies manage trips from one admin panel.                                             
Specific objectives:                                                                                                                                                       
.  Let passengers search trips by origin, destination and date, with live seat availability.                                                                                 
.  Let passengers choose seats on a seat map and book online.                                                                                                            
.  Issue an e-ticket with a unique booking code that can be downloaded or shown on a phone.                                                                               
.  Give admins an admin panel to manage routes, buses and schedules and to view bookings and sales reports.                                                               
.  Prevent the same seat from being booked twice for the same trip.

## 4. Scope of the Project

The system will focus on online ticket booking, seat selection, trip management, and ticket generation. It will provide passengers and administrators with a simple platform to manage bus transportation services efficiently.

## 5. Expected Benefits
. Saves passengers time by reducing queues.

. Makes seat availability easy to check.

. Reduces double booking.

. Improves bus company record management.

## 6. User Roles
- **Passenger**
- **Admin** 

## 7. Technologies Used
- ASP.NET Core Razor Pages (.NET 10).
- Entity Framework Core.
- ASP.NET Core Identity.
- SQL Server (managed with SSMS).
- Visual Studio, Git and GitHub.

## 8. System Structure and Architecture

### 8.1 Overview of the System Architecture

The Online Bus Ticket Booking System is developed using **ASP.NET Core Razor Pages (.NET 10)** and follows a layered application structure. The system separates the user interface, application logic, and database operations to make the application easier to understand, maintain, and extend.

The application is organised into the following main layers:

1. **Presentation Layer:** Provides the web pages that passengers and administrators interact with.
2. **Application and Business Logic Layer:** Handles the main operations of the system, including booking, seat selection, payment processing, ticket generation, and user management.
3. **Data Access Layer:** Communicates with SQL Server through Entity Framework Core to store, retrieve, and manage application information.

### 8.2 System Architecture Diagram

The following diagram illustrates how the different parts of the system communicate.

```mermaid
flowchart TD
    A[Users] --> B[ASP.NET Core Razor Pages]

    B --> C[Passenger Pages]
    B --> D[Admin Pages]
    B --> E[Account Pages]

    C --> F[Application Logic and Services]
    D --> F
    E --> G[ASP.NET Core Identity]

    F --> H[Booking Service]
    F --> I[Payment Gateway Service]
    F --> J[Ticket Generation Service]
    F --> K[Seat Hold Cleanup Service]

    G --> L[Entity Framework Core]
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M[(SQL Server Database)]
```

### 8.3 Presentation Layer

The presentation layer is responsible for displaying the application to users and receiving their input.

The system uses **ASP.NET Core Razor Pages** to create its web interface. Razor Pages combine `.cshtml` files, which contain the HTML and Razor user interface, with `.cshtml.cs` files, which contain the C# code responsible for processing user requests.

The presentation layer is mainly located inside the `Pages` folder.

It is divided into the following sections:

#### A. Passenger Pages

Located in: `Pages/`

These pages allow passengers to interact with the booking system.

| Page / Folder | Responsibility |
|---|---|
| `Index.cshtml` | Displays the application's home page. |
| `Trips/Search.cshtml` | Allows passengers to search for available trips. |
| `Trips/Details.cshtml` | Displays information about a selected trip. |
| `Booking/SeatSelection.cshtml` | Displays the bus seat map and allows passengers to select seats. |
| `Booking/Checkout.cshtml` | Allows passengers to provide passenger details and proceed with payment. |
| `Booking/Confirmation.cshtml` | Displays booking confirmation information. |
| `Booking/History.cshtml` | Displays a passenger's previous bookings. |
| `Booking/TicketDownload.cshtml` | Provides access to the generated e-ticket. |

#### B. Account Pages

Located in: `Pages/Account/`

These pages handle user account operations using ASP.NET Core Identity.

| Page | Responsibility |
|---|---|
| `Register.cshtml` | Allows new passengers to create accounts. |
| `Login.cshtml` | Allows registered users to log in. |
| `Logout.cshtml` | Allows users to log out. |
| `Profile.cshtml` | Displays and manages user profile information. |
| `AccessDenied.cshtml` | Displays a message when a user is denied access to a protected page. |

#### C. Administrator Pages

Located in: `Pages/Admin/`

These pages provide administrators with tools to manage the transportation system.

| Folder / Page | Responsibility |
|---|---|
| `Admin/Index.cshtml` | Provides the administrator dashboard. |
| `Admin/Buses/` | Allows administrators to create, view, edit, and delete bus records. |
| `Admin/Routes/` | Allows administrators to manage bus routes. |
| `Admin/Schedules/` | Allows administrators to manage trip schedules. |
| `Admin/Bookings/` | Allows administrators to view bookings and booking details. |
| `Admin/Reports/` | Provides booking and sales reports. |
| `Admin/Verify/` | Allows administrators to verify tickets using their ticket codes. |

### 8.4 Application and Business Logic Layer

This layer is responsible for processing the main operations of the application.

It receives requests from the presentation layer, applies the required business rules, and communicates with the data access layer when information needs to be retrieved or saved.

The main business logic is organised inside the `Services` folder.

#### A. Booking Service

Files:
- `Services/IBookingService.cs`
- `Services/BookingService.cs`

The `BookingService` is responsible for handling the main booking operations.

Its responsibilities include:

- Retrieving seat maps for selected trips.
- Checking which seats are available, already sold, or temporarily held.
- Temporarily reserving selected seats for passengers.
- Releasing seat reservations when necessary.
- Processing checkout requests.
- Creating and managing booking records.
- Cancelling eligible bookings.

The service also checks seat availability before allowing a reservation. This helps prevent different passengers from booking seats that are already sold or held by another passenger.

#### B. Payment Service

Files:
- `Services/IPaymentGateway.cs`
- `Services/FakePaymentGateway.cs`

The payment service handles payment processing through the `IPaymentGateway` interface.

The current implementation uses `FakePaymentGateway`, which simulates payment transactions for demonstration purposes.

It can simulate a successful payment or a failed payment when failure is requested during checkout.

**Note:** The current implementation is a simulated payment gateway. It is not connected to a real bank, Mobile Money provider, or external payment processor.

#### C. Ticket Generation Service

Files:
- `Services/ITicketCodeGenerator.cs`
- `Services/TicketCodeGenerator.cs`
- `Services/IPdfTicketService.cs`
- `Services/PdfTicketService.cs`

These services handle ticket identification and PDF ticket generation.

Their responsibilities include:

- Generating unique ticket codes.
- Creating electronic tickets after successful booking operations.
- Generating downloadable PDF tickets.
- Displaying important ticket information, such as booking code, route, departure time, bus details, passenger names, and seat numbers.

The system uses the QuestPDF library to generate PDF tickets.

#### D. Seat Hold Cleanup Service

File:
- `Services/SeatHoldCleanupHostedService.cs`

This is a background service that periodically checks the database for expired seat reservations.

When a passenger selects seats, the system temporarily holds those seats for 10 minutes while the passenger completes checkout.

If the reservation expires without being completed, the cleanup service removes the expired seat holds and updates the related pending booking status.

This helps make seats available again for other passengers.

### 8.5 Data Access Layer

The data access layer is responsible for communicating with the SQL Server database.

The project uses **Entity Framework Core (EF Core)** as its Object-Relational Mapper (ORM).

EF Core allows the application to interact with database tables using C# classes and objects instead of writing SQL queries for every operation.

The main database configuration is located in:

`Data/ApplicationDbContext.cs`

The `ApplicationDbContext` class inherits from `IdentityDbContext<ApplicationUser>`, which allows the application to manage both its own database entities and ASP.NET Core Identity user information.

The database context contains the following DbSet properties:

| DbSet | Purpose |
|---|---|
| `Routes` | Stores bus routes, including origin and destination. |
| `Buses` | Stores bus information, such as model and registration number. |
| `Seats` | Stores the seats belonging to each bus. |
| `Schedules` | Stores trip schedules, departure times, arrival times, and prices. |
| `Bookings` | Stores passenger booking records. |
| `Tickets` | Stores generated ticket records and unique ticket codes. |
| `Payments` | Stores payment transaction records and their statuses. |
| `SeatHolds` | Stores temporary seat reservations. |

ASP.NET Core Identity also manages its own tables for user accounts, roles, claims, and other authentication information.

#### Database Relationships

The main database entities are connected through primary keys and foreign keys.

- A bus can have multiple seats.
- A bus can be assigned to multiple schedules.
- A route can have multiple schedules.
- A schedule can have multiple bookings.
- A passenger can have multiple bookings.
- A booking can contain multiple tickets.
- A booking can have multiple payment records.
- A schedule can have multiple seat holds.
- A seat can be associated with tickets for different schedules.

The system also uses database constraints to protect important booking information.

For example, a unique database index on `ScheduleId` and `SeatId` in the `Ticket` table prevents the same seat from being sold twice for the same trip. Another unique index prevents duplicate ticket codes.

### 8.6 Models and ViewModels

The project contains two important types of models.

#### A. Entity Models

Located in: `Models/Entities/`

Entity models represent the actual information stored in the database.

| Model | Description |
|---|---|
| `ApplicationUser.cs` | Represents application users and extends ASP.NET Core Identity's `IdentityUser`. |
| `BusRoute.cs` | Represents routes, including origin, destination, and distance. |
| `Bus.cs` | Represents buses and their details. |
| `Seat.cs` | Represents individual seats belonging to buses. |
| `Schedule.cs` | Represents scheduled trips and their travel information. |
| `Booking.cs` | Represents passenger booking records. |
| `Ticket.cs` | Represents individual passenger tickets. |
| `Payment.cs` | Represents payment records. |
| `SeatHold.cs` | Represents temporary reservations of seats. |
| `Enums.cs` | Defines predefined values used for statuses and payment methods. |

#### B. ViewModels

Located in: `Models/ViewModels/`

ViewModels are used to transfer and organise information that the web pages need to display.

Unlike entity models, ViewModels are not necessarily direct representations of database tables.

Examples include:

- `TripViewModels.cs`: Contains models used to display trip search results and seat selection information.
- `AdminReportRowViewModel.cs`: Organises information displayed in administrator reports.

### 8.7 Authentication and Authorization

The system uses **ASP.NET Core Identity** to manage user authentication and authorization.

Authentication determines who is accessing the application, while authorization determines what that user is allowed to access.

The system has two main roles:

- **Passenger:** Can search for trips, select seats, make bookings, view booking history, and access tickets.
- **Admin:** Can manage buses, routes, schedules, bookings, reports, and ticket verification.

The `ApplicationUser` class extends `IdentityUser` to include additional information such as the user's full name and phone number.

The system uses the following Identity components:

- `UserManager`: Manages user accounts, registration, and roles.
- `SignInManager`: Handles user sign-in and sign-out.
- `RoleManager`: Manages application roles.
- Authentication cookies: Help the application recognise users after successful login.

The application also uses authorization policies to protect administrator pages. The `AdminOnly` policy requires users to have the Admin role, while the Booking folder requires authentication.

### 8.8 Database Migrations and Initial Data

The project uses Entity Framework Core migrations to manage database structure changes.

The `Migrations` folder contains migration files that describe changes made to the database schema.

The `Data/SeedData.cs` file is responsible for initializing the database with essential starting information.

It performs operations such as:

- Applying pending database migrations.
- Creating the Admin and Passenger roles if they do not already exist.
- Creating an initial administrator account if one does not exist.
- Adding sample routes, buses, seats, and schedules when the database has no routes.

This allows the application to start with the required basic data.

### 8.9 How the Main System Components Work Together

The following describes the general process of booking a bus ticket.

1. **User Access:** A passenger registers or logs into the application using the account pages.
2. **Trip Search:** The passenger enters the origin, destination, and travel date. The `Search` page retrieves matching schedules from the database.
3. **Trip Selection:** The passenger selects a trip and opens the seat selection page.
4. **Seat Availability:** The `BookingService` retrieves the bus seats and checks which seats are sold, temporarily held, or available.
5. **Seat Reservation:** When the passenger selects seats, the system creates temporary seat holds that expire after 10 minutes.
6. **Checkout:** The passenger proceeds to checkout, provides passenger names, and selects a payment method.
7. **Payment Processing:** The `FakePaymentGateway` simulates the payment result.
8. **Booking Completion:** When checkout succeeds, the application completes the booking process and creates ticket records with unique ticket codes.
9. **Ticket Generation:** The `PdfTicketService` generates a downloadable PDF ticket.
10. **Ticket Verification:** An administrator can enter a ticket code to retrieve and verify the corresponding ticket information.

### 8.10 Summary

The Online Bus Ticket Booking System uses ASP.NET Core Razor Pages for its user interface, C# services for business operations, Entity Framework Core for database communication, and SQL Server for persistent data storage.

ASP.NET Core Identity provides user authentication and role-based authorization, while the booking services manage seat reservations, checkout, and ticket generation.

The separation of these responsibilities makes the system easier to maintain, troubleshoot, and extend with additional features in the future.
