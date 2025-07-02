

# 🧠 NormalHuman – AI-Powered Email Client

NormalHuman is a full-stack, AI-powered email client built with **Next.js 14** and deployed on **Vercel**. This project combines modern web development technologies with advanced AI and subscription functionality to deliver a seamless, intelligent email experience.

The app supports user authentication, dynamic email generation, premium feature gating, and real-time payment handling using **Stripe**. AI capabilities are powered by the **OpenAI API**, and search functionality is enhanced with **Pinecone** for vector similarity.

---

## ⚙️ Tech Stack

A combination of powerful modern tools and frameworks:

* **Frontend**: Next.js 14, React, TypeScript, Tailwind CSS
* **Authentication**: Clerk
* **Database & ORM**: PostgreSQL, Prisma ORM, Neon Serverless
* **Payments**: Stripe (including webhooks)
* **AI Integration**: OpenAI API, OpenAI Edge functions
* **Search & Vector Embeddings**: Pinecone
* **File Storage**: AWS SDK (S3)
* **State Management**: @tanstack/react-query
* **Utilities**: Axios, clsx, tailwind-merge

---

## 🚀 Features

* AI-generated email drafts using OpenAI
* Authenticated user flow with Clerk
* Tiered access via Stripe-powered subscriptions
* Vector-based semantic search with Pinecone
* Fully responsive UI styled with Tailwind CSS
* Optimized serverless architecture on Vercel

---

## 🛠️ Development Setup

To run the project locally:

```bash
git clone https://github.com/JasperMunene/normalhuman.git
cd normalhuman
npm install
```

Ensure you have **Node.js v13.4.19 or higher** installed.

Create a `.env` file at the project root and configure the necessary environment variables for:

* Clerk
* Aurinko
* OpenAI
* Pinecone
* Database connection

Then, start the development server:

```bash
npm run dev
```

The app will be live at [http://localhost:3000](http://localhost:3000).

---

## 📦 Deployment

The app is deployed on **Vercel**, utilizing serverless functions and edge runtime where appropriate for optimal performance and scalability.

