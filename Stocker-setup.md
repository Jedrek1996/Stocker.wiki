# Stocker Wiki

Welcome to the Stocker Wiki! Here you'll find everything you need to get started with Stocker, understand its features, and contribute to the project.

## Overview 🌟

Stocker is a powerful tool designed to help users manage and track their stock portfolios. It provides real-time stock updates and integrates with OpenAI for advanced querying and insights.

### Key Features

- **Real-Time Stock Updates:** Get the latest stock prices and track changes over time.
- **Asset Management:** Efficiently manage your stock portfolio and assets.
- **OpenAI Integration:** Leverage OpenAI for enhanced stock tracking and analysis.

## Getting Started 🌟

### Installation 

1. **Clone the Repository:**
   git clone https://github.com/Jedrek1996/Stocker.git

2. **Install Dependencies:**
   cd Stocker
   npm install

3. **Configure Environment Variables:**
   Create a .env.local file in the root directory and add your environment variables:
   - NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   - CLERK_SECRET_KEY=your_clerk_secret_key
   - OPENAI_API_KEY=your_openai_api_key
   - NEXT_PUBLIC_FINNHUB_API_KEY=your_finnhub_api_key
   - NEXT_PUBLIC_POLY_API_KEY=your_poly_api_key
   - POSTGRESQL_ADDON_URI=your_postgresql_addon_uri

### Clevercloud hosting (Sign up and get the credentials for the below @ [Clever Cloud](https://www.clever-cloud.com/)

  - POSTGRESQL_ADDON_HOST=your_postgresql_addon_host
  - POSTGRESQL_ADDON_DB=your_postgresql_addon_db
  - POSTGRESQL_ADDON_USER=your_postgresql_addon_user
  - POSTGRESQL_ADDON_PORT=your_postgresql_addon_port
  - POSTGRESQL_ADDON_PASSWORD=your_postgresql_addon_password

### Add these pre-defined variables to your .env.local file:
  - NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
  - NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
  - NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/stocks
  - NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/stocks

## Running the Application
To start the application, use: npm run dev

## Usage

Once set up, you can access the Stocker application in your browser at [http://localhost:3000](http://localhost:3000). Explore the various features and manage your stocks effortlessly.

## Documentation🌟

### Features

- **Real-Time Updates:** Stay updated with the latest stock prices and market trends.
- **Asset Management:** Track and manage your stock portfolio with ease.
- **Advanced Queries:** Use OpenAI-powered queries to gain deeper insights into your stocks.

### API Reference

- **OpenAI Integration:** For querying and insights.
- **Finnhub API:** For fetching real-time stock data.
- **PostgreSQL Database:** For managing user and stock data.

### Configuration

- **Environment Variables:** Ensure all required environment variables are set in the `.env.local` file.
- **Database Setup:** Configure PostgreSQL settings for data storage and retrieval.

### Guides

#### Usage Guides

- **Getting Started with Stock Tracking:** Learn how to add, manage, and track your stocks.
- **Using OpenAI Queries:** Discover how to use OpenAI integration for enhanced stock analysis.

#### Troubleshooting

- **Common Issues:** Solutions to frequent problems you might encounter.
- **Error Handling:** Guidance on resolving errors during setup or usage.
