# MassBalance Pro Development Setup Guide

## Prerequisites

Before starting development, ensure you have the following installed on your system:

1. **Node.js** (version 18 or higher)
   - Download from https://nodejs.org/
   - Verify installation: `node --version`

2. **npm** (comes with Node.js) or **yarn**
   - Verify npm: `npm --version`
   - Or install yarn: `npm install -g yarn`

3. **Git**
   - Download from https://git-scm.com/
   - Verify installation: `git --version`

4. **VS Code** (recommended IDE)
   - Download from https://code.visualstudio.com/

## Accounts Setup

### GitHub
1. Create a GitHub account if you don't have one
2. Create a new repository for the project

### Supabase
1. Go to https://supabase.com/
2. Sign up for a free account
3. Create a new project for MassBalance Pro

### Vercel
1. Go to https://vercel.com/
2. Sign up for a free account
3. Connect your GitHub account to Vercel

## Project Initialization

1. Clone the repository:
   ```
   git clone <repository-url>
   cd mass-balance-pro
   ```

2. Install dependencies:
   ```
   npm install
   # or
   yarn install
   ```

3. Set up environment variables:
   - Create a `.env.local` file in the project root
   - Add Supabase credentials:
     ```
     NEXT_PUBLIC_SUPABASE_URL=your-supabase-url
     NEXT_PUBLIC_SUPABASE_ANON_KEY=your-supabase-anon-key
     ```

4. Run the development server:
   ```
   npm run dev
   # or
   yarn dev
   ```

5. Open http://localhost:3000 in your browser

## Development Tools

### VS Code Extensions
Install these recommended extensions:
- ES7+ React/Redux/React-Native snippets
- Prettier - Code formatter
- ESLint
- Tailwind CSS IntelliSense
- DaisyUI IntelliSense

### Browser Development Tools
- React Developer Tools
- Redux DevTools

## Testing

Run tests with:
```
npm test
# or
yarn test
```

## Deployment

The project is configured for automatic deployment with Vercel:
1. Push changes to the main branch
2. Vercel will automatically deploy the changes

For manual deployment:
```
npm run build
# or
yarn build