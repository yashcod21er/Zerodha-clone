# 📈 Zerodha Clone — Full-Stack Stock Broking & Kite Trading Platform

[![GitHub Repo](https://img.shields.io/badge/GitHub-Zerodha--clone-181717?style=for-the-badge&logo=github)](https://github.com/yashcod21er/Zerodha-clone)
[![React](https://img.shields.io/badge/React-18%20%7C%2019-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Node.js-20+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express-5.x-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Socket.io](https://img.shields.io/badge/Socket.io-Real--Time-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
[![Twelve Data](https://img.shields.io/badge/Twelve%20Data-Market%20API-FF6600?style=for-the-badge&logo=chartdotjs&logoColor=white)](https://twelvedata.com/)
[![Render](https://img.shields.io/badge/Deploy-Render%20Blueprint-46E3B7?style=for-the-badge&logo=render&logoColor=black)](https://render.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

An enterprise-grade, full-stack clone of **Zerodha** (India's premier discount stock broker) and its flagship **Kite Trading Platform**. Engineered as a modern 3-tier micro-monorepo featuring real-time market data streaming via Twelve Data & WebSockets, JWT authentication with HTTP-only cookies, automated portfolio & holdings inventory management, and an ultra-responsive desktop & mobile trading interface.

---

## 📑 Table of Contents

- [Overview & Architecture](#-overview--architecture)
- [Key Features](#-key-features)
  - [1. Zerodha Marketing & Landing Portal (`/frontend`)](#1-zerodha-marketing--landing-portal-frontend)
  - [2. Kite Trading Platform (`/dashboard`)](#2-kite-trading-platform-dashboard)
  - [3. High-Performance Real-Time Engine (`/backend`)](#3-high-performance-real-time-engine-backend)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [System Architecture Diagram](#-system-architecture-diagram)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Cloning the Repository](#cloning-the-repository)
  - [1. Backend Setup](#1-backend-setup)
  - [2. Zerodha Landing Portal Setup](#2-zerodha-landing-portal-setup)
  - [3. Kite Trading Dashboard Setup](#3-kite-trading-dashboard-setup)
- [Environment Configuration](#-environment-configuration)
- [REST & WebSocket API Reference](#-rest--websocket-api-reference)
  - [Authentication Endpoints (`/auth`)](#authentication-endpoints-auth)
  - [Real-Time Market Endpoints (`/market`)](#real-time-market-endpoints-market)
  - [Trading & Portfolio Endpoints](#trading--portfolio-endpoints)
  - [WebSocket Events (`Socket.IO`)](#websocket-events-socketio)
- [Order Execution & Inventory Engine Rules](#-order-execution--inventory-engine-rules)
- [Automated Testing Suite](#-automated-testing-suite)
- [Production Deployment (Render Blueprint)](#-production-deployment-render-blueprint)
- [Mobile-First Responsiveness](#-mobile-first-responsiveness)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🏛 Overview & Architecture

The application is structured as three cohesive services:
1. **Frontend (Zerodha Web)**: Public-facing marketing website with educational resources, brokerage calculator, support tickets, product showcase, and onboarding.
2. **Dashboard (Kite Web)**: Trading terminal featuring real-time index tickers (NIFTY 50, SENSEX), interactive watchlist, live order execution modal, holdings visualizer with Chart.js, position tracking, and fund management.
3. **Backend API**: Secure REST API & Socket.IO server connecting to MongoDB Atlas and Twelve Data live financial feeds.

```
                    ┌─────────────────────────────────────────┐
                    │            Client Browsers              │
                    │   (Desktop / Tablet / Mobile Viewport)  │
                    └────────────────────┬────────────────────┘
                                         │
                 ┌───────────────────────┴───────────────────────┐
                 ▼                                               ▼
   ┌───────────────────────────┐                   ┌───────────────────────────┐
   │    Zerodha Landing SPA    │                   │   Kite Trading Terminal   │
   │      (Port: 3000)         │                   │       (Port: 3001)        │
   │  React 19 / Bootstrap 5   │                   │   React 18 / Material UI  │
   └─────────────┬─────────────┘                   └─────────────┬─────────────┘
                 │                                               │
                 │              HTTP / REST Requests             │
                 └───────────────────────┬───────────────────────┘
                                         │
                                         ▼
                    ┌─────────────────────────────────────────┐
                    │      Node.js / Express 5 API Server     │
                    │               (Port: 3002)              │
                    │  • Helmet & CORS Security               │
                    │  • JWT & Cookie Auth Engine             │
                    │  • Order Execution & Holdings Engine    │
                    │  • Socket.IO WebSocket Server           │
                    └────────────┬───────────────────┬────────┘
                                 │                   │
                     WebSocket   │                   │  Mongoose ODM
                     Updates     ▼                   ▼
                  ┌────────────────────┐   ┌────────────────────┐
                  │  Twelve Data API   │   │   MongoDB Atlas    │
                  │  (Market Feeds)    │   │ (Cloud Database)   │
                  └────────────────────┘   └────────────────────┘
```

---

## ✨ Key Features

### 1. Zerodha Marketing & Landing Portal (`/frontend`)
- **Pixel-Perfect UI**: Built to mirror the official Zerodha interface with crisp typography, official brand vector icons, and minimalist design.
- **Dynamic Navigation Bar**: Responsive navigation with desktop menu, mobile sliding drawer, and authentication awareness.
- **Explore Ecosystem**:
  - **About Page**: Company story, mission, philosophy, and executive leadership profiles.
  - **Products Suite**: Showcases Kite, Console, Coin, Kite Connect API, and Varsity Mobile.
  - **Pricing Calculator**: Transparent Indian market brokerage charges (Free Equity Delivery, ₹20 or 0.03% for Intraday & F&O).
  - **Support Portal**: Help desk categories, searchable knowledge base, and ticket creation.
  - **Varsity Education**: Deep links to financial literacy modules.
- **Secure Authentication Flow**: Custom-designed signup and login interfaces with field validation, password hashing, and seamless token transmission.

### 2. Kite Trading Platform (`/dashboard`)
- **Live Indices TopBar**: Persistent header showing real-time market indices (**NIFTY 50** & **SENSEX**) with daily point movement and percentage change indicators.
- **Interactive Multi-Asset Watchlist**:
  - Live Twelve Data price feeds with visual gain/loss color indicators (green/red).
  - Quick action hover toolbar: **Buy (B)**, **Sell (S)**, **Market Depth**, **Chart Analytics**, and **Delete**.
  - Dynamic stock filtering & instant search.
  - Page-by-page index switcher (Pages 1 to 5) accommodating institutional-grade watchlists.
- **Kite Order Execution Window (`BuyActionWindow`)**:
  - Toggle seamlessly between **BUY** and **SELL** modes with instant color-coded state transitions (Zerodha Blue for Buy, Tangerine Orange for Sell).
  - Product selection: **CNC** (Cash & Carry for Long-term Delivery) or **MIS** (Margin Intraday Square-off).
  - Order types: **MARKET** (executes at Current Market Price) or **LIMIT** (custom execution price).
  - Real-time margin calculator: computes Required Margin vs. Available Funds dynamically as quantity or price changes.
- **Holdings & Portfolio Analytics**:
  - Comprehensive portfolio table displaying Instrument, Quantity, Average Buy Price, Last Traded Price (LTP), Current Value, P&L, and Net % Change.
  - Live summary stats: Total Investment, Current Valuation, Overall P&L with % return.
  - **Interactive Chart.js Doughnut Chart**: Visual asset allocation breakdown across stocks in portfolio.
- **Positions Tracker**: Real-time intraday positions monitoring with day-wise profit and loss tracking.
- **Orders History**: Chronological log of placed and executed market and limit orders.
- **Funds Management**: Detailed breakdown of Equity & Commodity margins, opening balance, cash balance, collateral margin, and instant deposit/withdrawal simulation.
- **Mobile Kite Experience**: Dedicated bottom navigation bar, touch-friendly sheet overlays, and swipe-optimized watchlist actions.

### 3. High-Performance Real-Time Engine (`/backend`)
- **Twelve Data Integration**: Direct REST & streaming integration providing real-time financial market data for Indian and global equities.
- **Intelligent Fallback Architecture**: Fallback mechanism providing resilient market quotes even when third-party rate limits are reached.
- **WebSocket Streaming via Socket.IO**: Live bidirectional channel broadcasting index updates every 30 seconds to connected clients.
- **Robust Order Validation Engine**:
  - **Buy Logic**: Automatically checks existing holdings. If owned, updates volume-weighted average price (VWAP) and increments quantity; otherwise, instantiates a new holding.
  - **Sell Protection**: Validates user holdings prior to execution. Rejects sell orders if the stock is not owned or if the order quantity exceeds held shares, preventing illegal short-selling.
- **Security & Hardening**:
  - Standardized **Helmet.js** HTTP security headers.
  - **CORS** middleware supporting configurable origins, development localhost ports, and wildcard `.onrender.com` deployments.
  - Rate limiting via **express-rate-limit** to prevent DDoS and brute-force attacks on authentication routes.
  - Password hashing with salt rounds via **bcryptjs**.
  - Stateless authentication tokens via **jsonwebtoken (JWT)** with HTTP-only cookies and Authorization Bearer header support.

---

## 🛠 Tech Stack

| Domain | Technologies & Libraries |
| :--- | :--- |
| **Frontend (Landing)** | React 19, React Router v7, Bootstrap 5, Axios, FontAwesome, Web Vitals |
| **Dashboard (Kite)** | React 18, React Router v6, Material-UI (MUI v5), Emotion, Chart.js, React-Chartjs-2, Axios |
| **Backend API** | Node.js (v20+), Express 5, Socket.IO 4.8, Mongoose 9, MongoDB Driver 7, Dotenv |
| **Market Data** | Twelve Data Financial API, Custom In-Memory Caching & Auto-Refresh |
| **Security & Auth** | JSON Web Tokens (JWT), BcryptJS, Helmet, Cookie-Parser, Express-Rate-Limit, Passport.js |
| **Testing** | Jest, Supertest, React Testing Library, DOM Testing Library |
| **DevOps & Cloud** | Render Infrastructure as Code (`render.yaml`), Git, npm workspaces |

---

## 📂 Repository Structure

```text
Zerodha-clone/
├── backend/                         # Express 5 REST & Socket.IO server
│   ├── controllers/
│   │   └── authController.js        # Signup, login, profile, verification logic
│   ├── middleware/                  # JWT auth verification middleware
│   ├── model/
│   │   ├── HoldingsModel.js         # Mongoose schema for user stock holdings
│   │   ├── OrdersModel.js           # Mongoose schema for executed orders
│   │   ├── PositionsModel.js        # Mongoose schema for open market positions
│   │   └── UserModel.js             # Mongoose schema for registered traders
│   ├── routes/
│   │   ├── authRoutes.js            # Authentication routes (/auth/*)
│   │   └── marketRoutes.js          # Twelve Data real-time market endpoints
│   ├── schemas/                     # Raw Mongoose Schema definitions
│   ├── services/
│   │   └── marketService.js         # Twelve Data API client & cache layer
│   ├── tests/                       # Jest test suites
│   │   ├── auth.test.js             # Auth flow & token integration tests
│   │   └── market.test.js           # Market quote & indices tests
│   ├── .env                         # Backend environment variables
│   ├── index.js                     # Server entry point, DB connection, sockets
│   └── package.json
│
├── frontend/                        # Zerodha marketing & educational SPA
│   ├── public/                      # Static assets, favicon, index.html
│   └── src/
│       ├── context/
│       │   └── AuthContext.js       # Centralized authentication & user state
│       ├── landing page/
│       │   ├── about/               # About Zerodha, leadership team
│       │   ├── home_page/           # Hero, awards, stats, pricing teasers
│       │   ├── login/               # Portal login with credentials & redirect
│       │   ├── pricing/             # Brokerage structure & charge tables
│       │   ├── products/            # Kite, Coin, Console, Varsity product showcase
│       │   ├── signup/              # New trader account onboarding
│       │   ├── support/             # Help portal, ticket creation
│       │   ├── Footer.js            # Regulatory disclosures, links
│       │   └── Navbar.js            # Responsive header with mobile drawer
│       ├── tests/                   # React Testing Library unit tests
│       ├── App.js                   # Application route definitions
│       └── index.js
│
├── dashboard/                       # Kite trading terminal SPA
│   ├── public/                      # Static assets, logo
│   └── src/
│       ├── components/
│       │   ├── BuyActionWindow.js   # Interactive Buy/Sell order placement modal
│       │   ├── BuyActionWindow.css  # Zerodha blue/orange order window styling
│       │   ├── Dashboard.js         # Main workspace layout wrapper
│       │   ├── DoughnoutChart.js    # Portfolio allocation visualization
│       │   ├── Funds.js             # Margin & collateral management
│       │   ├── GeneralContext.js    # Context for modal states & active stock
│       │   ├── Holdings.js          # Holdings table, P&L calculations, chart
│       │   ├── Home.js              # Kite home wrapper
│       │   ├── KiteLogin.js         # Kite standalone authentication screen
│       │   ├── Menu.js              # Navigation menu & responsive mobile drawer
│       │   ├── Orders.js            # Executed orders view
│       │   ├── Positions.js         # Day's positions & intraday P&L
│       │   ├── Summary.js           # Account overview & balance widget
│       │   ├── TopBar.js            # Live NIFTY & SENSEX market ticker
│       │   ├── VerticalGraph.js     # Bar chart representation
│       │   └── WatchList.js         # Multi-stock watchlist with actions & search
│       ├── config/
│       │   └── api.js               # Dynamic API & frontend base URL resolver
│       ├── data/
│       │   └── data.js              # Default watchlist and holdings dataset
│       ├── index.css                # Kite design system & mobile responsiveness
│       ├── tests/                   # Component test suites (TopBar, WatchList)
│       └── index.js
│
├── render.yaml                      # Render Infrastructure as Code (Blueprint)
├── .gitignore                       # Git exclusions for dependencies & secrets
└── README.md                        # Documentation
```

---

## 📐 System Architecture Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Trader as Trader (Browser)
    participant Kite as Kite Dashboard (Port 3001)
    participant API as Express API (Port 3002)
    participant TwelveData as Twelve Data API
    participant Mongo as MongoDB Atlas

    Note over Trader,Kite: 1. Live Market Streaming
    API->>TwelveData: Query Real-Time Indices (NIFTY / SENSEX)
    TwelveData-->>API: Live Pricing & Changes
    API-->>Kite: Socket.IO ("indicesUpdate")
    Kite-->>Trader: Re-renders TopBar with Live Indicators

    Note over Trader,Kite: 2. Placing an Order
    Trader->>Kite: Clicks "BUY" or "SELL" on Stock
    Kite->>Kite: Opens BuyActionWindow Modal
    Trader->>Kite: Configures Quantity, Price (CNC/MIS, Market/Limit)
    Trader->>Kite: Submits Order
    Kite->>API: POST /newOrder { name, qty, price, mode, product, orderType }
    
    alt Mode == "SELL"
        API->>Mongo: HoldingsModel.findOne({ name })
        alt Insufficient Quantity or Not Owned
            API-->>Kite: 400 Bad Request: "Cannot sell: Insufficient quantity"
            Kite-->>Trader: Shows Error Toast Alert
        else Sufficient Quantity
            API->>Mongo: Decrement Quantity or Remove Holding
            API->>Mongo: OrdersModel.create(orderPayload)
            API-->>Kite: 201 Created: Order Confirmed
        end
    else Mode == "BUY"
        API->>Mongo: Update existing Holding (VWAP) or Insert new Holding
        API->>Mongo: OrdersModel.create(orderPayload)
        API-->>Kite: 201 Created: Order Confirmed
    end

    Kite->>API: GET /allHoldings
    API-->>Kite: Updated Holdings List
    Kite-->>Trader: Real-Time UI & Doughnut Chart Update
```

---

## 🚀 Getting Started

### Prerequisites

Ensure you have the following installed on your local machine:
- **Node.js**: v18.0.0 or higher (v20+ recommended) — [Download Node.js](https://nodejs.org/)
- **npm**: v9.0.0 or higher
- **MongoDB**: A free MongoDB Atlas cluster connection string or a local MongoDB instance (`mongodb://localhost:27017`)
- **Twelve Data API Key** (Optional for live market feeds, fallback data provided): [Get Free Key](https://twelvedata.com/)
- **Git**: Installed and configured on your machine

### Cloning the Repository

```bash
git clone https://github.com/yashcod21er/Zerodha-clone.git
cd Zerodha-clone
```

---

### 1. Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create a `.env` file in the `backend/` folder (or copy from the environment section below):
   ```env
   PORT=3002
   MONGODB_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   JWT_EXPIRES_IN=7d
   TWELVE_DATA_API_KEY=your_twelve_data_api_key
   ```
4. Start the backend development server:
   ```bash
   npm run dev
   # Server will start on http://localhost:3002
   ```

---

### 2. Zerodha Landing Portal Setup

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. (Optional) Create a `.env` file:
   ```env
   REACT_APP_API_URL=http://localhost:3002
   REACT_APP_KITE_URL=http://localhost:3001
   PORT=3000
   ```
4. Start the React development server:
   ```bash
   npm start
   # Portal runs on http://localhost:3000
   ```

---

### 3. Kite Trading Dashboard Setup

1. Open a third terminal and navigate to the dashboard directory:
   ```bash
   cd dashboard
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. (Optional) Create a `.env` file:
   ```env
   REACT_APP_API_URL=http://localhost:3002
   REACT_APP_ZERODHA_URL=http://localhost:3000
   PORT=3001
   ```
4. Start the Kite development server:
   ```bash
   npm start
   # Kite runs on http://localhost:3001
   ```

---

## 🔐 Environment Configuration

### Backend (`backend/.env`)

| Variable | Description | Example / Default |
| :--- | :--- | :--- |
| `PORT` | Port for the Express REST and Socket.io server | `3002` |
| `MONGODB_URI` | MongoDB Atlas cluster connection string | `mongodb+srv://<user>:<password>@cluster.mongodb.net/zerodha` |
| `JWT_SECRET` | Secret key used for signing JSON Web Tokens | `your_super_secret_jwt_key_2026` |
| `JWT_EXPIRES_IN` | Validity duration of signed JWTs | `7d` |
| `TWELVE_DATA_API_KEY` | API key for fetching real-time market data | `e6b42bda40574495b4d930ed890c2077` |
| `FRONTEND_URL` | Allowed origin URL for Zerodha Landing | `http://localhost:3000` |
| `KITE_URL` | Allowed origin URL for Kite Dashboard | `http://localhost:3001` |

### Frontend (`frontend/.env`)

| Variable | Description | Default |
| :--- | :--- | :--- |
| `REACT_APP_API_URL` | Base endpoint of the backend API service | `http://localhost:3002` |
| `REACT_APP_KITE_URL` | Target URL to redirect authenticated users to Kite | `http://localhost:3001` |
| `PORT` | Local development port | `3000` |

### Dashboard (`dashboard/.env`)

| Variable | Description | Default |
| :--- | :--- | :--- |
| `REACT_APP_API_URL` | Base endpoint of the backend API service | `http://localhost:3002` |
| `REACT_APP_ZERODHA_URL` | Target URL to redirect back to Zerodha marketing portal | `http://localhost:3000` |
| `PORT` | Local development port | `3001` |

---

## 📡 REST & WebSocket API Reference

### Authentication Endpoints (`/auth`)

| Method | Endpoint | Description | Auth Required |
| :--- | :--- | :--- | :--- |
| `POST` | `/auth/signup` | Register a new trader with name, email, phone, and password | No |
| `POST` | `/auth/login` | Authenticate with email/phone & password, issue JWT token | No |
| `GET` | `/auth/me` | Fetch authenticated user profile details from token | Yes (Bearer/Cookie) |
| `POST` | `/auth/logout` | Clear session cookie and invalidate client state | Yes |

#### Sample Request: User Signup
```json
POST /auth/signup
Content-Type: application/json

{
  "fullName": "Yash Hogade",
  "phone": "9876543210",
  "email": "yash@example.com",
  "password": "Password123!"
}
```

---

### Real-Time Market Endpoints (`/market`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/market/indices` | Get current market indices (NIFTY 50, SENSEX, NIFTY BANK) |
| `GET` | `/market/quote/:symbol` | Fetch real-time quote for a specific ticker symbol (e.g., `RELIANCE`, `TCS`) |
| `GET` | `/market/history/:symbol` | Retrieve historical intraday time-series data for candlestick charts |
| `POST` | `/market/batch` | Batch fetch current prices for multiple stock symbols in watchlist |

#### Sample Response: Indices Data
```json
{
  "nifty50": {
    "name": "NIFTY 50",
    "value": "22,419.55",
    "change": "+142.30",
    "percentChange": "+0.64%",
    "isPositive": true
  },
  "sensex": {
    "name": "SENSEX",
    "value": "73,876.80",
    "change": "+450.15",
    "percentChange": "+0.61%",
    "isPositive": true
  }
}
```

---

### Trading & Portfolio Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/allHoldings` | Retrieve all current stock holdings and calculated P&L for user |
| `GET` | `/allPositions` | Retrieve all open intraday and F&O positions |
| `POST` | `/newOrder` | Place and execute a new BUY or SELL order |

#### Sample Request: Executing an Order
```json
POST /newOrder
Content-Type: application/json

{
  "name": "INFY",
  "qty": 5,
  "price": 1550.00,
  "mode": "BUY",
  "product": "CNC",
  "orderType": "LIMIT",
  "userid": "user_id_here"
}
```

---

### WebSocket Events (`Socket.IO`)

- **Connection**: `io.connect("http://localhost:3002")`
- **Emitted Event**: `indicesUpdate`
  - Broadcasts updated index values every 30 seconds to synchronize client-side TopBars across all connected sessions in real time.

---

## 💼 Order Execution & Inventory Engine Rules

The backend features an automated holding and order inventory manager:

```
[ Incoming Order ]
        │
   Mode == BUY?
   ├── YES ──► Check if stock exists in Holdings
   │            ├── Exists: Recalculate Volume-Weighted Average Price (VWAP):
   │            │           newAvg = ((oldAvg * oldQty) + (orderPrice * orderQty)) / (oldQty + orderQty)
   │            │           Increment total quantity.
   │            └── New:    Insert new record into Holdings collection.
   │
   └── NO (SELL) ──► Query user's current holdings
                ├── Holding not found OR availableQty < orderQty:
                │   └── REJECT: Returns HTTP 400 Bad Request with descriptive message.
                └── Sufficient quantity:
                    ├── If remaining quantity == 0: Delete holding document.
                    └── If remaining quantity > 0: Decrement quantity in database.
```

---

## 🧪 Automated Testing Suite

Comprehensive unit and integration test suites are written with **Jest**, **Supertest**, and **React Testing Library**.

### Run Backend Tests
Tests JWT creation, authentication endpoints, market endpoints, and validation:
```bash
cd backend
npm test
```

### Run Frontend Tests
Tests navigation components, authentication context, login, and registration workflows:
```bash
cd frontend
npm test -- --watchAll=false
```

### Run Dashboard Tests
Tests WatchList rendering, interactive search, indices TopBar, and order action buttons:
```bash
cd dashboard
npm test -- --watchAll=false
```

---

## ☁️ Production Deployment (Render Blueprint)

This repository includes a turnkey **Render Infrastructure as Code** specification (`render.yaml`).

### Deploy in 3 Simple Steps:
1. Push your repository to GitHub: [https://github.com/yashcod21er/Zerodha-clone](https://github.com/yashcod21er/Zerodha-clone).
2. Log in to [Render](https://render.com/), navigate to **Blueprints**, and click **New Blueprint Instance**.
3. Select your `Zerodha-clone` repository. Render will automatically parse `render.yaml` and provision:
   - **`zerodha-backend`**: Node.js Web Service on port 10000 with MongoDB, JWT, and Twelve Data environment variables.
   - **`zerodha-frontend`**: Static Site configured with React Router rewrites (`/* -> /index.html`).
   - **`zerodha-kite-dashboard`**: Static Site configured with Kite build artifacts and API bindings.

---

## 📱 Mobile-First Responsiveness

Both the **Zerodha Landing Portal** and the **Kite Trading Platform** are fully optimized for mobile devices:
- **Kite Mobile Bottom Navigation**: Quick switching between Watchlist, Orders, Holdings, Positions, and Funds.
- **Touch-Friendly Watchlist**: Single tap activates quick actions (Buy/Sell) without cumbersome nested menus.
- **Adaptive Modals**: The `BuyActionWindow` transforms smoothly into an authentic bottom sheet modal on smaller screens.
- **Zero Horizontal Overflow**: All tables utilize horizontal scroll containers with frozen column headers.

---

## 🤝 Contributing

Contributions are what make the open-source community an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project ([https://github.com/yashcod21er/Zerodha-clone](https://github.com/yashcod21er/Zerodha-clone))
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'feat: add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<p align="center">
  <b>Built with ❤️ by <a href="https://github.com/yashcod21er">Yash Hogade</a></b><br>
  Star ⭐ this repository if you find it helpful!
</p>
