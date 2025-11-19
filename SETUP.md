# ELADMIN Web Project

This is the frontend for the ELADMIN project. The project has been successfully set up and configured to run with newer Node.js versions.

## Prerequisites

- Node.js 16.x or 14.x (recommended)
- npm 8.x or higher

## Installation

1. Make sure you have the correct Node.js version installed (you can use nvm):
   ```bash
   nvm use
   ```
   If you don't have the correct version installed:
   ```bash
   nvm install 14
   nvm use 14
   ```

2. Install dependencies:
   ```bash
   npm install --legacy-peer-deps
   ```

## Running the Project

1. Development server:
   ```bash
   npm run dev
   ```
   The application will be available at http://localhost:8080

2. Build for production:
   ```bash
   npm run build:prod
   ```

## Known Issues & Solutions

- If you encounter `error:0308010C:digital envelope routines::unsupported`, the scripts have been configured with `NODE_OPTIONS=--openssl-legacy-provider` to resolve this issue.
- If you encounter issues with the `deasync` package during installation, use `--legacy-peer-deps` flag.

## Troubleshooting

- If the application fails to start, make sure you're using Node.js version 14 or 16.
- For installation issues, try clearing the npm cache: `npm cache clean --force` and reinstalling.