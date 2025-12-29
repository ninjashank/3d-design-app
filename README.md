# 3D Design App

A cross-platform application that converts hand-drawn designs or uploaded images into 3D models with material selection, color customization, and building instructions.

## Project Structure

```
.
├── frontend/          # React Native with Expo (iOS, Android, Web)
├── backend/           # FastAPI backend with ML services
├── ml-pipeline/       # ML models and processing scripts
├── database/          # Database schemas and migrations
└── docs/              # Documentation
```

## Tech Stack

- **Frontend**: React Native + Expo, Three.js, React Native Skia
- **Backend**: FastAPI (Python), PostgreSQL, Redis
- **ML/AI**: PyTorch, OpenCV, OpenAI API
- **Storage**: AWS S3 / Cloudflare R2
- **3D Formats**: GLTF/GLB, STL, OBJ

## Getting Started

See individual README files in each directory for setup instructions.

## Development Phases

1. ✅ Phase 1: MVP with basic drawing, upload, and simple 3D conversion
2. Phase 2: Material selection and color customization
3. Phase 3: Instruction generation and simplification options
4. Phase 4: Advanced features (AR preview, sharing, community)

