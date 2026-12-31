# Service Request & Offers Marketplace

> Portfolio documentation only. The source code is proprietary and is not published. Client names, data and configuration are intentionally omitted.

## 1. Project Overview

A two-sided marketplace: customers publish service or product requests, registered companies receive them and respond with offers, and administrators manage the whole lifecycle.

## 2. Business Purpose

Turn unstructured quote-seeking into a managed workflow with company subscriptions and quality control.

## 3. Main Features

- Separate customer and company accounts with OTP authentication
- Requests with attachments, assignments and offer versions
- Packages, subscriptions, manual renewals and payment records with a simulated gateway
- Ratings, reviews and abuse reports
- Real-time status updates, push and in-app notifications, broadcasts
- AI-assisted search using Google Gemini
- Policy acceptance tracking, account deletion and app version control

## 4. Technical Architecture

- API-first Laravel application with a custom admin panel
- Controllers delegating to focused domain services
- Real-time domain events over Pusher and a custom FCM notification channel
- Queued push broadcasts

## 5. Technologies Used

PHP 8.2, Laravel 12, Sanctum, Spatie Permission, Pusher, Firebase Cloud Messaging, Google Gemini API, Scramble and Scalar API docs, Yajra DataTables, Tailwind CSS 4, Vite, Cloudflare R2, MySQL

## 6. Backend Responsibilities

- REST API design and documentation
- Request, offer and subscription state workflows
- Concurrency control with row locking and transactions
- Audit logging and security configuration checks

## 7. Frontend Responsibilities

- Admin panel in Blade and Tailwind CSS, Arabic and English
- Landing page

## 8. Admin Dashboard

- Companies, customers, requests, offers, packages, payments and ratings
- Staff roles, audit logs, reports, broadcasts and settings

## 9. API Integration

- Documented REST API for mobile clients
- Pusher, FCM and Gemini integrations

## 10. Key Technical Challenges & Solutions

| Challenge | Solution |
|---|---|
| Concurrent actions on the same offer or subscription | Row-level locking inside database transactions |
| Keeping both parties informed | Event-driven real-time updates combined with push and stored notifications |
| A large API surface | Automatically generated, browsable documentation |

## 11. My Role & Responsibilities

Full-stack developer:

- Backend design and implementation in Laravel
- Database modelling
- Admin dashboard development
- Frontend implementation and integration

## 12. Key Engineering Achievements

- Complete two-sided workflow built API-first
- Strong transactional integrity
- Auditable administration
