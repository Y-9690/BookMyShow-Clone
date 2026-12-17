# BookMyShow Clone

A full-stack movie ticket booking web application built with **Java**, **Spring Boot**, **Spring Data JPA**, **MySQL**, and a responsive frontend using **HTML**, **CSS**, and **JavaScript**.

## Tech Stack
* **Backend:** Java, Spring Boot (Spring Web, Spring Data JPA)
* **Frontend:** HTML5, CSS3, JavaScript
* **Database:** MySQL (`BookMyShow`)
* **Build Tool:** Maven

## Project Structure

```text
BookMyShow
├── src/main/java/com/cfs/BookMyShow
│   ├── config          # CORS & application configurations (CorsConfig)
│   ├── controller      # REST controllers (Booking, City, Movie, Screen, Seat, Show, Theater, User)
│   ├── dto             # Request/Response DTOs (BookingRequest, LoginRequest, etc.)
│   ├── entity          # JPA entities (Booking, City, Movie, Screen, Seat, Show, Theater, User)
│   ├── enums           # Application enums
│   ├── exception       # Custom exception handling
│   ├── repository      # Spring Data JPA repositories
│   ├── service         # Business logic services
│   └── BookMyShowApplication.java
├── src/main/resources
│   └── application.properties
├── UI                  # Frontend application
│   ├── css             # Stylesheets
│   ├── js              # Client-side JavaScript & API integration
│   ├── pages           # Application HTML pages
│   └── index.html      # Landing page
└── pom.xml
```

## Key Features
* **User Authentication:** Register and login functionality (`UserController`, `LoginRequest`).
* **City, Theater & Screen Management:** Browse movies by city, theater, and screen.
* **Movie & Show Scheduling:** Manage movie listings and show timings (`MovieController`, `ShowController`).
* **Interactive Seat Selection & Booking:** View seat availability for specific shows and book tickets (`SeatController`, `BookingController`).
* **CORS Enabled:** Configured via `CorsConfig` for seamless communication between the `UI` frontend and Spring Boot backend.

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd BookMyShow-Clone
   ```

2. **Configure MySQL Credentials**
   Open `src/main/resources/application.properties` and replace `YOUR_MYSQL_PASSWORD` with your local MySQL password (the database `BookMyShow` will be created automatically):
   ```properties
   spring.application.name=BookMyShow

   spring.datasource.url=jdbc:mysql://localhost:3306/BookMyShow?createDatabaseIfNotExist=true
   spring.datasource.username=root
   spring.datasource.password=YOUR_MYSQL_PASSWORD

   spring.jpa.hibernate.ddl-auto=update
   spring.jpa.show-sql=true

   server.port=8080
   ```

3. **Run the Backend**
   Run `BookMyShowApplication.java` from IntelliJ IDEA or execute:
   ```bash
   ./mvnw spring-boot:run
   ```
   The backend server will start on `http://localhost:8080`.

4. **Launch the Frontend**
   Open `UI/index.html` in your browser (or via Live Server) to interact with the application.
