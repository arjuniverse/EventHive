# 🎟️ EventHive

EventHive is a Spring Boot based campus event management system that allows students to discover and register for college events while enabling organizers to manage event details efficiently.

The platform simplifies event coordination within a campus by providing a centralized system for event creation, registration, and management.

---

## ✨ Features

### Student
- View upcoming campus events
- Register for events
- Track registered events

### Organizer / Admin
- Create new events
- Update event details
- Delete events
- View event registrations

---

## 🛠 Tech Stack

### Backend
- Spring Boot
- Spring Web
- Spring Data JPA
- Spring Security

### Database
- MySQL

### Tools
- Maven
- Postman

---

## 📁 Project Structure

```bash
EventHive/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/eventhive/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── model/
│   │   │       ├── config/
│   │   │       └── EventHiveApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   └── test/
├── pom.xml
└── README.md
```

---

## 🗄️ Database Modules

### Users
- User ID
- Name
- Email
- Password
- Role (Student/Admin)

### Events
- Event ID
- Event Name
- Description
- Date & Time
- Venue
- Category
- Organizer

### Registrations
- Registration ID
- Student ID
- Event ID
- Registration Date

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/your-username/EventHive.git
```

### Navigate to Project Directory

```bash
cd EventHive
```

### Configure Database

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/eventhive
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Install Dependencies

```bash
mvn clean install
```

### Run the Application

```bash
mvn spring-boot:run
```

The application will start on:

```bash
http://localhost:8080
```

---

## 🔒 Security Features

- Spring Security Authentication
- Role-Based Authorization
- Protected API Endpoints
- Password Encryption
- Secure User Sessions

---

## 📊 Future Enhancements

- QR Code Event Check-In
- Digital Certificates
- Event Notifications
- Email Confirmation System
- Attendance Tracking
- Event Analytics Dashboard
- Mobile Application Support
- AI-Based Event Recommendations

---

## 🎯 Project Objectives

- Simplify event management within educational institutions
- Provide a centralized event registration platform
- Improve student participation and engagement
- Reduce manual event coordination efforts
- Enable organizers to efficiently manage registrations

---

## 🧪 API Testing

Use Postman to test APIs such as:

### Student APIs
- GET /events
- POST /register/{eventId}
- GET /my-events

### Admin APIs
- POST /events
- PUT /events/{id}
- DELETE /events/{id}
- GET /registrations

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to your branch
5. Create a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 💡 Project Vision

EventHive aims to become a complete campus event ecosystem where students can easily discover opportunities, register for events, and stay informed while organizers manage events efficiently through a secure and scalable platform.

---

## 🎟️ Tagline

**"Connecting Students Through Events."**
