# SBI TrustGraph AI - Banking Fraud Detection Platform

A graph-based fraud detection system that detects suspicious banking transaction networks using MongoDB, Neo4j, Node.js, and React.

## 🎯 Project Overview

SBI TrustGraph AI is a hackathon-ready banking fraud detection platform designed to identify fraudulent transaction rings and suspicious account networks through advanced graph analysis and risk scoring mechanisms.

## 🏗️ Architecture

```
SBI-TrustGraph-AI/
├── frontend/                 # React + Tailwind UI
├── backend/                  # Node.js REST APIs
├── neo4j/                    # Graph database setup & queries
├── docs/                     # Documentation
└── README.md
```

## 🔐 Authentication & Authorization

- **JWT-based Login**: Secure token-based authentication
- **Role-Based Access Control (RBAC)**: Admin, Analyst, Auditor roles

## 📊 MongoDB Collections

- **Users**: User accounts with roles and permissions
- **Transactions**: Banking transactions with device, IP, and location data
- **Alerts**: Fraud alerts and notifications
- **FraudCases**: Detailed fraud case investigations

## 🌐 Neo4j Graph Model

### Nodes
- Account
- Device
- IP Address
- Location

### Relationships
- `(Account)-[:TRANSFERRED_TO]->(Account)` - Money transfers
- `(Account)-[:USES]->(Device)` - Device usage
- `(Account)-[:LOGGED_FROM]->(IP)` - Login IP addresses
- `(Account)-[:LOCATED_IN]->(Location)` - Geographic location

## 🎯 Risk Scoring Algorithm

| Factor | Score |
|--------|-------|
| Transaction > 100,000 | +30 |
| Shared Device | +20 |
| Shared IP | +15 |
| Circular Transactions | +40 |
| Multiple Connected Accounts | +25 |

### Risk Levels
- **LOW**: 0-30
- **MEDIUM**: 31-70
- **HIGH**: 71-100

## 🔌 REST API Endpoints

### Authentication
- `POST /api/auth/login` - User login with JWT token

### Transactions
- `POST /api/transactions` - Create transaction record
- `GET /api/transactions` - Retrieve all transactions
- `GET /api/alerts` - Get fraud alerts

### Analytics
- `GET /api/risk-score/:accountId` - Get risk score for account
- `GET /api/fraud-network/:accountId` - Get fraud network visualization

## 🎨 Frontend Pages

- **Login** - JWT authentication
- **Dashboard** - Overview of transactions, alerts, fraud rings
- **Transactions** - Transaction history and details
- **Alerts** - Real-time fraud alerts
- **Fraud Network** - Interactive graph visualization
- **Analytics** - Insights and trends

## 🛠️ Tech Stack

### Frontend
- React
- Tailwind CSS
- Axios
- React Flow (Graph visualization)
- Recharts (Analytics)

### Backend
- Node.js
- Express.js
- MongoDB
- Neo4j
- JWT Authentication

## 📦 Installation

### Prerequisites
- Node.js v16+
- MongoDB
- Neo4j
- npm or yarn

### Setup

```bash
# Clone repository
git clone https://github.com/ujval12345/SBI-TrustGraph-AI.git
cd SBI-TrustGraph-AI

# Install backend dependencies
cd backend
npm install

# Install frontend dependencies
cd ../frontend
npm install

# Configure environment variables
# Create .env files in backend and frontend directories
```

## 🚀 Quick Start

```bash
# Start backend server
cd backend
npm start

# Start frontend development server
cd frontend
npm start
```

## 📝 Environment Variables

### Backend (.env)
```
MONGODB_URI=mongodb://localhost:27017/trustgraph
NEO4J_URI=bolt://localhost:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your_password
JWT_SECRET=your_secret_key
PORT=5000
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
```

## 🎓 Use Case: SBI Hackathon & Placements

This project demonstrates:
- Full-stack development capabilities
- Real-world fraud detection algorithms
- Graph database expertise
- React component architecture
- REST API design
- Authentication and authorization
- Risk assessment systems

## 📚 Documentation

See `/docs` directory for detailed documentation on:
- API Documentation
- Database Schema
- Graph Model Design
- Risk Scoring Logic
- Deployment Guide

## 🤝 Contributing

Contributions are welcome! Please follow the coding standards and submit pull requests.

## 📄 License

MIT License

## 👨‍💼 Author

Ujval Patel (ujval12345)

---

**Built for SBI Hackathon 2026** 🏦
