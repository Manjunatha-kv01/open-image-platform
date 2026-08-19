# open-image-platform
An open-source, community-driven AI image generation platform for creating, sharing, remixing, and discovering AI-generated images.
# Open Image Platform

> An open-source, community-driven AI image generation platform for creating, sharing, remixing, and discovering AI-generated images through a scalable web application and distributed GPU inference architecture.

Open Image Platform is designed as a production-ready foundation for an open AI image-generation ecosystem inspired by modern workflows such as Midjourney, Stable Diffusion, ComfyUI, and other community-driven creative platforms.

The platform separates the web application, API layer, asynchronous job processing, GPU inference, storage, and community features so each subsystem can scale independently.

---

## Table of Contents

* [Project Overview](#project-overview)
* [Key Features](#key-features)
* [Architecture Overview](#architecture-overview)
* [System Design](#system-design)
* [Project Structure](#project-structure)
* [Technology Stack](#technology-stack)
* [Prerequisites](#prerequisites)
* [System Requirements](#system-requirements)
* [Installation & Setup](#installation--setup)
* [Configuration](#configuration)
* [Database Setup](#database-setup)
* [AI Model & GPU Worker Setup](#ai-model--gpu-worker-setup)
* [Running the Platform](#running-the-platform)
* [API Documentation](#api-documentation)
* [Generation Workflow](#generation-workflow)
* [Community Features](#community-features)
* [Production Deployment](#production-deployment)
* [Monitoring & Observability](#monitoring--observability)
* [Security](#security)
* [Troubleshooting](#troubleshooting)
* [FAQ](#faq)
* [Contributing](#contributing)
* [License](#license)

---

# Project Overview

Open Image Platform provides a complete workflow for:

1. Entering a text prompt.
2. Selecting an AI model and generation parameters.
3. Submitting an asynchronous image-generation job.
4. Processing the request on a GPU worker.
5. Storing the generated image in S3-compatible object storage.
6. Saving generation metadata in PostgreSQL.
7. Returning real-time status to the browser.
8. Publishing, sharing, remixing, and discovering generated images.

The architecture is intentionally model-agnostic.

The platform can support different inference engines without requiring a redesign of the frontend or API:

```text
                     Open Image Platform
                             |
                +------------+------------+
                |                         |
          Web Application           API / Gateway
                |                         |
                +------------+------------+
                             |
                       Job / Queue Layer
                             |
                    +--------+--------+
                    |                 |
             GPU Worker Pool     CPU Workers
                    |
          +---------+----------+
          |                    |
      Diffusers             ComfyUI
          |                    |
          +---------+----------+
                    |
               Generated Image
                    |
             Object Storage
                    |
          Community / Gallery
```

---

# Key Features

## Image Generation

* Text-to-image generation
* Image-to-image generation
* Inpainting
* Upscaling
* Seed control
* Negative prompts
* Configurable image dimensions
* Configurable inference steps
* Guidance scale
* Batch generation
* Reproducible generation metadata

## Community

* Public image gallery
* User profiles
* Likes
* Comments
* Follows
* Trending images
* Public workflows
* Model pages
* Remix generation
* Workflow sharing

## Infrastructure

* Asynchronous generation queue
* Dedicated GPU workers
* Worker health monitoring
* Model registry
* S3-compatible object storage
* PostgreSQL metadata storage
* Redis-based messaging
* Real-time generation events
* Pluggable inference engines
* Docker-based development
* Kubernetes-ready production deployment

---

# Architecture Overview

## High-Level Architecture

```text
                              Internet
                                  |
                                  v
                         +----------------+
                         |   Cloudflare   |
                         | CDN / WAF / TLS|
                         +-------+--------+
                                 |
                                 v
                         +----------------+
                         | Web Application|
                         | Next.js/React  |
                         +-------+--------+
                                 |
                              HTTPS
                                 |
                                 v
                         +----------------+
                         |  FastAPI API   |
                         | API / Gateway  |
                         +---+--------+---+
                             |        |
                +------------+        +----------------+
                |                                      |
                v                                      v
        +---------------+                      +---------------+
        |  PostgreSQL   |                      | Redis / Queue |
        | Metadata      |                      | Job Broker    |
        +---------------+                      +-------+-------+
                                                        |
                                                        v
                                               +----------------+
                                               | GPU Scheduler  |
                                               +-------+--------+
                                                       |
                              +------------------------+------------------------+
                              |                        |                        |
                              v                        v                        v
                         +---------+              +---------+              +---------+
                         | GPU 01  |              | GPU 02  |              | GPU N   |
                         | Worker  |              | Worker  |              | Worker  |
                         +----+----+              +----+----+              +----+----+
                              |                        |                        |
                       +------+-------+          +-----+------+          +------+-------+
                       |              |          |            |          |              |
                       v              v          v            v          v              v
                   Diffusers       ComfyUI   Diffusers    ComfyUI    Custom Engine   Other
                       |              |          |            |          |
                       +--------------+----------+------------+----------+
                                              |
                                              v
                                      Generated Image
                                              |
                                              v
                                   +--------------------+
                                   | MinIO / S3 / R2    |
                                   | Object Storage     |
                                   +---------+----------+
                                             |
                                             v
                                   +--------------------+
                                   | CDN / Image Assets |
                                   +--------------------+
```

---

# System Design

## 1. Web Application

The frontend provides the primary user interface.

### Responsibilities

* User authentication
* Prompt entry
* Model selection
* Generation settings
* Generation progress
* Image previews
* Gallery
* User profiles
* Community interactions
* Workflow management
* Remix functionality

### Recommended stack

```text
Next.js
React
TypeScript
Tailwind CSS
shadcn/ui
Zustand
TanStack Query
```

---

## 2. API Gateway

The API is the central orchestration layer.

### Responsibilities

* Authentication
* Authorization
* Request validation
* Generation creation
* Queue submission
* Metadata management
* Image access
* Community operations
* Rate limiting
* Moderation
* Worker registration
* Health endpoints

### Recommended stack

```text
Python
FastAPI
Pydantic
SQLAlchemy
Alembic
```

The API should not perform long-running GPU inference itself.

---

## 3. PostgreSQL

PostgreSQL stores application metadata and relationships.

### Typical entities

```text
users
projects
generations
images
models
workflows
comments
likes
follows
reports
workers
moderation_events
```

### Example generation record

```text
generation_id
user_id
prompt
negative_prompt
model_id
workflow_id
seed
width
height
steps
guidance_scale
sampler
status
created_at
completed_at
```

Generated image binaries should not be stored directly in PostgreSQL.

---

## 4. Redis / Queue Layer

Image generation is an asynchronous workload.

The API creates a job and places it in the queue:

```text
Browser
   |
   v
POST /api/v1/generations
   |
   v
PostgreSQL
status = queued
   |
   v
Redis
generation queue
```

GPU workers consume queued jobs independently.

This prevents long-running image-generation tasks from blocking HTTP requests.

---

## 5. GPU Worker Pool

GPU workers execute the actual AI inference.

Each worker should be capable of:

* Registering itself with the platform
* Advertising GPU capabilities
* Loading models
* Consuming jobs
* Executing inference
* Reporting progress
* Running safety checks
* Uploading results
* Updating job status
* Sending heartbeat events

Worker lifecycle:

```text
START
  |
  v
Register Worker
  |
  v
Load / Cache Models
  |
  v
Consume Queue
  |
  v
Claim Job
  |
  v
Generate Image
  |
  v
Safety Check
  |
  v
Upload Result
  |
  v
Update Metadata
  |
  v
ACK Job
  |
  +------> Next Job
```

---

## 6. AI Inference Engines

The system supports an abstraction layer rather than coupling the application to one model.

```python
class ImageGenerationEngine:
    def generate(self, request):
        raise NotImplementedError
```

Implementations can include:

```text
DiffusersEngine
ComfyUIEngine
CustomEngine
FutureEngine
```

This makes it possible to introduce new models without changing the core application architecture.

---

## 7. Object Storage

Generated files should be stored in S3-compatible object storage.

Supported deployment options include:

```text
MinIO
Amazon S3
Cloudflare R2
Backblaze B2
Other S3-compatible storage
```

Example storage layout:

```text
bucket/
├── generations/
│   └── 2026/
│       └── 08/
│           └── <generation-id>/
│               ├── image-01.webp
│               ├── image-02.webp
│               └── metadata.json
├── thumbnails/
├── uploads/
├── workflows/
└── model-assets/
```

---

# Generation Data Flow

A normal generation request follows this flow:

```text
User
 |
 | Prompt + Settings
 v
Frontend
 |
 | POST /api/v1/generations
 v
FastAPI
 |
 +--> Validate Request
 |
 +--> Create Generation Record
 |       status = queued
 |
 +--> Submit Queue Job
          |
          v
        Redis
          |
          v
      GPU Worker
          |
          +--> Load Model
          |
          +--> Execute Workflow
          |
          +--> Generate Image
          |
          +--> Safety Check
          |
          +--> Upload Image
          |
          +--> Update PostgreSQL
          |
          v
       Generation Complete
          |
          v
      WebSocket / SSE
          |
          v
        Frontend
          |
          v
      Display Image
```

---

# Project Structure

```text
open-image-platform/
│
├── apps/
│   ├── web/
│   │   ├── app/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── stores/
│   │   └── types/
│   │
│   └── api/
│       ├── app/
│       │   ├── api/
│       │   ├── core/
│       │   ├── models/
│       │   ├── repositories/
│       │   ├── schemas/
│       │   └── services/
│       ├── migrations/
│       └── tests/
│
├── workers/
│   ├── gpu-worker/
│   │   ├── executor/
│   │   ├── workflows/
│   │   ├── models/
│   │   ├── safety/
│   │   └── telemetry/
│   │
│   └── cpu-worker/
│
├── packages/
│   ├── shared-types/
│   ├── api-client/
│   ├── generation-schema/
│   └── workflow-schema/
│
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── schemas/
│
├── workflows/
│   ├── txt2img/
│   ├── img2img/
│   ├── inpaint/
│   └── upscale/
│
├── model-registry/
│   ├── models.yaml
│   ├── licenses/
│   └── metadata/
│
├── infrastructure/
│   ├── docker/
│   ├── docker-compose/
│   ├── kubernetes/
│   ├── terraform/
│   └── monitoring/
│
├── docs/
├── scripts/
├── .github/
├── .env.example
├── docker-compose.yml
├── Makefile
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── README.md
```

---

# Technology Stack

| Layer                    | Technology                 |
| ------------------------ | -------------------------- |
| Frontend                 | Next.js, React, TypeScript |
| Styling                  | Tailwind CSS               |
| UI Components            | shadcn/ui                  |
| Client State             | Zustand                    |
| Server State             | TanStack Query             |
| API                      | FastAPI                    |
| Backend Language         | Python                     |
| Validation               | Pydantic                   |
| ORM                      | SQLAlchemy                 |
| Migrations               | Alembic                    |
| Database                 | PostgreSQL                 |
| Queue                    | Redis                      |
| Task Processing          | Celery                     |
| AI Runtime               | PyTorch                    |
| AI Pipelines             | Hugging Face Diffusers     |
| Workflow Engine          | ComfyUI                    |
| Object Storage           | MinIO / S3-compatible      |
| Realtime                 | WebSocket / SSE            |
| Containers               | Docker                     |
| Production Orchestration | Kubernetes                 |
| CDN/WAF                  | Cloudflare                 |
| Metrics                  | Prometheus                 |
| Dashboards               | Grafana                    |
| Logs                     | Loki                       |
| Error Tracking           | Sentry                     |
| Telemetry                | OpenTelemetry              |

---

# Prerequisites

## Required for basic development

Install:

```text
Git
Docker
Docker Compose
Node.js 20+
Python 3.11+
npm / pnpm
```

Verify:

```bash
git --version
docker --version
docker compose version
node --version
python3 --version
```

---

# System Requirements

## CPU-only development

A CPU-only environment is sufficient for:

* Frontend development
* API development
* Database development
* Queue development
* Community functionality
* Mock inference testing

Recommended:

```text
CPU: 4+ cores
RAM: 16 GB+
Storage: 50 GB+
```

## GPU inference

A dedicated NVIDIA GPU is recommended for local AI inference.

Recommended baseline:

```text
GPU: NVIDIA GPU
VRAM: 12 GB+ for smaller workloads
RAM: 32 GB+
Storage: 100 GB+
```

Larger models and higher resolutions may require substantially more VRAM.

For production, select GPU hardware based on the models and workflows enabled by the platform.

---

# Installation & Setup

## 1. Clone the repository

```bash
git clone https://github.com/<your-org>/open-image-platform.git
cd open-image-platform
```

Replace `<your-org>` with the GitHub organization or username hosting the repository.

---

## 2. Create the environment file

```bash
cp .env.example .env
```

Edit:

```bash
nano .env
```

or:

```bash
code .env
```

---

## 3. Start infrastructure

For local development:

```bash
docker compose up -d postgres redis minio
```

Verify:

```bash
docker compose ps
```

---

## 4. Install frontend dependencies

```bash
cd apps/web
npm install
```

Run the frontend:

```bash
npm run dev
```

The frontend will normally be available at:

```text
http://localhost:3000
```

---

## 5. Install backend dependencies

Open another terminal:

```bash
cd apps/api
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Start FastAPI:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

API:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

---

# Configuration

Create `.env` from `.env.example`.

Example:

```env
# ----------------------------------------
# Application
# ----------------------------------------

APP_ENV=development
APP_NAME=open-image-platform
DEBUG=true

# ----------------------------------------
# API
# ----------------------------------------

API_HOST=0.0.0.0
API_PORT=8000
API_BASE_URL=http://localhost:8000

# ----------------------------------------
# Database
# ----------------------------------------

DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/openimage

# ----------------------------------------
# Redis
# ----------------------------------------

REDIS_URL=redis://localhost:6379/0

# ----------------------------------------
# Object Storage
# ----------------------------------------

S3_ENDPOINT=http://localhost:9000
S3_REGION=us-east-1
S3_BUCKET=generated-images
S3_ACCESS_KEY=minioadmin
S3_SECRET_KEY=change-me

# ----------------------------------------
# Authentication
# ----------------------------------------

JWT_SECRET=change-this-in-production
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60

# ----------------------------------------
# Frontend
# ----------------------------------------

NEXT_PUBLIC_API_URL=http://localhost:8000

# ----------------------------------------
# AI
# ----------------------------------------

DEFAULT_MODEL_ID=default-model
DEFAULT_WORKFLOW=txt2img

# ----------------------------------------
# Generation Limits
# ----------------------------------------

MAX_WIDTH=2048
MAX_HEIGHT=2048
MAX_BATCH_SIZE=4

# ----------------------------------------
# Moderation
# ----------------------------------------

MODERATION_ENABLED=true
```

Never commit secrets to Git.

Add the local environment file to `.gitignore`.

---

# Database Setup

Run migrations:

```bash
cd apps/api

alembic upgrade head
```

Create seed data:

```bash
python -m app.seed
```

Verify database connectivity:

```bash
curl http://localhost:8000/health
```

---

# AI Model & GPU Worker Setup

## Option 1: Diffusers

Install the GPU worker dependencies:

```bash
cd workers/gpu-worker
pip install -r requirements.txt
```

Verify PyTorch:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

Expected GPU-enabled result:

```text
True
```

Start the worker:

```bash
python worker.py
```

---

## Option 2: ComfyUI

Run ComfyUI as a dedicated inference service.

Conceptually:

```text
API
 |
 v
Queue
 |
 v
GPU Worker
 |
 v
ComfyUI
 |
 v
Generated Image
```

The worker should submit approved API-compatible workflows and receive the generated result.

Store workflow definitions under:

```text
workflows/
├── txt2img/
├── img2img/
├── inpaint/
└── upscale/
```

---

# Running the Full Platform

For a Docker-based development environment:

```bash
docker compose up --build
```

Check service status:

```bash
docker compose ps
```

Typical services:

```text
web
api
postgres
redis
minio
worker
```

Open:

```text
Frontend:
http://localhost:3000

API:
http://localhost:8000

API Docs:
http://localhost:8000/docs

MinIO:
http://localhost:9001
```

---

# API Documentation

## Create a generation

```http
POST /api/v1/generations
Content-Type: application/json
Authorization: Bearer <token>
```

Request:

```json
{
  "prompt": "a futuristic city in Bangalore at sunset",
  "negative_prompt": "blurry, distorted, low quality",
  "model": "default-model",
  "workflow": "txt2img",
  "width": 1024,
  "height": 1024,
  "steps": 25,
  "guidance_scale": 7,
  "seed": 123456,
  "num_images": 1
}
```

Response:

```json
{
  "generation_id": "gen_01JXYZ",
  "status": "queued"
}
```

---

## Get generation status

```http
GET /api/v1/generations/{generation_id}
Authorization: Bearer <token>
```

Example response:

```json
{
  "generation_id": "gen_01JXYZ",
  "status": "processing",
  "progress": 0.72
}
```

---

## Completed generation

```json
{
  "generation_id": "gen_01JXYZ",
  "status": "completed",
  "images": [
    {
      "id": "img_01JXYZ",
      "url": "https://cdn.example.com/generations/gen_01JXYZ/image-01.webp"
    }
  ]
}
```

---

## Cancel a generation

```http
POST /api/v1/generations/{generation_id}/cancel
Authorization: Bearer <token>
```

---

## Retry a failed generation

```http
POST /api/v1/generations/{generation_id}/retry
Authorization: Bearer <token>
```

---

## Health check

```http
GET /health
```

Example:

```json
{
  "status": "ok"
}
```

---

# API Documentation UI

When the API server is running, FastAPI automatically exposes interactive documentation.

Open:

```text
http://localhost:8000/docs
```

Open the alternative documentation interface:

```text
http://localhost:8000/redoc
```

---

# Generation Workflow

The recommended generation state machine is:

```text
queued
  |
  v
processing
  |
  +----> cancelled
  |
  +----> failed
  |
  v
completed
```

Example:

```text
POST /generations
      |
      v
   QUEUED
      |
      v
 PROCESSING
      |
      v
 SAFETY CHECK
      |
      v
 COMPLETED
```

---

# Reproducibility

Every generated image should preserve enough metadata to reproduce the result.

Recommended metadata:

```json
{
  "prompt": "...",
  "negative_prompt": "...",
  "model_id": "...",
  "model_version": "...",
  "workflow_id": "...",
  "workflow_version": "...",
  "seed": 123456,
  "width": 1024,
  "height": 1024,
  "steps": 25,
  "guidance_scale": 7,
  "sampler": "..."
}
```

This enables the **Remix** and **Recreate** features.

---

# Community Features

## Explore

The gallery can expose:

```text
Latest
Trending
Popular
Following
Models
Workflows
```

## Remix

A user can reuse another creator's generation configuration:

```text
Image
  |
  +--> Prompt
  +--> Model
  +--> Workflow
  +--> Seed
  +--> Parameters
         |
         v
       Remix
```

## Workflows

Workflows should be versioned and shareable.

Example:

```text
workflow:
  id: txt2img-v7
  engine: comfyui
  version: 7
  author: community-user
  license: <license>
```

---

# Production Deployment

For small production environments, the recommended architecture is:

```text
Cloudflare
    |
    v
Load Balancer
    |
    +--------------------+
    |                    |
    v                    v
Web/API               API/API
    |
    +--------+---------+
             |
      +------+------+
      |             |
 PostgreSQL       Redis
                    |
                    v
                Scheduler
                    |
        +-----------+-----------+
        |           |           |
      GPU-01      GPU-02      GPU-N
```

---

# Kubernetes Deployment

Use Kubernetes when:

* API traffic requires horizontal scaling.
* GPU workers need independent scaling.
* Multiple GPU types are available.
* High availability is required.
* Worker health and scheduling need automation.
* Multiple environments must be managed consistently.

Example production components:

```text
Namespace: open-image-platform

Deployments:
- web
- api
- scheduler
- gpu-worker

Stateful services:
- PostgreSQL
- Redis

External:
- Object Storage
- CDN
- DNS
- WAF
```

For GPU workloads, the Kubernetes cluster must be configured with the appropriate NVIDIA GPU support.

---

# Scaling Strategy

The application should scale each layer independently.

## Web/API scaling

```text
1 API instance
    |
    +--> 2 instances
    |
    +--> N instances
```

## GPU scaling

GPU capacity should follow queue depth and workload requirements.

```text
Queue depth

0–10      -> 1 worker
10–50     -> 2 workers
50–100    -> 4 workers
100+      -> additional capacity
```

The exact policy should be determined from real production metrics.

---

# Model Registry

All supported AI models should be registered with metadata.

Example:

```yaml
models:

  - id: default-model
    name: Default Image Model
    source: huggingface
    revision: "<revision>"
    precision: fp16
    license: "<license>"
    capabilities:
      - txt2img
      - img2img
```

Record:

```text
Model name
Version
Source
Revision
Checksum
License
VRAM requirements
Supported workflows
Supported resolutions
```

Do not assume that every publicly available model is unrestricted for commercial or redistribution use. Review and preserve the license associated with each model before enabling it for a public service.

---

# Monitoring & Observability

Production deployments should monitor:

```text
API latency
API error rate
Queue depth
Queue wait time
Generation duration
GPU utilization
GPU memory
Model loading time
Worker failures
Generation failures
Storage usage
Database health
Redis health
```

Recommended tools:

```text
Prometheus
Grafana
OpenTelemetry
Loki
Sentry
```

Example operational dashboard:

```text
+------------------------------------------------+
|             GENERATION PLATFORM                |
+------------------------------------------------+
| Queue Depth             | 42                   |
| Active Jobs             | 8                    |
| GPU Utilization         | 87%                  |
| Average Generation     | 14.2 sec              |
| Failure Rate            | 0.8%                 |
| Images / Hour           | 1,920                |
+------------------------------------------------+
```

---

# Security

The platform is intended for public use, so security and abuse prevention are mandatory.

## Application Security

Implement:

* HTTPS
* Secure cookies or signed authentication tokens
* Input validation
* Rate limiting
* CORS restrictions
* CSRF protection where applicable
* Secure headers
* Secret management
* Dependency scanning
* Audit logging

## Infrastructure Security

Never expose these services directly to the public internet:

```text
PostgreSQL
Redis
MinIO administration
GPU worker APIs
Internal scheduler
```

Only public-facing components should normally include:

```text
Web application
Public API
CDN
```

## Content Moderation

A public image-generation service should provide:

```text
Prompt moderation
Image moderation
Abuse detection
User reporting
Rate limiting
Generation quotas
Audit logs
```

Moderation should be implemented as a pluggable service:

```python
class ModerationEngine:

    def check_prompt(self, prompt):
        ...

    def check_image(self, image):
        ...
```

---

# Backup & Disaster Recovery

Production deployments should back up:

```text
PostgreSQL
Object Storage metadata/configuration
Model registry
Workflow registry
Application configuration
```

Generated image objects should follow an appropriate retention and backup policy based on operating cost and platform requirements.

Recommended practices:

```text
Daily database backups
Point-in-time recovery
Object storage versioning where appropriate
Off-site backups
Restore testing
Documented recovery procedures
```

---

# Troubleshooting

## Frontend cannot connect to API

Check:

```bash
curl http://localhost:8000/health
```

Verify:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Restart the frontend after changing environment variables.

---

## API cannot connect to PostgreSQL

Verify:

```bash
docker compose ps
```

Then test:

```bash
docker compose logs postgres
```

Check:

```env
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/openimage
```

---

## API cannot connect to Redis

Check:

```bash
docker compose logs redis
```

Verify:

```env
REDIS_URL=redis://localhost:6379/0
```

---

## GPU is not detected

Run:

```bash
python -c "import torch; print(torch.cuda.is_available())"
```

If the result is:

```text
False
```

verify:

* NVIDIA drivers
* CUDA compatibility
* PyTorch installation
* GPU access inside Docker
* Container runtime configuration

---

## Worker is running but jobs remain queued

Check:

```bash
docker compose logs worker
```

Verify:

```text
Redis connectivity
Worker registration
Model availability
Worker health
Queue configuration
Database connectivity
```

---

## Model fails to load

Check:

```text
Available VRAM
Model path
Model revision
Model checksum
Required dependencies
Model license/configuration
```

Large models may require more GPU memory than the available hardware provides.

---

## Generated image is not visible

Verify:

```text
Object storage connectivity
Bucket existence
Storage credentials
Generated object key
CDN configuration
Signed URL expiration
```

Check:

```bash
docker compose logs api
docker compose logs worker
```

---

## Generation is extremely slow

Check:

```text
GPU utilization
GPU memory
Model loading time
Queue wait time
Image resolution
Number of inference steps
Batch size
Model type
```

Avoid repeatedly loading a large model for every job. Workers should cache frequently used models when possible.

---

# FAQ

## Why is generation asynchronous?

AI inference can take seconds or minutes. Blocking an HTTP request for the entire generation process makes scaling and reliability significantly harder.

The platform therefore uses:

```text
API → Queue → GPU Worker
```

---

## Why not run the model directly inside FastAPI?

FastAPI should manage web/API workloads.

GPU inference is a long-running compute workload that needs independent scaling, GPU scheduling, retries, health checks, and resource management.

Separating the two provides much better operational control.

---

## Can I run the project without a GPU?

Yes.

You can run:

```text
Frontend
API
PostgreSQL
Redis
MinIO
```

without a local GPU and connect the application to a remote GPU worker later.

You can also use mocked generation responses during early frontend/backend development.

---

## Can I use my own AI model?

Yes.

Implement a new inference engine:

```python
class MyGenerationEngine(ImageGenerationEngine):

    def generate(self, request):
        ...
```

Then register the engine and its supported capabilities.

---

## Can I use ComfyUI workflows?

Yes.

The architecture intentionally treats workflows as first-class objects.

Workflow definitions can be stored, versioned, shared, and executed by workers.

---

## Can the project support multiple GPUs?

Yes.

The architecture is designed around a GPU worker pool:

```text
Queue
  |
  v
Scheduler
  |
  +----> GPU Worker 1
  +----> GPU Worker 2
  +----> GPU Worker N
```

Workers can advertise their available GPU resources and supported models.

---

## Can users remix generated images?

Yes.

The generation record stores the parameters required for reproducibility, allowing another user to copy or modify the configuration and submit a new generation job.

---

## Is every AI model automatically open source?

No.

Model availability, source code licensing, model weights licensing, dataset licensing, and commercial-use rights can differ.

Each model should therefore have explicit licensing metadata in the model registry.

---

# Development Roadmap

## Phase 1 — MVP

```text
[x] Repository
[ ] Next.js frontend
[ ] FastAPI backend
[ ] PostgreSQL
[ ] Redis
[ ] MinIO
[ ] GPU worker
[ ] Basic image generation
[ ] Generation history
```

## Phase 2 — Generation Features

```text
[ ] Negative prompts
[ ] Seeds
[ ] Batch generation
[ ] Image-to-image
[ ] Inpainting
[ ] Upscaling
[ ] Workflow support
```

## Phase 3 — Community

```text
[ ] Profiles
[ ] Public gallery
[ ] Likes
[ ] Comments
[ ] Follows
[ ] Remix
[ ] Workflow sharing
[ ] Model pages
```

## Phase 4 — Distributed Infrastructure

```text
[ ] Worker registration
[ ] GPU scheduler
[ ] Model caching
[ ] GPU health monitoring
[ ] Autoscaling
[ ] Kubernetes support
```

## Phase 5 — Production

```text
[ ] CDN
[ ] WAF
[ ] Monitoring
[ ] Logging
[ ] Backups
[ ] Disaster recovery
[ ] Security hardening
[ ] Public documentation
```

---

# Contributing

Contributions are welcome.

## Development workflow

Create a feature branch:

```bash
git checkout -b feature/<feature-name>
```

Make changes:

```bash
git add .
git commit -m "feat: add <feature>"
```

Push:

```bash
git push origin feature/<feature-name>
```

Open a Pull Request against the project's designated development branch.

Please read:

```text
CONTRIBUTING.md
CODE_OF_CONDUCT.md
SECURITY.md
```

before submitting changes.

---

# Local Development Commands

Recommended commands:

```bash
# Start infrastructure
docker compose up -d

# Start frontend
cd apps/web
npm run dev

# Start API
cd apps/api
uvicorn app.main:app --reload --port 8000

# Start GPU worker
cd workers/gpu-worker
python worker.py

# Run migrations
alembic upgrade head

# Run frontend tests
npm test

# Run backend tests
pytest

# Build containers
docker compose build

# Stop services
docker compose down
```

---

# Environment Separation

Maintain separate configuration for:

```text
.env.development
.env.test
.env.staging
.env.production
```

Production secrets should be supplied through a dedicated secret-management system rather than committed to source control.

---

# License

The Open Image Platform source code is intended to be released under the:

```text
Apache License 2.0
```

See [`LICENSE`](./LICENSE) for the complete license text.

> **Important:** AI models, model weights, datasets, community workflows, plugins, and other third-party assets may have separate licenses. Review and preserve the applicable license for each external component.

---

# Project Vision

Open Image Platform aims to provide an open foundation where developers, researchers, artists, and communities can:

```text
Create
  ↓
Share
  ↓
Discover
  ↓
Remix
  ↓
Improve
  ↓
Create Again
```

The core architectural principle is simple:

> **Build the platform around a pluggable, distributed inference layer rather than around a single AI model.**

This allows the ecosystem to evolve as new models, workflows, hardware, and community contributions emerge.

---

## Repository

```text
https://github.com/<your-org>/open-image-platform
```

Replace `<your-org>` with the repository owner.

---

## Status

```text
Project Status: Early Development
Architecture: Distributed / GPU Worker Based
API: FastAPI
Frontend: Next.js
Inference: Diffusers + ComfyUI
Storage: S3-Compatible
Database: PostgreSQL
Queue: Redis
Containerization: Docker
Production Target: Kubernetes
```
