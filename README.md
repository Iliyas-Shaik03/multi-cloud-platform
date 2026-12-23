# Multi-Cloud Platform

A platform to deploy any project to **AWS + Azure + GCP** at the same time, with cost-based hidden routing.

**Live Dashboard:** https://iliyas-shaik03.github.io/multi-cloud-platform/dashboard.html  
**Platform Home:** https://iliyas-shaik03.github.io/multi-cloud-platform/

## Author
Iliyas Ahamed

## Modules
- **Platform Home** - Overview, connected clouds, architecture, demo projects
- **Dashboard** - Real-time metrics, traffic distribution, failover, cost analysis, live traffic, topology, setup
- **Website Analyzer** - Analyze any website URL and its cloud traffic pattern
- **Deploy Center** - Deploy a project to AWS, Azure and GCP together

## How Routing Works
Each task goes to the cheapest healthy cloud:

| Task | Served By |
|---|---|
| Browse, Checkout | AWS |
| Login, Cart | Azure |
| Rating, Live Count, Recommendations | GCP |

If a cloud goes down, the next cheapest healthy cloud takes the task automatically.

## Multi-Client Live Counting
- Every Book Store visitor gets a unique client ID
- Book Store sends presence heartbeat every 3 seconds to Firebase
- Dashboard counts clients active in the last 10 seconds
- Example: 6 clients on Cart + 4 on Browse = Azure 6, AWS 4, pie 60% / 40%
- When all clients leave, Dashboard scales to zero after 10 seconds

## Features
- Real Mode and Demo Mode, clearly separated
- Failover simulation for AWS, Azure, GCP
- Cost comparison: Single cloud ₹800 vs Multi-cloud ₹0
- Scale to zero simulated policy
- Live traffic log with CSV export
- Health checks every 5 seconds
- Base paper data charts

## Tech Stack
HTML, CSS, JavaScript, Firebase Realtime Database, GitHub Pages, AWS S3, Azure Static Web Apps, GCP Cloud Storage

## Demo Project
Book Store is a separate demo project deployed through this platform.
Repo: https://github.com/Iliyas-Shaik03/bookstore-demo