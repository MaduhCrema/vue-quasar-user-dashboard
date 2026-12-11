# User Management Dashboard

A frontend application developed as part of a technical challenge, featuring user management, authentication, and interactive data visualization.

<p align="center">
  <a href="https://maduhcrema.github.io/vue-quasar-user-dashboard">
    **Live Demo**
  </a>
</p>

## Overview

The project is a user management dashboard built with Vue 3, TypeScript, and Quasar Framework.

It provides an interface for authentication, user listing, and basic CRUD operations, alongside an interactive dashboard with charts generated from API data.

The application integrates with [ReqRes](https://reqres.in/), a mock API service used to simulate user-related operations.

## Features

- **Authentication** — Login interface with session token handling.
- **Dashboard** — Overview of user data with summary information.
- **Data Visualization** — Interactive charts using Highcharts.
- **User Management** — List, create, edit, and delete users.
- **API Integration** — HTTP requests using the native Fetch API.
- **Component-Based Architecture** — Reusable Vue components and structured pages.
- **Routing** — Navigation between authentication, dashboard, and user management views.

## Technologies

- Vue 3
- TypeScript
- Quasar Framework
- Highcharts
- Vue Router
- Vite
- ReqRes API

## Project Structure

```text
src/
├── boot/
│   └── highcharts.ts
├── components/
│   ├── EssentialLink.vue
│   ├── MyChart.vue
│   └── ...
├── layouts/
│   └── MainLayout.vue
├── pages/
│   ├── IndexPage.vue
│   ├── LoginPage.vue
│   └── UserList.vue
├── router/
│   ├── index.ts
│   └── routes.ts
└── App.vue
```

## Getting Started

### Prerequisites

- Node.js
- Yarn

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/MaduhCrema/vue-quasar-user-dashboard.git
   ```

2. Navigate to the project directory:

   ```bash
   cd vue-quasar-user-dashboard
   ```

3. Install dependencies:

   ```bash
   yarn install
   ```

### Development

Start the development server:

```bash
yarn dev
```

The application will be available at:

```text
http://localhost:9000
```

### Production Build

Generate the production build:

```bash
yarn build
```

## API and Data Persistence

The application uses ReqRes as a mock backend for authentication and user operations.

User creation, editing, and deletion are intended for demonstration purposes. Changes are not stored in a persistent application database and may be lost when the application state is reset.

## Live Demo

Explore the deployed application:

[https://maduhcrema.github.io/vue-quasar-user-dashboard](https://maduhcrema.github.io/vue-quasar-user-dashboard)

## Context

Developed as a frontend technical challenge, focusing on Vue.js application development, component organization, API integration, and interactive data visualization.
