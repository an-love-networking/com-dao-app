## COMDAO BACKEND RESTFUL API
- To use the api:
  - Create a PayOS account and get CLIENT_ID, API_KEY and CHECKSUM_KEY
  - Create a Brevo account and get the app password
  - Create a 256+ bit key string
And then fill in these fields accordingly
```bash
POSTGRES_USER=
POSTGRES_PASSWORD=
POSTGRES_DB=
POSTGRES_URL=

ADMIN_USERNAME=
ADMIN_PASSWORD=
ADMIN_NAME=
ADMIN_EMAIL=
ADMIN_PHONE=

HASHING_SECRET=

MINIO_URL=
MINIO_USER=
MINIO_PASSWORD=
MINIO_BUCKETS=

BACKEND_URL=
S3_URL=

BREVO_APP_PASSWORD=
FROM_EMAIL=

PAYOS_CLIENT_ID=
PAYOS_API_KEY=
PAYOS_CHECKSUM_KEY=
```

## How to run
- Requirement: install docker desktop
- Command: docker compose up
- Stop: docker compose down

### And then you're done, happy doing things

Credit:
- Code: @an-love-networking
- API structure designing: @an-love-networking, @dungevans, @le-thanh-01
- Fine-tuning and documenting: @an-love-networking
