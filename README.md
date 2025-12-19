# Flow Sentinel
Async API Gateway for Traffic Protection and Reliability

## Overview

Flow Sentinel is an asynchronous API gateway built in Python that sits between clients and backend services to protect upstream systems from overload, cascading failures, and unpredictable traffic patterns.

It provides rate limiting, retries, circuit breaking, and observability as a single, lightweight service, designed with real-world production tradeoffs in mind.

This project focuses on correctness, failure handling, and operational clarity rather than feature breadth.

## Core Goals

- Handle high-concurrency traffic safely using async I/O
- Protect backend services from overload and failure
- Make system behavior observable and explainable
- Demonstrate production-oriented engineering decisions

## Architecture

Flow Sentinel acts as a reverse proxy between clients and upstream services.

Request flow:

1. Client sends a request to Flow Sentinel
2. Rate limiting is applied using Redis (atomic via Lua)
3. Circuit breaker state is checked
4. Request is forwarded to the upstream service
5. Timeouts and retries are applied if needed
6. Response is returned to the client
7. Metrics and logs are emitted for observability

## Key Features

### Async Request Handling

- Built using FastAPI and async Python
- Designed to handle many concurrent requests efficiently
- Avoids blocking I/O in the request path

### Redis-Backed Rate Limiting

- Uses Redis for centralized rate limiting
- Lua scripts ensure atomic check-and-update operations
- Prevents race conditions under high concurrency
- Configurable limits per client or route

### Circuit Breaker

- Tracks upstream failures
- Opens circuit after consecutive failures
- Prevents cascading failures during upstream outages
- Automatically recovers after a cooldown period

### Timeouts and Retries

- Configurable upstream timeouts
- Retry logic with exponential backoff
- Prevents slow or stuck upstreams from exhausting resources

### Observability

- Structured JSON logging
- Prometheus-compatible metrics
- Exposes request counts, latencies, rate-limit rejections, and circuit breaker state
- Health check endpoint for readiness and liveness

## Failure Handling and Tradeoffs

- If Redis is unavailable, the gateway can be configured to fail-open to preserve availability at the cost of strict rate limiting
- Circuit breaker prioritizes upstream stability over immediate request success
- Retry limits are conservative to avoid amplifying load on degraded services

All failure decisions are documented in code and configuration to make tradeoffs explicit.



