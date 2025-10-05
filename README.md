# Docker Services (Dev + Full-Stack)

Thư mục: `/home/tcc3281/service/docker-services`

### Tổng quan
- Một bộ dịch vụ phục vụ phát triển: MongoDB, Redis, Elasticsearch, PostgreSQL, RabbitMQ, Kafka, etcd, Prometheus, Grafana và các UI đi kèm.
- Tất cả thông số quản lý qua `.env`.

### Yêu cầu
- Docker + Docker Compose plugin
- Linux: thiết lập 1 lần cho Elasticsearch (nếu chưa có):
```bash
sudo sysctl -w vm.max_map_count=262144
```

### Cấu hình qua `.env`
- Sửa `.env` để thay đổi port, phiên bản image, giới hạn RAM, tài khoản, cổng UI…
- Biến chính (tham khảo):
  - Mongo: `MONGO_VERSION`, `MONGO_PORT`, `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `MONGO_MEM_LIMIT`, `MONGO_EXPRESS_PORT`
  - Redis: `REDIS_VERSION`, `REDIS_PORT`, `REDIS_MEM_LIMIT`, `REDISINSIGHT_PORT`
  - Elasticsearch/Kibana: `ELASTIC_VERSION`, `ELASTIC_PORT`, `ELASTIC_HEAP`, `ELASTIC_MEM_LIMIT`, `KIBANA_VERSION`, `KIBANA_PORT`
  - PostgreSQL/pgAdmin: `POSTGRES_VERSION`, `POSTGRES_PORT`, `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `PGADMIN_VERSION`, `PGADMIN_PORT`, `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD`
  - RabbitMQ: `RABBITMQ_PORT`, `RABBITMQ_MANAGEMENT_PORT`
  - Kafka/Kafka UI: `KAFKA_PORT`, `KAFKA_UI_PORT`
  - etcd/etcdkeeper: `ETCD_PORT`, `ETCD_KEEPER_PORT`
  - Prometheus/Grafana: `PROMETHEUS_PORT`, `GRAFANA_PORT`, `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`
- Xem nhanh giá trị hiện tại:
```bash
make env-show
```

### Chạy DEV (toàn bộ dịch vụ)
```bash
cd /home/tcc3281/service/docker-services
# Khuyến nghị Linux lần đầu: sudo sysctl -w vm.max_map_count=262144

docker compose up -d --build
# dừng: docker compose down
# logs: docker compose logs -f --tail=100
# ps:   docker compose ps
```

### Elasticsearch plugin (analysis-icu)
- Dockerfile tùy biến tại `elasticsearch/Dockerfile` đã cài `analysis-icu`.
- Build & chạy ES + Kibana:
```bash
docker compose build elasticsearch
docker compose up -d elasticsearch kibana
```

### Truy cập dịch vụ (dùng giá trị trong `.env`)
- MongoDB: mongodb://localhost:${MONGO_PORT}
- Mongo Express (UI): http://localhost:${MONGO_EXPRESS_PORT}
- Redis: localhost:${REDIS_PORT}
- RedisInsight (UI): http://localhost:${REDISINSIGHT_PORT}
- Elasticsearch: http://localhost:${ELASTIC_PORT}
- Kibana (UI): http://localhost:${KIBANA_PORT}
- PostgreSQL: localhost:${POSTGRES_PORT} (db: ${POSTGRES_DB}, user: ${POSTGRES_USER})
- pgAdmin (UI): http://localhost:${PGADMIN_PORT} (container port 80)
- RabbitMQ (AMQP): localhost:${RABBITMQ_PORT}
- RabbitMQ Management (UI): http://localhost:${RABBITMQ_MANAGEMENT_PORT}
- Kafka (PLAINTEXT): localhost:${KAFKA_PORT}
- Kafka UI: http://localhost:${KAFKA_UI_PORT}
- etcd API: http://localhost:${ETCD_PORT}
- etcdkeeper (UI): http://localhost:${ETCD_KEEPER_PORT}
- Prometheus (UI): http://localhost:${PROMETHEUS_PORT}
- Grafana (UI): http://localhost:${GRAFANA_PORT}

### Kết nối PostgreSQL bằng psql (ví dụ)
```bash
psql "host=localhost port=${POSTGRES_PORT} dbname=${POSTGRES_DB} user=${POSTGRES_USER} password=${POSTGRES_PASSWORD}"
```
Thêm server trong pgAdmin:
- General: Name (tùy ý)
- Connection:
  - Host: `postgres` (khi chạy bằng compose) hoặc `localhost` (kết nối từ host)
  - Port: `${POSTGRES_PORT}`
  - Username: `${POSTGRES_USER}`
  - Password: `${POSTGRES_PASSWORD}`
  - Maintenance DB: `${POSTGRES_DB}`

### Dữ liệu & reset nhanh
- Dữ liệu: `./data/mongo`, `./data/redis`, `./data/elastic`, `./data/redis-insight`, `./data/postgres`, `./data/pgadmin`, `./data/kafka`, `./data/rabbitmq`, `./data/etcd`, `./data/prometheus`, `./data/grafana`
- Xóa dữ liệu dev (mất dữ liệu!):
```bash
rm -rf ./data/mongo/* ./data/redis/* ./data/elastic/* ./data/redis-insight/* \
       ./data/postgres/* ./data/pgadmin/* ./data/kafka/* ./data/rabbitmq/* \
       ./data/etcd/* ./data/prometheus/* ./data/grafana/*
```

### Lưu ý & Troubleshooting
- Không chạy đồng thời nhiều compose khác nhau gây trùng port/tên container.
- Elasticsearch yêu cầu `vm.max_map_count=262144` trên Linux.
- Mongo Express Authentication failed: thường do volume Mongo đã tồn tại nên user chưa được tạo từ `MONGO_INITDB_*`.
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
- Prometheus permission denied tại `/prometheus`:
```bash
cd /home/tcc3281/service/docker-services
docker compose down prometheus || true
sudo mkdir -p ./data/prometheus
sudo chown -R 65534:65534 ./data/prometheus
sudo chmod -R 775 ./data/prometheus
docker compose up -d prometheus
```
- Grafana data dir không ghi được (`/var/lib/grafana`):
```bash
docker compose down grafana || true
sudo mkdir -p ./data/grafana
sudo chown -R 472:472 ./data/grafana
sudo chmod -R 775 ./data/grafana
docker compose up -d grafana
```
- Kafka UI không thấy cluster: đảm bảo `kafka` container đã chạy và biến `KAFKA_UI_PORT` đã đặt.
- RabbitMQ UI mặc định guest/guest (chỉ nên dùng cho dev); đổi user trong runtime nếu cần.
