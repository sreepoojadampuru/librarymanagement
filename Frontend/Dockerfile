version: '3.8'

services:
  db:
    image: mysql:8.0
    container_name: library-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: Sreepooja@2005
      MYSQL_DATABASE: library
    ports:
      - "3307:3306"   # Host:Container mapping
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  backend:
    image: library-backend
    build:
      context: ./Backend/Library
      dockerfile: Dockerfile
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://db:3306/library
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: Sreepooja@2005
    depends_on:
      db:
        condition: service_healthy
