.PHONY: up down ps logs dev-up dev-down dev-ps dev-logs es-sysctl clean-dev env-show

up:
	@docker compose -f full-stack.yml up -d

down:
	@docker compose -f full-stack.yml down

ps:
	@docker compose -f full-stack.yml ps

logs:
	@docker compose -f full-stack.yml logs -f --tail=100

dev-up: es-sysctl
	@docker compose -f docker-compose.yml up -d

dev-down:
	@docker compose -f docker-compose.yml down

dev-ps:
	@docker compose -f docker-compose.yml ps

dev-logs:
	@docker compose -f docker-compose.yml logs -f --tail=100

es-sysctl:
	@sudo sysctl -w vm.max_map_count=262144 || true

clean-dev:
	rm -rf ./data/mongo/* ./data/redis/* ./data/elastic/* ./data/redis-insight/* || true
	@echo "Dev data cleared."

env-show:
	@bash -lc 'set -a; . ./.env; set +a; \
	echo "TZ=$TZ"; \
	echo "Mongo: $MONGO_VERSION, port=$MONGO_PORT, mem=$MONGO_MEM_LIMIT"; \
	echo "Redis: $REDIS_VERSION, port=$REDIS_PORT, mem=$REDIS_MEM_LIMIT"; \
	echo "Elastic: $ELASTIC_VERSION, port=$ELASTIC_PORT, heap=$ELASTIC_HEAP, mem=$ELASTIC_MEM_LIMIT"; \
	echo "UIs -> mongo-express:$MONGO_EXPRESS_PORT, redisinsight:$REDISINSIGHT_PORT, kibana:$KIBANA_PORT"; \
	echo "Postgres: $POSTGRES_VERSION, port=$POSTGRES_PORT, db=$POSTGRES_DB, user=$POSTGRES_USER"; \
	echo "pgAdmin: $PGADMIN_VERSION, port=$PGADMIN_PORT, email=$PGADMIN_DEFAULT_EMAIL"'

# Fix permissions for pgAdmin data dir
pgadmin-fix-perms:
	sudo mkdir -p ./data/pgadmin
	sudo chown -R 5050:5050 ./data/pgadmin || true
	sudo chmod -R 775 ./data/pgadmin || true
	@echo "pgAdmin data dir permissions fixed."
