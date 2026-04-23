# Frontend (Next.js 16)

Project frontend sử dụng Next.js 16, đã cấu hình `output: "standalone"` để build Docker production image nhỏ và chỉ chứa runtime cần thiết.

## Chạy local

```bash
yarn install
yarn dev
```

Ứng dụng chạy mặc định tại `http://localhost:3000`.

## Docker production (multi-stage)

### Build image

```bash
docker build -t instay-fe:latest .
```

### Run container

```bash
docker run --rm -p 3000:3000 --name instay-fe instay-fe:latest
```

### Environment variables thường dùng

```bash
docker run --rm -p 3000:3000 \
  -e NODE_ENV=production \
  -e NEXT_SERVER_ACTIONS_ENCRYPTION_KEY=<base64-key> \
  --name instay-fe instay-fe:latest
```

## Vì sao Dockerfile này nhỏ và an toàn

- Multi-stage build: tách `deps`, `builder`, `runner`, không mang dev dependencies vào production.
- `next build` với `output: "standalone"`: runtime chỉ giữ các file cần thiết (`server.js`, traced deps, static assets).
- Production image dùng `distroless` (`nonroot`): không shell/package manager, giảm bề mặt tấn công.
- Chạy non-root mặc định.
- `.dockerignore` giảm build context để build nhanh hơn và không đưa file thừa vào quá trình build.

## Gợi ý hardening thêm khi deploy

- Gắn image bằng digest (`@sha256:...`) trong CI/CD.
- Bật `readOnlyRootFilesystem`, `no-new-privileges`, giới hạn CPU/RAM ở orchestrator.
- Đặt reverse proxy (Nginx/Traefik/Cloud LB) phía trước Next.js để xử lý rate limit, buffering, TLS.
