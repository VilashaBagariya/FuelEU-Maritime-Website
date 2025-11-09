# ⚓ FuelEU Maritime Compliance Manager

A comprehensive full-stack platform for monitoring, managing, and ensuring compliance with **EU maritime greenhouse gas (GHG) regulations**.  
It simplifies **route tracking, emission comparison, banking, and pooling** — helping shipping operators stay compliant and efficient.

---

## 🧭 Overview

The **FuelEU Maritime Compliance Manager** empowers shipping companies to meet the European Union’s decarbonization targets for maritime transport by providing tools for:

- **Route Monitoring:** Record voyages, fuel types, and GHG emissions.  
- **Compliance Analytics:** Compare current performance against regulatory baselines.  
- **Surplus Banking:** Save extra compliance credits for future use.  
- **Pooling Mechanism:** Share credits across multiple vessels.

---

## 🧱 System Architecture

The platform follows the **Hexagonal Architecture (Ports & Adapters)** pattern to promote modularity and maintainability.

### Structure:
- **Core Domain:** Contains pure business logic and domain entities (framework-independent).  
- **Application Layer:** Defines use-case logic orchestrating domain operations.  
- **Adapters Layer:** Exposes APIs (backend) and UI components (frontend).  
- **Infrastructure Layer:** Handles database access, configuration, and integrations.

**Benefits:**
- High testability  
- Ease of maintenance  
- Flexibility to replace frameworks (database/UI) without core changes  

---

## 🧰 Tech Stack

### 🔙 Backend
- **Node.js (TypeScript)**  
- **Express.js** – RESTful API layer  
- **PostgreSQL** – Relational database  
- **Prisma ORM** – Schema modeling and migrations  

### 💻 Frontend
- **React (TypeScript)**  
- **Vite** – Fast bundling and dev server  
- **Tailwind CSS** – Utility-based styling  
- **Recharts** – Visual data analytics  

---

## ⚙️ Getting Started

### Prerequisites
Install:
- Node.js ≥ 18  
- PostgreSQL  
- npm or yarn  

---

### 🗄️ Backend Setup

```bash
# 1. Navigate to backend folder
cd backend

# 2. Install dependencies
npm install

# 3. Create .env file
# Example:
# DATABASE_URL="postgresql://username:password@localhost:5432/fueleu_maritime"
# PORT=3001
# NODE_ENV=development

# 4. Setup database
npx prisma generate
npx prisma migrate dev

# 5. Load seed data
npm run prisma:seed

# 6. Start backend server
npm run dev
# Runs at http://localhost:3001

