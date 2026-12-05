name: Publish Docker Images

on:
  push:
    tags:
      - "backend-v*"
      - "frontend-v*"

permissions:
  contents: read

env:
  REGISTRY: ghcr.io

jobs:
  publish_backend:
    name: Build and Publish Backend Image
    if: startsWith(github.ref, 'refs/tags/backend-v')
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    env:
      IMAGE_NAME: ${{ github.repository_owner }}/ab-bookhub-backend

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7.0.1

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4.4.1

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v4.8.0
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract backend image metadata
        id: meta
        uses: docker/metadata-action@v6.2.0
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=match,pattern=backend-v(.*),group=1
          flavor: latest=true

      - name: Build and push backend image
        uses: docker/build-push-action@v7.4.0
        with:
          context: ./src/backend
          file: ./src/backend/Dockerfile.multistage-alpine-nonroot-nodev
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=backend
          cache-to: type=gha,scope=backend,mode=max

  publish_frontend:
    name: Build and Publish Frontend Image
    if: startsWith(github.ref, 'refs/tags/frontend-v')
    runs-on: ubuntu-latest

    permissions:
      contents: read
      packages: write

    env:
      IMAGE_NAME: ${{ github.repository_owner }}/ab-bookhub-frontend

    steps:
      - name: Checkout repository
        uses: actions/checkout@v7.0.1

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v4.4.1

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v4.8.0
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract frontend image metadata
        id: meta
        uses: docker/metadata-action@v6.2.0
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=match,pattern=frontend-v(.*),group=1
          flavor: latest=true

      - name: Build and push frontend image
        uses: docker/build-push-action@v7.4.0
        with:
          context: ./src/frontend
          file: ./src/frontend/Dockerfile.frontend
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=frontend
          cache-to: type=gha,scope=frontend,mode=max
