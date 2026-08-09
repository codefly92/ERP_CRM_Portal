# ERP_CRM_Portal
A full-stack ERP and CRM portal with Node.js and React.

# ERP CRM Operations Portal

## Project Overview
This project is a full-stack ERP and CRM portal designed to streamline customer relationship management and inventory operations.

## Tech Stack
- **Frontend:** React (with a responsive admin interface)
- **Backend:** Node.js and Express/NestJS (REST APIs)
- **Database:** PostgreSQL/MySQL
- **Deployment:** Hosted on Lovable (both frontend and backend)

## Setup Instructions
1. **Clone the Repository:** `git clone [your-repo-link]`
2. **Install Dependencies:**  
   - Backend: `cd backend && npm install`  
   - Frontend: `cd frontend && npm install`
3. **Environment Variables:** Create a `.env` file with necessary keys.
4. **Run the Application:**  
   - Backend: `npm run start`  
   - Frontend: `npm start`

## Deployment Instructions
Hosted on Lovable. To redeploy, push to the main branch and Lovable auto-deploys.

## Test Credentials
- **Admin:** admin@test.com / admin123
- **Sales:** sales@test.com / sales123
- **Warehouse:** warehouse@test.com / warehouse123
- **Accounts:** accounts@test.com / accounts123

## API Documentation
Postman collection available in the repo: `ERP_CRM_Postman_Collection.json`

## Architecture
- **Frontend:** React providing a clean UI.
- **Backend:** Node.js/Express handling REST APIs.
- **DB:** PostgreSQL with entities for customers, products, and sales challans.
- **Deployment:** Lovable (frontend + backend), Supabase/Neon for DB.

## Known Limitations
- No Docker setup.
- No GitHub Actions CI/CD.
- AWS skipped in favor of Lovable hosting.
- Invoice export not implemented.
- Product image upload skipped.

