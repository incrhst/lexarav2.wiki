# IP Management System

I need a web application to manage Intellectual Property (IP) applications through their lifecycle, from submission to registration. The system should handle three types of IP applications: trademarks, copyrights, and patents. For this MVP, we'll focus on trademark applications and the core gazette functionality.

## Core Features

### 1. Application Management

* Allow users to submit new trademark applications with the following fields:
  - Applicant Information (name, address, country, contact details)
  - Trademark Details (name, description, logo upload)
  - Goods/Services Classification
  - Use Status (in use/intent to use)
  - Territory Information
  - Filing Information (date, number)

* Applications should progress through these states:
  - Submitted
  - Under Review
  - Published
  - Opposed (if opposition received)
  - Allowed
  - Registered
  - Rejected

### 2. Gazette Interface

* Public-facing interface to view published applications
* Search functionality with filters for:
  - Application type (trademark/copyright/patent)
  - Status
  - Publication date
  - Applicant name
* Display applications in a paginated list with 20 items per page
* Each application should show:
  - Application basic details
  - Current status
  - Opposition period (if applicable)
  - Registration details (if registered)

### 3. Opposition Management

* Allow public users to submit oppositions against published applications
* Opposition form should capture:
  - Opponent's name
  - Reason for opposition
  - Supporting evidence (file uploads)
* Track opposition status (submitted/pending/approved/rejected)

### 4. Admin Dashboard

* Secure admin interface with:
  - Application review and status updates
  - Opposition management
  - User management
  - Basic reporting

## Technical Requirements

1. Frontend:
   * Use React with Tailwind CSS for styling
   * Responsive design that works on mobile and desktop
   * Clean, professional interface with the following pages:
     - Home/Dashboard
     - Application submission form
     - Application details view
     - Gazette search/browse
     - Opposition submission form
     - Admin dashboard

2. Backend:
   * RESTful API with the following endpoints:
     - /applications (GET, POST)
     - /applications/{id} (GET, PUT)
     - /gazette (GET)
     - /oppositions (POST)
     - /admin/applications/{id}/status (PUT)

3. Database:
   * Store application data with proper relationships
   * Track application status changes
   * Maintain opposition records
   * Support document attachments

4. Authentication:
   * Role-based access control with these user types:
     - Public (can view gazette and submit oppositions)
     - Applicant (can submit and track applications)
     - Admin (full system access)
   * Secure login system
   * JWT-based authentication

## Design Guidelines

* Use a clean, professional color scheme
* Ensure good typography and spacing
* Make forms clear and easy to use
* Show clear status indicators for applications
* Include helpful validation messages
* Implement responsive tables for data display

## MVP Scope

For the initial version, focus on:
1. Trademark application submission and management
2. Basic gazette functionality
3. Simple opposition submission
4. Essential admin features

### Excluded from MVP
- Complex workflows
- Payment integration
- Document generation
- Email notifications
- Statistics and reporting

## User Flow

1. Applicant:
   * Registers/logs in
   * Submits trademark application
   * Tracks application status
   * Views opposition details if received

2. Public User:
   * Browses gazette
   * Searches for applications
   * Submits oppositions
   * Tracks opposition status

3. Admin:
   * Reviews applications
   * Updates application status
   * Manages oppositions
   * Handles user management

## Data Models

### Application
```typescript
interface Application {
  id: string;
  applicantName: string;
  applicantAddress: string;
  applicantCountry: string;
  contactPhone: string;
  contactEmail: string;
  applicationType: 'trademark' | 'copyright' | 'patent';
  status: 'submitted' | 'underReview' | 'published' | 'opposed' | 'allowed' | 'registered' | 'rejected';
  filingDate: Date;
  filingNumber: string;
  // Trademark specific fields
  trademarkName?: string;
  trademarkDescription?: string;
  goodsServicesClass?: string[];
  logoUrl?: string;
  useStatus?: 'inUse' | 'intentToUse';
  territory?: string[];
}
```

### Opposition
```typescript
interface Opposition {
  id: string;
  applicationId: string;
  opponentName: string;
  reason: string;
  status: 'submitted' | 'pending' | 'approved' | 'rejected';
  submissionDate: Date;
  evidence: string[];
}
```

## Additional Notes

* All forms should have proper validation
* Include loading states for async operations
* Implement error handling throughout
* Add confirmation dialogs for important actions
* Include a basic help/documentation section
* Ensure all data operations are atomic