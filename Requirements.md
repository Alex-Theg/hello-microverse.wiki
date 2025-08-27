# **Hello Microverse – Revised Requirements Specification**

**Document Version:** 2.0  
**Goal:** Learn modern microservices design, orchestration, observability, and deployment, with progressively increasing complexity.

---

## **1. Purpose**

This project is **not** about building a production app.  
It is a **hands-on exercise** to:
- Practice **microservice architecture fundamentals**.
- Gain experience with **service boundaries, async events, and orchestration**.
- Learn **observability, retries, idempotency, and circuit breaking** in a controlled environment.
- Explore **language trade-offs** by implementing the same spec in two stacks:
    1. **Rust or C++** → low-level, explicit control.
    2. **TypeScript** → fast iteration, ecosystem breadth.

---

## **2. Learning Objectives**

| Area | What You’ll Practice | Why It Matters |
|------|-----------------------|---------------|
| **Service Boundaries** | Define clear ownership & APIs per service | Avoid coupling & enable scaling |
| **API Gateway + Auth** | JWT-based auth, routing, rate limits | Secure, controlled entry point |
| **Orchestration** | Coordinate multiple services synchronously | Understand sagas & partial failures |
| **Event-Driven Design** | Publish/consume domain events | Build async, loosely coupled systems |
| **Resilience** | Timeouts, retries, idempotency, DLQs | Avoid cascading failures |
| **Observability** | Distributed tracing, logs, metrics | Debugging distributed systems |
| **Multi-language Portability** | Implement in Rust/C++ and TS | Broaden stack skills |

---

## **3. Scope**

A simulated “greeting generation platform” where:
- Users can be created with language preferences.
- Greetings are generated from templates.
- Optionally translated via an unreliable external stub.
- Greetings are stored and retrievable.
- Events are published for downstream consumers.

---

## **4. System Components**

| Service | Description | Phase |
|---------|------------|-------|
| **API Gateway** | Routes, validates JWTs, sets request IDs | **Phase 2** |
| **Auth** | Issues JWTs, exposes JWKS | **Phase 2** |
| **Identity** | Manages users | **Phase 1** |
| **Template** | Manages templates | **Phase 1** |
| **Greeting Store** | Persists greetings | **Phase 1** |
| **Greeter Orchestrator** | Coordinates greeting creation | **Phase 2** |
| **Notifier** | Listens for events, simulates notifications | **Phase 3** |
| **Audit** | Records all domain events | **Phase 3** |
| **Translator Stub** | External flaky API | **Phase 3** |

---

## **5. Functional Requirements**

### **Phase 1 — Core CRUD & Persistence**
- Users:
    - `POST /users`
    - `GET /users/{id}`
- Templates:
    - `POST /templates`
    - `GET /templates/{id}`
- Greetings:
    - `POST /greetings` (sync: no translation)
    - `GET /greetings/{id}`

### **Phase 2 — Orchestration, Auth, Idempotency**
- Introduce JWTs via Auth + Gateway.
- Orchestrator handles greeting creation flow.
- Add `Idempotency-Key` to `POST /greetings`.

### **Phase 3 — Events, Translator, Observability**
- Add Translator stub with injected failures.
- Implement `greeting.created` event and consume it in Notifier + Audit.
- Add OpenTelemetry tracing and Prometheus metrics.

### **Phase 4 — Advanced (Optional)**
- Circuit breakers, retries, DLQs.
- Kubernetes deployments.
- Canary or rolling updates.
- gRPC migration for internal calls.

---

## **6. Non-Functional Requirements**

### **Prioritized Targets**
- **P50 latency:** ≤ 500ms (non-translated), ≤ 900ms (translated)
- **Idempotency guarantee:** ≤ 24h window
- **Traceability:** 100% requests produce `trace_id`
- **Resilience:** Services must gracefully handle translator downtime.

---

## **7. Data & Events**

### **Data Models**
**Users**
```json
{
  "id": "uuid",
  "email": "string",
  "preferred_language": "string",
  "created_at": "timestamp"
}
````

**Templates**

```json
{
  "id": "uuid",
  "name": "string",
  "body": "string",
  "version": "integer",
  "active": "boolean",
  "created_at": "timestamp"
}
```

**Greetings**

```json
{
  "id": "uuid",
  "user_id": "uuid",
  "template_id": "uuid",
  "language": "string",
  "text": "string",
  "status": "DELIVERABLE | FAILED",
  "created_at": "timestamp",
  "idem_key": "string"
}
```

### **Domain Events**

**Greeting Created**

```json
{
  "eventId": "uuid",
  "occurredAt": "2025-08-26T14:03:00Z",
  "greeting": {
    "id": "uuid",
    "userId": "uuid",
    "templateId": "uuid",
    "language": "es",
    "text": "Hola, Alex",
    "status": "DELIVERABLE"
  },
  "traceId": "uuid"
}
```

---

## **8. Deployment Requirements**

* **Local-first**: Docker Compose with one command `make up`.
* **Infra**: Postgres, Redis, NATS/Rabbit, Jaeger, Prometheus.
* **CI Light**: Unit tests + schema validation; defer full CI/CD until later phases.

---

## **9. Success Criteria**

* Phase 1 endpoints CRUD successfully.
* Phase 2 orchestrates greeting creation + auth.
* Phase 3 produces observable traces, events, retries, and error handling.
* Phase 4 (optional) adds advanced reliability patterns.

---
