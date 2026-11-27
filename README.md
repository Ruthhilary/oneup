# OneUp 🚘
### Rethinking how cities move. One ride at a time.

<p align="center">
  <img src="https://github.com/user-attachments/assets/ff3255ef-8a99-4e22-bb6f-a76640b693b9" alt="OneUp platform preview" width="100%" />
</p>

<p align="center">
  <strong>Predictable rides. Better driver earnings. No surge pricing.</strong>
</p>

<p align="center">
  <a href="#-the-idea">The Idea</a> ·
  <a href="#-how-it-works">How It Works</a> ·
  <a href="#-membership-plans">Pricing</a> ·
  <a href="#-technology">Technology</a> ·
  <a href="#-getting-started">Get Started</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Working%20Prototype-blue" alt="Working Prototype" />
  <img src="https://img.shields.io/badge/Runtime-Node.js%2024%2B-green" alt="Node.js 24+" />
  <img src="https://img.shields.io/badge/Database-SQLite-lightgrey" alt="SQLite" />
  <img src="https://img.shields.io/badge/Market-Lagos%2C%20Nigeria-orange" alt="Lagos Nigeria" />
</p>

---

## 🌍 The idea

Getting around a city should not mean unpredictable fares, rising prices during busy periods, or drivers losing a percentage of every journey.

**OneUp is a subscription-based mobility platform designed to make everyday transportation more predictable and driver earnings more sustainable.**

Starting in Lagos, Nigeria, OneUp introduces a different approach to ride-hailing: passengers access monthly ride-distance credits, while drivers operate through a membership model instead of surrendering a commission on every trip.

The goal is simple:

- **For passengers:** predictable monthly transportation costs without surge pricing.
- **For drivers:** 100% of their fares, with a more consistent earning structure.
- **For cities:** a more sustainable mobility model that prioritises efficient vehicles and concentrated operations.

OneUp is being developed with Lagos in mind, with the ambition to expand into other African cities.

## 💡 The problem we're solving

Traditional ride-hailing platforms create challenges on both sides of the journey.

| For passengers | For drivers |
|---|---|
| Surge pricing makes fares unpredictable | Commission reduces earnings |
| Transport costs fluctuate | Fuel costs eat into income |
| Regular journeys become expensive | Earnings depend on trip volume |
| No predictable monthly transport budget | Drivers carry vehicle operating costs |

**OneUp approaches the problem differently.**

Rather than charging a commission on every journey, the platform is built around recurring membership and distance-based ride credits.

## 🚀 How OneUp works

OneUp connects two sides of the platform: riders and independent drivers.

### 01. Riders

1. Create an account and choose a monthly ride-credit plan.
2. Receive a kilometre allowance for the billing period.
3. Book journeys through the platform.
4. Track remaining credits, trips and account activity.
5. Manage or change their plan.

### 02. Drivers

1. Register using their own vehicle.
2. Choose a driver membership based on their driving needs.
3. Complete the vehicle and driver qualification process.
4. Wait for administrative approval.
5. Access jobs and manage trips through the driver dashboard.

### 03. A different driver model

OneUp is designed around a zero-commission approach.

Drivers keep 100% of their fares rather than paying a percentage of every completed journey to the platform.

The model also considers fuel costs, vehicle efficiency and maintenance when calculating driver earnings.

---

## 📱 The platform

OneUp is not just a landing page. The current prototype includes separate experiences for riders, drivers and administrators.

<p align="center">
  <img src="https://github.com/user-attachments/assets/8e6cdfe8-4798-46a9-9a76-9f9dc329be15" alt="OneUp application interface" width="100%" />
</p>

### Rider dashboard

A dedicated dashboard for managing the passenger experience.

- Monthly kilometre credits and usage.
- Account balance and plan information.
- Ride booking and trip progression.
- Trip history.
- Membership management.
- Account settings.

### Driver dashboard

A separate interface built around the driver's daily operations.

- Earnings and performance overview.
- Online availability and job management.
- Trip history.
- Vehicle information.
- Driver qualification status.
- Payout account information.

### Driver verification

<p align="center">
  <img src="https://github.com/user-attachments/assets/6ade0894-2462-4e15-b388-abc6a1a7e805" alt="OneUp driver qualification process" width="100%" />
</p>

Safety and vehicle standards are central to the OneUp model.

Every driver must pass a four-stage qualification process:

| Stage | Requirement |
|---|---|
| 01 | Vehicle must be 2018 or newer |
| 02 | Driving licence and vehicle documentation |
| 03 | Vehicle safety and condition inspection |
| 04 | Identity and driving-history background check |

Once all four stages are complete, the application is submitted for administrative review.

Drivers cannot access jobs until an administrator approves their application. The backend enforces this requirement rather than relying solely on the interface.

### Administrative dashboard

The platform also includes an administrative approval workflow.

Administrators can:

- View driver applications.
- Review qualification progress.
- Approve or reject applications.
- Provide rejection reasons.
- Trigger driver payouts.

---

## 💳 Membership plans

OneUp uses monthly distance credits to make transportation costs more predictable.

| Plan | Monthly price | Distance credits |
|:---|---:|---:|
| Starter | ₦20,000 | 120 km |
| Lite | ₦57,000 | 350 km |
| Commuter | ₦112,000 | 700 km |
| Pro | ₦224,000 | 1,400 km |
| Max | ₦310,000 | 2,000 km |

<sub>International currency equivalents are indicative conversions and may change with exchange rates.</sub>

### Designed around real journeys

The plans are sized around regular Lagos commuting patterns.

- **Starter:** smaller, occasional journeys.
- **Lite:** regular local transportation.
- **Commuter:** frequent everyday travel.
- **Pro:** higher-distance monthly usage.
- **Max:** extensive monthly travel.

The pricing model is designed to remain commercially viable even when members use their full kilometre allowance.

There is also an automatic upgrade mechanism when a member exhausts their allowance, rather than a sudden penalty for exceeding their plan.

---

## 📊 Driver economics

A mobility platform needs to work for the people providing the journeys, not just the passengers.

OneUp's driver payment model considers the actual cost of operating a vehicle.

Fuel, maintenance and vehicle efficiency all influence what a driver takes home.

### Vehicle cost comparison

| Vehicle type | OneUp pays/km | Fuel/km | Maintenance/km | Driver take-home/km |
|:---|---:|---:|---:|---:|
| Hybrid | ₦143 | ₦70 | ₦18 | **+₦55** |
| CNG | ₦120 | ₦45 | ₦18 | **+₦57** |
| Petrol | ₦170 | ₦153 | ₦18 | **−₦1** |

### Why vehicle efficiency matters

OneUp prioritises efficient vehicles because fuel is one of the biggest operating costs for drivers in Lagos.

The model is designed to:

- Give efficient vehicles priority.
- Account for fuel expenditure.
- Include maintenance costs in the payment model.
- Provide a minimum per-trip payment floor.
- Support weekly earnings floors and tier bonuses.

The long-term objective is to make driving economically worthwhile, rather than simply increasing the number of trips a driver completes.

<sub>These are internal 2026 model estimates, not guaranteed driver earnings. Actual economics require validation through a live pilot.</sub>

---

## 🧠 What makes OneUp different?

| Traditional ride-hailing | OneUp's approach |
|---|---|
| Commission on each trip | 0% driver commission |
| Surge pricing | No surge pricing |
| Variable passenger costs | Monthly distance credits |
| Driver earnings reduced by platform commission | Drivers keep their fares |
| Vehicle efficiency not central to the model | Efficient vehicles prioritised |
| Pay per journey | Subscription-based mobility model |

OneUp's advantage is not simply a different way to book a car. It is a different economic structure for the relationship between passengers, drivers and the platform.

---

## 🛠️ Technology

The current prototype is intentionally lightweight, with no frontend framework or external package dependencies.

| Layer | Technology | Purpose |
|---|---|---|
| Frontend | HTML5 | Application structure |
| Styling | CSS3 | Responsive interface and themes |
| Client-side logic | Vanilla JavaScript | Navigation, authentication and dashboards |
| Backend | Node.js | HTTP server and JSON API |
| Database | SQLite | Persistent accounts, qualification records and trips |
| Security | Node.js Crypto | Password and session-related cryptographic operations |

### Architecture

```text
                 ONEUP PLATFORM
                       |
             +---------+---------+
             |                   |
          RIDERS               DRIVERS
             |                   |
       Rider Dashboard     Driver Dashboard
             |                   |
             +---------+---------+
                       |
                 Node.js Server
                       |
                 JSON REST API
                       |
                  SQLite DB
                       |
              ADMIN APPROVAL
```

### Project structure

```text
oneup/
│
├── index.html       # Landing page, authentication and dashboards
├── styles.css       # Application styling and themes
├── app.js           # Frontend logic and API communication
├── server.js        # Node.js server, API and admin operations
├── oneup.db         # Runtime SQLite database (generated)
│
└── README.md
```

### API overview

The backend exposes JSON endpoints for authentication, account management, qualification, trips and administration.

| Method | Endpoint | Purpose |
|:---|:---|:---|
| POST | `/api/signup` | Create a rider or driver account |
| POST | `/api/login` | Authenticate an account |
| GET | `/api/me` | Retrieve the current account |
| POST | `/api/plan` | Update a rider's plan |
| POST | `/api/qualification` | Submit driver qualification information |
| GET | `/api/trips` | Retrieve account trip history |
| POST | `/api/trips` | Record a trip |
| POST | `/api/admin/login` | Authenticate an administrator |
| GET | `/api/admin/drivers` | Retrieve driver applications |
| POST | `/api/admin/decision` | Approve or reject a driver |

### Access control

The platform separates rider, driver and administrator permissions.

- Riders can access their own accounts and trips.
- Drivers can manage their own qualification and jobs.
- Administrators have separate permissions for reviewing applications and managing driver approvals.

Protected endpoints enforce role checks, and sessions expire automatically.

---

## ⚙️ Getting started

Want to explore the current prototype locally?

### Requirements

- Node.js 24 or newer.
- A modern web browser.
- Git.

No `npm install` is required. The server uses Node.js built-in modules.

### 1. Clone the repository

```bash
git clone https://github.com/Ruthhilary/oneup.git
```

### 2. Enter the project directory

```bash
cd oneup
```

### 3. Start the server

```bash
node server.js
```

Alternatively:

```bash
npm start
```

### 4. Open the application

Visit:

```text
http://localhost:3000
```

The Node.js server serves both the frontend and backend API. The SQLite database is created automatically on first run.

### 5. Explore the driver approval flow

1. Create a driver account.
2. Complete the four qualification stages.
3. Open the Admin section in the footer.
4. Authenticate using the configured admin key.
5. Approve the driver application.

Once approved, the driver's jobs become accessible.

**Note:** This is a working prototype, not a production-ready ride-hailing service. The current fallback mode does not process live payments, provide live mapping or perform external identity verification. These integrations require the appropriate services and API credentials. Configure a secure administrator key before deployment.

---

## 🔭 Roadmap

OneUp is being developed with the ambition of moving from a working prototype to a fully operational mobility platform.

| Area | Direction |
|---|---|
| Payments | Integrate payment processing and recurring subscriptions |
| Maps | Live location, routes and distance calculation |
| Driver matching | Real-time rider-to-driver dispatch |
| Verification | External identity and vehicle verification |
| Mobile applications | Dedicated rider and driver mobile apps |
| Operations | Pilot launch in a concentrated Lagos zone |
| Expansion | Explore additional African cities |

The priority is to validate the economics and operational model in one dense launch area before expanding.

---

## 🌱 The bigger vision

Lagos is the starting point, not the limit.

Across African cities, millions of people depend on daily transportation, while independent drivers face rising operating costs and unpredictable income.

OneUp aims to build a mobility model where the economics work better for both sides of the journey.

**Better journeys for passengers. Better economics for drivers. A better way to move.**

---

## 🤝 Contributing

OneUp is an evolving project. Suggestions, feedback and ideas around mobility, transportation economics, driver operations and technology are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Submit a pull request.

---

## 👩🏽‍💻 About the project

**OneUp** is an independent mobility startup project founded and developed by Ruth Hilary Aka-Adou.

Built with a focus on technology, transportation economics and improving the experience of both passengers and independent drivers.

<p align="center">
  <strong>ONEUP</strong><br/>
  <em>Move differently.</em>
  <br/><br/>
  <a href="https://github.com/Ruthhilary/oneup">GitHub Repository</a>
</p>

