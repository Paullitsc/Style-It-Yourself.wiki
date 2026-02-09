
                                                                                                                                                
# Prerequisites

  - https://docs.docker.com/get-docker/ installed and running

  ## 1. Set up environment variables

  Copy the example env files and fill in your credentials:

  cp backend/.env.example backend/.env
  cp frontend/.env.example frontend/.env.local

  The backend needs Supabase and Gemini API keys in backend/.env. The frontend needs the Supabase public URL/key in frontend/.env.local.        

  ## 2. Development

  docker compose up --build

  Builds and starts both services with hot-reload enabled. The backend runs on http://localhost:8000 and the frontend on http://localhost:3000. 

  ## 3. Production

  docker compose -f docker-compose.prod.yml up --build

  Builds optimized production images (Next.js standalone output, no hot-reload). Requires the Supabase/API env vars to be set in the shell or a 
  .env file at the root, since they're passed as build args.

  ---
  That covers the full workflow: env setup, dev, and prod.