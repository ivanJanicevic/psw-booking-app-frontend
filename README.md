# GuideFlow - Adventure Tourism Platform

A comprehensive web application for adventure tourism management, built with Angular. GuideFlow enables tour authors to create and manage tours, allows tourists to discover and purchase adventures, and provides tools for tour execution with GPS tracking and encounter management.
<img width="1898" height="796" alt="379076055-58ec93ba-2021-489e-ac77-f0f14289d626" src="https://github.com/user-attachments/assets/92e24414-2b9c-441e-9f90-bf84d4c5ef4c" />

## Features

- **Tour Management**: Create, edit, and manage adventure tours with checkpoints, equipment requirements, and encounter points
- **Marketplace**: Browse and purchase individual tours or tour bundles with shopping cart functionality
- **Tour Execution**: Real-time GPS tracking, position simulation, and interactive encounter execution
- **Blog System**: Community blog for sharing experiences and articles
- **Club Management**: Organize and manage adventure clubs with member dashboards
- **User Administration**: Profile management, equipment tracking, and role-based access control
- **Problem Reporting**: System for reporting and tracking issues during tour execution
- **Notifications**: Real-time notifications for tour updates and system events

## Technology Stack

- **Frontend**: Angular 16.2.12
- **UI Framework**: Angular Material 16.2.12
- **Maps**: Leaflet 1.9.4 with Leaflet Routing Machine
- **Authentication**: JWT-based authentication with Auth0 Angular JWT
- **Icons**: Font Awesome 6.6.0
- **Markdown**: ngx-markdown for content rendering

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn package manager

### Installation

1. Navigate to the Explorer directory:
```bash
cd Explorer
```

2. Install dependencies:
```bash
npm install
```

3. Configure environment variables in `src/env/environment.ts`:
```typescript
export const environment = {
  production: false,
  apiHost: 'https://localhost:44333/api/',
  webRootHost: 'https://localhost:44333/'
};
```

### Development

Run the development server:
```bash
npm start
# or
ng serve
```

Navigate to `http://localhost:4200/` in your browser.

### Build

Build for production:
```bash
npm run build
# or
ng build
```

The build artifacts will be stored in the `dist/` directory.

### Testing

Run unit tests:
```bash
npm test
# or
ng test
```

### Preview
<p>
<img width="32.5%" height="909" alt="507948878-20fe7efb-82c2-4fc0-8891-3c945122bb73" src="https://github.com/user-attachments/assets/694a12dc-fdb5-4bd2-b215-2f2f21c4d44e" />
<img width="34%" height="909" alt="507948728-1207a39c-2191-4369-91d6-c406222171e3" src="https://github.com/user-attachments/assets/a45df7eb-e16e-459e-9ec6-6d81a16b5bcf" />
<img width="32.5%" height="909" alt="507952796-dbc69a26-c0e6-4f24-9fe7-5ffb95a61d1b" src="https://github.com/user-attachments/assets/df9785ef-290f-46be-ac9e-a95c7bc02cb4" />
</p>
