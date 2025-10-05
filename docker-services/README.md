# Docker Services (Dev + Full-Stack)

Thư mục: `/home/tcc3281/service/docker-services`

### Tổng quan
- Hai cấu hình sẵn sàng cho phát triển:
  - `docker-compose.yml` (dev, nhẹ, không UI)
  - `full-stack.yml` (đầy đủ UI để theo dõi số liệu)
- Tất cả thông số được quản lý qua `.env`.

### Yêu cầu
- Docker + Docker Compose plugin
- Linux: thiết lập 1 lần cho Elasticsearch (nếu chưa có):
```bash
sudo sysctl -w vm.max_map_count=262144
```

### Cấu hình qua `.env`
- Sửa file `.env` để thay đổi port, phiên bản image, giới hạn RAM, tài khoản, cổng UI…
- Biến chính (tham khảo):
  - Mongo: `MONGO_VERSION`, `MONGO_PORT`, `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `MONGO_MEM_LIMIT`, `MONGO_EXPRESS_PORT`
  - Redis: `REDIS_VERSION`, `REDIS_PORT`, `REDIS_MEM_LIMIT`, `REDISINSIGHT_PORT`
  - Elasticsearch/Kibana: `ELASTIC_VERSION`, `ELASTIC_PORT`, `ELASTIC_HEAP`, `ELASTIC_MEM_LIMIT`, `KIBANA_VERSION`, `KIBANA_PORT`
  - PostgreSQL/pgAdmin: `POSTGRES_VERSION`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `PGADMIN_VERSION`, `PGADMIN_PORT`, `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD`
- In nhanh giá trị hiện tại:
```bash
make env-show
```

### Chạy DEV (nhẹ, không UI)
```bash
cd /home/tcc3281/service/docker-services
# Khuyến nghị Linux lần đầu: sudo sysctl -w vm.max_map_count=262144

docker compose up -d --build
# dừng: docker compose down
# logs: docker compose logs -f --tail=100
# ps:   docker compose ps
```
Bao gồm: MongoDB, Redis, Elasticsearch.

### Chạy FULL-STACK (có UI theo dõi)
```bash
cd /home/tcc3281/service/docker-services

docker compose -f full-stack.yml up -d --build
# dừng: docker compose -f full-stack.yml down
# logs: docker compose -f full-stack.yml logs -f --tail=100
# ps:   docker compose -f full-stack.yml ps
```
Bao gồm: MongoDB + Mongo Express, Redis + RedisInsight, Elasticsearch + Kibana, PostgreSQL + pgAdmin.

### Truy cập dịch vụ (dùng giá trị trong `.env`)
- MongoDB: mongodb://localhost:${MONGO_PORT}
- Mongo Express (UI): http://localhost:${MONGO_EXPRESS_PORT}
- Redis: localhost:${REDIS_PORT}
- RedisInsight (UI): http://localhost:${REDISINSIGHT_PORT}
- Elasticsearch: http://localhost:${ELASTIC_PORT}
- Kibana (UI): http://localhost:${KIBANA_PORT}
- PostgreSQL: localhost:${POSTGRES_PORT} (db: ${POSTGRES_DB}, user: ${POSTGRES_USER})
- pgAdmin (UI): http://localhost:${PGADMIN_PORT} (container port 80)

Kết nối PostgreSQL bằng psql (ví dụ):
```bash
psql "host=localhost port=${POSTGRES_PORT} dbname=${POSTGRES_DB} user=${POSTGRES_USER} password=${POSTGRES_PASSWORD}"
```
Thêm server trong pgAdmin:
- General: Name (tùy ý)
- Connection:
  - Host: `postgres` (khi chạy `full-stack.yml`) hoặc `localhost` (kết nối từ host)
  - Port: `${POSTGRES_PORT}`
  - Username: `${POSTGRES_USER}`
  - Password: `${POSTGRES_PASSWORD}`
  - Maintenance DB: `${POSTGRES_DB}`

### Dữ liệu & reset nhanh
- Dữ liệu: `./data/mongo`, `./data/redis`, `./data/elastic`, `./data/redis-insight`, `./data/postgres`, `./data/pgadmin`
- Xóa dữ liệu dev (mất dữ liệu!):
```bash
rm -rf ./data/mongo/* ./data/redis/* ./data/elastic/* ./data/redis-insight/* ./data/postgres/* ./data/pgadmin/*
```

### Elasticsearch plugin (analysis-icu)
- Dockerfile tùy biến tại `elasticsearch/Dockerfile` có cài `analysis-icu`.
- Build & chạy:
```bash
cd /home/tcc3281/service/docker-services
docker compose build elasticsearch
docker compose up -d elasticsearch kibana
```

### Lưu ý & Troubleshooting
- Không chạy đồng thời dev và full-stack (trùng port/tên container).
- Elasticsearch yêu cầu `vm.max_map_count=262144` trên Linux.
- Mongo Express báo Authentication failed: thường do volume Mongo đã tồn tại nên user chưa được tạo từ biến `MONGO_INITDB_*`.
  - Cách 1: tạo user thủ công trong container Mongo rồi restart mongo-express.
  - Cách 2: xóa `./data/mongo/*` để init lại (dev).
- pgAdmin permission denied tại `/var/lib/pgadmin`: fix nhanh
```bash
make down || true
sudo mkdir -p ./data/pgadmin
sudo chown -R 5050:5050 ./data/pgadmin
sudo chmod -R 775 ./data/pgadmin
# hoặc: make pgadmin-fix-perms
```
