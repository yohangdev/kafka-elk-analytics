

Kafka & ELK Stack Basic Analytics 
===
Basic analytics with Kafka & ELK Stacks (Elasticsearch, Logstash, Kibana).

![Architecture](https://user-images.githubusercontent.com/618412/123977230-03d79700-d9e9-11eb-9ffb-9d7bda3d305a.png)


![Discover-Elastic](https://user-images.githubusercontent.com/618412/123651898-0bb30200-d856-11eb-92f8-4bd92f563b36.png)

## Quick Start

**1. Start the infrastructure:**
```bash
docker-compose up -d
```

**2. Generate sample events:**
```bash
cd service-php
composer install
php generator.php
```

**3. View analytics in Kibana:**
Access `http://localhost:5601` and log in with `elastic` / `changeme`.
