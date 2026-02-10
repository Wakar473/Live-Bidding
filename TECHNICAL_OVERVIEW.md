# 👨‍💻 Technical Overview & Interview Prep (For Team Lead)

This document is your "cheat sheet" to explain the project architecture, database design, and key technical decisions to your Team Lead.

---

## 🏗️ 1. Project Architecture

**"How does the system work at a high level?"**

This is a **monorepo-style NestJS application** that handles real-time bidding. It uses:
*   **NestJS**: For the main API backend (REST + WebSocket).
*   **PostgreSQL**: For persistent relational data (Users, Auctions, Bids).
*   **Redis**: For caching and as the message broker for background jobs.
*   **BullMQ**: A queue system on top of Redis to handle scheduled tasks (like ending auctions).
*   **Socket.IO**: For pushing real-time updates (new bids, timer countdowns) to the frontend.
*   **Docker**: Containerizes the API, Worker, Database, and Redis for consistent deployment.

---

## 🗄️ 2. Database Schema (The "Tables" Question)

**"How many tables do you have and how are they related?"**

We have **3 Core Tables**:

### 1. `users`
*   **File Location**: `src/entities/user.entity.ts`
*   **Stores**: Customer information.
*   **Security**: Passwords are **not** stored as plain text. We use **Bcrypt** hashing.
*   **Columns**:
    *   `id` (UUID): Unique ID.
    *   `email`: Unique email address.
    *   `passwordHash`: The securely hashed password.
    *   `balance`: Decimal value (starts at 0.00).
    *   `createdAt`: Time of registration.
*   **Relationships**:
    *   One-to-Many with `AuctionItem` (Created auctions).
    *   One-to-Many with `AuctionItem` (Won auctions).
    *   One-to-Many with `Bid` (Bids placed).

### 2. `auction_items`
*   **File Location**: `src/entities/auction-item.entity.ts`
*   **Stores**: The products being sold.
*   **Columns**:
    *   `id` (UUID)
    *   `title` (String)
    *   `description` (Text)
    *   `startingPrice` (Decimal)
    *   `currentPrice` (Decimal)
    *   `status` (Enum: DRAFT, ACTIVE, SOLD, EXPIRED)
    *   `endsAt` (Timestamp)
    *   `creatorId` (FK -> User)
    *   `winnerId` (FK -> User, nullable)
    *   `createdAt`
    *   `version` (For concurrency usage)

### 3. `bids`
*   **File Location**: `src/entities/bid.entity.ts`
*   **Stores**: Every single bid placed.
*   **Columns**:
    *   `id` (UUID)
    *   `amount` (Decimal)
    *   `bidderId` (FK -> User)
    *   `auctionItemId` (FK -> AuctionItem)
    *   `createdAt`

---

## 🔐 3. Security (Password Handling)

**"How do you store passwords?"**

1.  **Never Plain Text**: We never save the actual password (e.g., "password123").
2.  **Hashing**: We use **Bcrypt** (a standard cryptographic algorithm).
3.  **Salting**: Bcrypt automatically adds a random "salt" to each password before hashing, so two users with the same password will have different hashes.
4.  **Verification**: When a user logs in, we hash their input and compare it to the stored hash. We never decrypt the stored hash (because you can't).

---

## 🐂 4. How BullMQ is Implemented (Background Jobs)

**"How do you schedule tasks?"**

We use **BullMQ** to handle things that need to happen *later*, like closing an auction.

### Step 1: The Producer (Adding Jobs)
*   **File**: `src/modules/jobs/jobs.service.ts`
*   When a user creates an auction, we calculate the `delay` (e.g., Auction ends in 24 hours).
*   We add a job to the **AUCTION_QUEUE** with a `delay` option.
    ```typescript
    await this.auctionQueue.add('settle_auction', { auctionId }, { delay: 1000 * 60 * 60 * 24 });
    ```

### Step 2: The Processor (Executing Jobs)
*   **File**: `src/modules/jobs/processors/auction.processor.ts`
*   This is a separate "Worker" file that listens to the Redis queue.
*   When the delay time is up, Redis pushes the job to this processor.
*   The processor runs the logic:
    1.  Check if auction is still active.
    2.  Find the highest bidder.
    3.  Transfer funds to the seller.
    4.  Update status to `SOLD`.

### Key Benefits:
*   **Reliability**: If the server crashes, the job stays in Redis and runs when the server restarts.
*   **Reschedule**: If Anti-Sniping happens (auction extended), we can remove the old job and add a new one with the new time.

---

## 🧠 5. Key Technical Decisions (The "Why?" Questions)

**Q: "How do you handle two people bidding at the exact same split second?"**
> **A:** We use **Pessimistic Locking** (`SELECT ... FOR UPDATE`) in the database. When a bid comes in, we lock the auction row. This forces other transactions to wait until the first bid is fully processed, ensuring no race conditions (e.g., two people placing a $100 bid at once).

**Q: "How do you close the auction exactly when the time ends?"**
> **A:** We use **BullMQ** (a job queue). When an auction is created, we schedule a "Settlement Job" to run exactly at the `endsAt` time.
> *   If a new bid comes in near the end (Anti-Sniping), we extend the time and **reschedule** this job.
> *   The job runs in a separate "Worker" processor to verify the result and transfer ownership.

**Q: "What is Anti-Sniping?"**
> **A:** If a valid bid is placed in the last **10 seconds**, the auction end time is automatically extended by **30 seconds**. This prevents bots from stealing auctions at the last millisecond and gives humans a fair chance to react.

**Q: "Why are you using Decimal for money?"**
> **A:** Floating point numbers (like `0.1 + 0.2`) are inaccurate in programming. We store money as a `decimal` type in Postgres and use the `decimal.js` library in Node.js to ensure exact 2-decimal precision (e.g., "100.50").

**Q: "How does the frontend get updates?"**
> **A:** We use **WebSockets (Socket.IO)**. The backend emits events like `NEW_BID`, `AUCTION_ENDING_SOON`, and `AUCTION_SOLD`. The frontend listens to these events to update the UI instantly without refreshing the page.

---

## ⚡ 6. Code Structure

**"How is the code organized?"**
We follow a **Modular Architecture**:
*   `src/modules/users`: User profiles, balances.
*   `src/modules/auctions`: Auction creation, listing, details.
*   `src/modules/bids`: Bidding logic.
*   `src/modules/jobs`: Background workers (BullMQ) for timing.
*   `src/modules/websocket`: Real-time gateway.

---

## 🚀 7. Deployment

**"How is it deployed?"**
*   It runs on an **AWS EC2** instance.
*   We use **Docker Compose** to run 4 services:
    1.  `api`: The main NestJS server.
    2.  `worker`: The background job processor.
    3.  `postgres`: The database.
    4.  `redis`: The cache/queue broker.

---

## 📖 8. Beginner-Friendly Definitions

Here is a simplified explanation of the "scary" terms used in this project:

### 1. What is Redis? 🧱
> Think of Redis as a **Shared Memory** or "Clipboard" for your app.
> - **Normal DB (Postgres)** is slow but safe (like writing in a notebook).
> - **Redis** is super fast (like sticky notes on your monitor).
> - **Why we use it**: We use it to store the "Jobs" (like "End Auction #123 at 5:00 PM"). The main API writes the note, and the Worker reads it.

### 2. What is a "Worker"? 👷
> Think of the API as a **Receptionist** and the Worker as a **Back-office Employee**.
> - The API (Receptionist) takes requests from users (like "Place Bid"). It needs to be fast and return immediately.
> - The Worker (Back-office) does the heavy/delayed tasks (like "Wait until 5:00 PM and then close the auction").
> - **Why we separate them**: If the API waited for everything, the website would freeze. This keeps the site fast.

### 3. What are Migrations? 🗺️
> Think of Migrations as **Version Control for your Database**.
> - When you change code, you use Git.
> - When you change the Database structure (add a new table or column), you use Migrations.
> - **Why we use them**: It ensures that if you deploy to a new server, you can just run one command (`migration:run`) and the database will automatically set itself up with all the correct tables.

### 4. What is BullMQ? 🐂
> Think of BullMQ as a **Task Manager** list.
> - It manages the "To-Do List" stored in Redis.
> - It handles things like retrying failed jobs or delaying jobs until a specific time.

### 5. What are WebSockets? 🔌
> Think of HTTP (normal web) as a **Walkie-Talkie** (Over... Over...). You ask for data, server gives it.
> Think of WebSockets as a **Phone Call**. The line is always open. The server can speak to you (push data) without you asking first.
> - **Why we use it**: So when someone else bids, you see it instantly without refreshing the page.
