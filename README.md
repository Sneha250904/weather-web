# Atmoscope Weather Dashboard

A professional weather dashboard application built with React, TypeScript, and Express.

## Project Structure

```
final weather/
├── public/          # Static assets
├── src/             # Frontend source code
│   ├── components/  # React components
│   ├── hooks/       # Custom React hooks
│   ├── lib/         # Utility functions
│   ├── pages/       # Page components
│   └── assets/      # Images and assets
├── server/          # Backend Express server
├── shared/          # Shared types and schemas
├── index.html       # Main HTML file
├── package.json     # Dependencies and scripts
├── vite.config.ts   # Vite configuration
├── tailwind.config.ts # Tailwind CSS configuration
└── tsconfig.json    # TypeScript configuration
```

## Installation

1. Clone the repository
2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your actual API keys
```

4. Get a free Weather API key:
   - Visit https://www.weatherapi.com/
   - Sign up for a free account
   - Copy your API key to the `.env` file

## Development

Start the development server:

```bash
npm run dev
```

This will start both the frontend (Vite) and backend (Express) servers.

## Building

Build for production:

```bash
npm run build
```

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run preview` - Preview production build
- `npm run check` - Type check with TypeScript
- `npm run db:push` - Push database schema changes

## Environment Variables

Create a `.env` file in the root directory with the following variables:

```env
# Required: Weather API key from weatherapi.com
VITE_WEATHER_API_KEY=your_actual_api_key_here

# Optional: Database URL (if using database features)
DATABASE_URL=your_database_url_here
```

**Important:** Never commit your `.env` file to version control!

## Technologies Used

- **Frontend**: React, TypeScript, Tailwind CSS, Vite
- **Backend**: Express.js, TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **UI Components**: Radix UI, shadcn/ui
- **Charts**: Recharts
- **Icons**: Lucide React
