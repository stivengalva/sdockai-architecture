# Sdockai — Multi-tenant E-commerce SaaS (Architecture Case Study)

**Live platform:** [sdockai.com](https://sdockai.com)

> Production code is private; this repository documents the architecture.

## The problem

Small and mid-sized merchants need a complete online store — catalog, checkout, payments, and customer communication — without hiring a development team or giving up a percentage of every sale. Most store builders either lock merchants into high transaction fees or leave them to stitch together payments, themes, and customer support on their own.

Sdockai solves this as a multi-tenant e-commerce SaaS: each merchant gets their own store, their own data, and their own storefront, while the platform handles subscriptions, payments, and AI-assisted customer communication.

## Architecture

### Multi-tenancy
- Laravel/PHP application with **database-per-tenant** isolation: every merchant store runs on its own MySQL database, keeping tenant data fully separated.
- Central platform database manages tenants, plans, and billing state.

### Storefronts
- **10 storefront themes** merchants can apply to their store.
- Per-tenant configuration for branding, catalog, and store settings.

### Plans and billing
- Subscription plans from **$29 to $999** with **0% commission** on merchant sales.
- **Stripe Billing/Checkout** and **PayPal** live payments.
- Webhook-driven subscription lifecycle: trial, activation, renewal, payment failure, cancellation, and plan changes are reconciled from Stripe/PayPal events instead of trusting client-side state.

### AI voice agents and messaging
- AI voice agents that answer calls and book appointments for merchants.
- Orchestration with **GoHighLevel + n8n + Vapi** for call handling, workflows, and follow-ups.
- **A2P 10DLC** registration for compliant business SMS messaging.

## Technical decisions

- **Database-per-tenant over shared tables:** stronger data isolation, per-merchant backups/restores, and no risk of cross-tenant data leaks from a missing scope clause.
- **Webhooks as the source of truth for billing:** subscription state is derived from verified Stripe/PayPal events, with idempotent handlers so duplicate deliveries never double-provision a store.
- **Two payment providers:** Stripe for cards and subscriptions, PayPal for merchants whose customers prefer it — both in live mode.
- **AI agents as a platform feature, not an add-on script:** voice agents are wired into the same tenant model, so each store's agent answers with that store's context and books into that store's calendar.
- **Compliance built in:** A2P 10DLC registration handled at the platform level so merchants can send SMS without navigating carrier registration alone.

## Stack

PHP/Laravel · MySQL (per-tenant) · Stripe Billing/Checkout · PayPal · GoHighLevel · n8n · Vapi · A2P 10DLC

## About this repository

This is an architecture case study of a production platform built and operated by [Stiven Galva](https://github.com/stivengalva), Founder of Galva Global Holdings LLC. Production code is private; this repository documents the architecture.

Live: [sdockai.com](https://sdockai.com)
