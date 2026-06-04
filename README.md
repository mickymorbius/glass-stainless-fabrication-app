# Glass & Stainless Steel Fabrication - Business Management App

A comprehensive business management system designed for glass and stainless steel fabrication companies. Track sales, expenses, salaries, and profitability with an intuitive dashboard.

## Features

- **Sales Tracking**: Manage projects, customers, quotes, and invoices
- **Expense Management**: Track material costs and operational expenses
- **Salary Management**: Employee records and payroll tracking
- **Financial Dashboard**: Real-time profit/loss analysis
- **Reports**: Generate financial reports and analytics
- **User Management**: Role-based access control

## Tech Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS
- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL
- **Authentication**: JWT
- **Deployment**: Docker

## Project Structure

```
.
├── backend/                 # Node.js Express API
├── frontend/                # React application
├── docker-compose.yml       # Docker configuration
├── .env.example             # Environment variables template
└── README.md               # This file
```

## Quick Start

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- Docker (optional)

### Installation

1. Clone the repository
```bash
git clone https://github.com/mickymorbius/glass-stainless-fabrication-app.git
cd glass-stainless-fabrication-app
```

2. Install dependencies
```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

3. Set up environment variables
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. Run database migrations
```bash
cd backend
npm run migrate
```

5. Start the application
```bash
# Terminal 1 - Backend
cd backend
npm run dev

# Terminal 2 - Frontend
cd frontend
npm start
```

Visit http://localhost:3000 in your browser.

## API Documentation

See [BACKEND_README.md](./backend/README.md) for detailed API documentation.

## Database Schema

See [SCHEMA.md](./docs/SCHEMA.md) for database structure.

## Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

MIT
