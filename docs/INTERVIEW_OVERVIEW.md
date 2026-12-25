# MedHospi — Engineering Project Overview

This document is a concise, interview-oriented companion to the project README.

## Problem

Patients and hospital teams often lack a shared view of appointment status, doctor availability and queue progress. The platform brings patient-facing booking and hospital operations into one application.

## Main user journeys described by the project

- Patients discover hospitals, search by symptoms, book appointments and track queue progress.
- QR-based check-in connects an appointment to reception workflows.
- Doctors manage consultations, prescriptions and follow-ups.
- Reception teams manage walk-ins, check-ins and queue operations.
- Hospital administrators manage staff and operational dashboards.
- Super administrators review platform-level monitoring and audit information.

## Architecture (high-level)

```text
React + Vite client
       |
       | HTTP / Socket.IO
       v
Express API (Node.js)
       |
       +---- MongoDB / Mongoose
       |
       +---- Background workers and scheduled tasks
       |
       +---- Realtime queue updates (Socket.IO)
```

The repository's package manifests confirm React, Vite, Express, Mongoose and Socket.IO dependencies. Consult the implementation before describing individual service boundaries in detail.

## Engineering topics to be ready to explain

1. Appointment lifecycle and prevention of duplicate bookings.
2. Queue-position and estimated-wait-time calculation.
3. Socket.IO room/event design and reconnect behaviour.
4. Authentication versus role-based authorization.
5. MongoDB indexes and query patterns for appointment/queue lookups.
6. QR token generation, expiry and server-side validation.
7. Failure handling when a realtime connection or background worker is unavailable.
8. Protection of patient records and auditability of sensitive actions.

## Verification checklist before a live demo

- Run the backend smoke and system test scripts.
- Run the frontend lint and production build.
- Verify role permissions with separate patient, doctor, receptionist and admin accounts.
- Test appointment cancellation, rescheduling and concurrent booking scenarios.
- Confirm queue updates after reconnecting a client.
- Use synthetic demo data only; never expose real patient information in screenshots or logs.

## Accuracy note

Feature descriptions in the main README are project documentation. Treat capacity figures and performance claims as targets unless backed by reproducible load-test results. Do not describe the system as production-certified or clinically validated without independent evidence.
