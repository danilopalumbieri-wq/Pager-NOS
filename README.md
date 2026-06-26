# Pager-NOS - Financial Analysis Dashboard

Una webapp full-stack per analizzare dati finanziari di vendite (prodotti, quantità, fatturato).

## Tecnologie

- **Frontend**: React, Recharts, TailwindCSS
- **Backend**: Node.js, Express, SQLite
- **Data Source**: Excel → Database

## Funzionalità

- 📊 Dashboard con KPI (ricavi totali, prodotti top, trend)
- 📈 Analisi per periodo (mensile, trimestrale, annuale)
- 🔮 Previsioni e trend analysis
- 📅 Confronti temporali (YoY, MoM)
- 📥 Import dati da Excel
- 💾 Database SQLite

## Struttura Progetto

```
Pager-NOS/
├── server/                 # Backend Node.js/Express
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   ├── utils/
│   ├── data/              # File Excel e database
│   └── server.js
├── client/                # Frontend React
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── utils/
│   │   └── App.jsx
│   └── package.json
├── package.json           # Root dependencies
└── .gitignore
```

## Quick Start

```bash
# Installare dipendenze
npm install

# Avviare server (porta 5000)
npm run server

# Avviare frontend (porta 3000)
npm run client

# Development (entrambi contemporaneamente)
npm run dev
```

## API Endpoints

- `GET /api/kpis` - KPI principali
- `GET /api/sales/period` - Vendite per periodo
- `GET /api/products/top` - Prodotti top seller
- `GET /api/forecasts` - Previsioni trend
- `GET /api/comparison` - Confronti temporali
- `POST /api/import` - Import dati Excel

## Database Schema

### Tabella: sales
- id (INTEGER PRIMARY KEY)
- product_name (TEXT)
- quantity (INTEGER)
- revenue (REAL)
- sale_date (DATE)
- category (TEXT)

## Prossimi Step

1. Preparare il file Excel
2. Importare dati nel database
3. Sviluppare API backend
4. Creare componenti React
5. Configurare Recharts per grafici
