# =========================================================
# TeachFlow AI - Environment Variables
# =========================================================

# Runtime
NODE_ENV=development
APP_ENV=local
APP_URL=http://localhost:3000
DEPLOY_URL=

# =========================================================
# AI PROVIDER CONFIG
# =========================================================
# Active provider: openai | nvidia | gemini
AI_PROVIDER=nvidia

# Optional: providers allowed in this deployment
AI_ALLOWED_PROVIDERS=nvidia,openai,gemini

# Enable model routing
AI_ENABLE_MODEL_ROUTING=true
AI_ENABLE_STRUCTURED_OUTPUT=true
AI_ENABLE_CACHE=true

# =========================================================
# NVIDIA NIM / NVIDIA BUILD
# OpenAI-compatible endpoint
# NVIDIA NIM exposes an OpenAI-compatible inference API.
# =========================================================
NVIDIA_API_KEY=
NVIDIA_BASE_URL=https://integrate.api.nvidia.com/v1

# Default NVIDIA models
NVIDIA_MODEL_FAST=openai/gpt-oss-120b
NVIDIA_MODEL_STANDARD=openai/gpt-oss-120b
NVIDIA_MODEL_STRONG=openai/gpt-oss-120b
NVIDIA_MODEL_VALIDATOR=openai/gpt-oss-120b

# =========================================================
# OPENAI
# =========================================================
OPENAI_API_KEY=
OPENAI_BASE_URL=https://api.openai.com/v1

# Fill with current model names you choose from OpenAI dashboard/docs
OPENAI_MODEL_FAST=
OPENAI_MODEL_STANDARD=
OPENAI_MODEL_STRONG=
OPENAI_MODEL_VALIDATOR=
OPENAI_MODEL_EMBEDDING=

# =========================================================
# GEMINI
# Use machine-readable model id, not display name.
# Example format: gemini-3.5-flash
# =========================================================
GEMINI_API_KEY=
GEMINI_MODEL_FAST=gemini-3.5-flash
GEMINI_MODEL_STANDARD=gemini-3.5-flash
GEMINI_MODEL_STRONG=gemini-3.5-pro
GEMINI_MODEL_VALIDATOR=gemini-3.5-flash

# =========================================================
# DATABASE - SUPABASE / POSTGRESQL
# Correct spelling: SUPABASE, not SUPERBASE
# =========================================================
SUPABASE_URL=
SUPABASE_PUBLISHABLE_KEY=
SUPABASE_SECRET_KEY=

# Use pooled connection for app runtime if possible
DATABASE_URL=

# Use direct connection only for migration/admin scripts
SUPABASE_DIRECT_DATABASE_URL=

# =========================================================
# DATABASE - MONGODB
# Use only if you decide to keep MongoDB.
# If using Supabase/PostgreSQL as main DB, leave this empty.
# =========================================================
MONGODB_URL=

# =========================================================
# VECTOR DATABASE / RAG
# Option 1: pgvector inside PostgreSQL
VECTOR_STORE=pgvector

# Option 2: qdrant
QDRANT_URL=
QDRANT_API_KEY=

# =========================================================
# REDIS / QUEUE
# For background jobs: PDF processing, embedding, course generation
# =========================================================
REDIS_URL=

# =========================================================
# RAILWAY
# Do not put Railway token in app runtime unless deployment automation needs it.
# Prefer storing it in CI/CD secrets only.
# =========================================================
RAILWAY_TOKEN=

# =========================================================
# SECURITY
# =========================================================
JWT_SECRET=
ENCRYPTION_KEY=