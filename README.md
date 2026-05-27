# APS CAD Dashboard (SOC Operations)

## Overview

This project is a live, web-based Computer Aided Dispatch (CAD) dashboard designed for Security Operations Center (SOC) use within All Pro Security.

The system provides real-time operational awareness for:
- Dispatchers (primary users)
- Field Supervisors (view-only safety oversight)
- Administrative leadership (future analytics use)

The dashboard is NOT a replacement for TrackTik (TT).  
Instead, it acts as a **visibility and safety layer** on top of TT.

---

## Core Purpose

This system answers three key operational questions:

1. What is happening right now?
2. Who is where and doing what?
3. What needs attention or intervention?

---

## User Roles

### Dispatcher (SOC - Desktop)

Primary control role.

Capabilities:
- View all active units and incidents
- Monitor status timers and alerts
- Assign and manage operational tasks
- View safety acknowledgments from supervisors

---

### Field Supervisor (Mobile - View Mode Only)

Read-only operational awareness with limited interaction.

Capabilities:
- View assigned units and active alerts
- Respond to safety alerts (acknowledgment only)
- Submit status confirmations and notes
- Trigger escalation back to dispatch if needed

Limitations:
- Cannot edit assignments
- Cannot change unit statuses
- Cannot modify incidents

---

### Mobile Patrol Officers

Not users of this system.

- All operational interaction is handled via TrackTik (TT)
- CAD reflects status, not control

---

## Key Features

### Live Unit Tracking
- Call signs dynamically generated
- Status visibility (On Site, En Route, Available, etc.)
- Time-in-status tracking

### Alert System
- Automatic escalation based on time thresholds
- Visual indicators (normal → warning → critical)
- Exception-based monitoring

### Safety Check System
- Triggered when units exceed safety thresholds
- Supervisor can acknowledge and reset timer
- All actions logged for dispatcher visibility

### Patrol Monitoring
- Route progress visualization
- Stop-level tracking (completed / en route / overdue)

### Incident Feed
- Active call queue with priority levels (P1–P4)
- Time tracking on incidents
- Dispatcher interaction tools

---

## Technology Stack

### Frontend
- HTML / CSS / JavaScript
- Hosted via Cloudflare Pages
- Source controlled via GitHub

### Backend (Serverless)
- Cloudflare Workers
- Cloudflare KV (Key-Value storage)

### Version Control
- GitHub repository
- Automatic deployment via Cloudflare Pages

---

## Architecture
