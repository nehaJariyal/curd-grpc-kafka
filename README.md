# curd-grpc-kafka

A microservices-based CRUD application built with **TypeScript**, **gRPC**, and **Apache Kafka**.

## Architecture & Services

This repository is organized into two main services:

- **`user-service/`** — Handles incoming requests and user-facing CRUD operations.
- **`userdata-store-service/`** — Manages user data storage and persistence.

## Tech Stack

- **Language:** TypeScript (94.6%), JavaScript (5.4%)
- **Communication:** gRPC
- **Messaging / Event Streaming:** Apache Kafka

## Prerequisites

Make sure you have the following installed locally:

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [npm](https://www.npmjs.com/) or Yarn
- Apache Kafka & Zookeeper (or Docker to run them locally)

## Getting Started

### 1. Clone the repository

```bash
git clone [https://github.com/nehaJariyal/curd-grpc-kafka.git](https://github.com/nehaJariyal/curd-grpc-kafka.git)
cd curd-grpc-kafka
