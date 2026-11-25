# moodmensalon

Project Title: Professional Barber Booking & Management System (PWA)

1. Core Objective: Build a high-end, responsive web application for a barber shop. The app must serve two types of users: Clients (for booking) and Admin (for schedule management).

2. Services & Business Logic: The system must handle 3 specific services with different durations:

Premium Haircut: 60 minutes.

Standard Haircut: 45 minutes.

Beard Trim: 15 minutes.

Conflict Prevention: The booking system must automatically calculate the end time based on the service selected and hide/block slots that overlap with existing appointments or outside working hours.

3. User Authentication & Security (CRITICAL):

Registration: Users sign up with Full Name, Email, and Phone Number.

OTP Verification: Upon signup, send a 6-digit verification code to the user's email. Access is granted only after verification.

Login: Secure login via Email and Password/OTP.

Roles: * User: Can only see and manage their own profile and bookings.

Admin: Full access to the master calendar and all client data.

4. User Dashboards:

Client View: A minimalist dashboard showing "My Next Appointment" and a "Book Now" button using modern cards (Purple/Navy accents).

Admin View: A Master Calendar Region (Monthly/Weekly/Daily).

Display all appointments with client names and service types.

Color-code events by service.

Enable Drag-and-Drop to reschedule.

"Block Time" feature for breaks/personal time.

5. Design & UI/UX:

Theme: Professional Tech / TemplateMonster style.

Colors: Deep Navy Blue (#001f3f), White, and soft Purple accents for numbers/icons.

Responsiveness: Must be a Progressive Web App (PWA) that works perfectly on both Android and iOS browsers.

6. Technical Data Model:

USERS: id, name, email, phone, is_verified, role (admin/client).

SERVICES: id, name, duration, price.

APPOINTMENTS: id, user_id, service_id, start_date, end_date, status.

WORK_HOURS: day_of_week, start_time, end_time.

This project was built with [Lovable](https://lovable.dev).

**Live app**: https://moodmensalon.lovable.app

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/de5db8a6-93b2-4048-aff8-faa6a53cddf1).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
