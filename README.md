# Flight Management System

A monorepo for the Flight Management System, containing microservices for booking, flights, notifications, and an API gateway.

## Structure

- **apps/**: Frontend applications (currently empty).
- **packages/**: Shared packages (currently empty).
- **services/**: Backend microservices.
  - `flight-api-gateway`: API Gateway using Express and HTTP Proxy.
  - `flight-booking-service`: Handles flight bookings.
  - `flight-notification-service`: Sends notifications (email, etc.).
  - `flights-service`: Manages flight data.

## Getting Started

1.  **Install Dependencies**:
    ```bash
    pnpm install
    ```

2.  **Run Development**:
    ```bash
    pnpm dev
    ```

## Technologies

- **Node.js**
- **Express**
- **Sequelize** (MySQL)
- **RabbitMQ** (`amqplib`)
- **TurboRepo** (Build system)
