run docker-compose -up -d

Service	URL	Notes
Postgres	N/A	Use a DB client, host: localhost:5432, user: admin, password: admin123, db: mydatabase
pgAdmin	http://localhost:5050	Web UI for managing Postgres
Kafka	N/A	Use a Kafka client, broker: localhost:9092
Kafka UI	http://localhost:9090	Web UI for browsing Kafka topics