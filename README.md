# NodeGoat Vulnerability Lab - Module 1
**Deadline:** January 14, 2026

## Work Performed
* **Environment Setup:** Configured Node.js and successfully integrated with MongoDB Atlas.
* **Cloud Security:** Implemented IP Whitelisting (0.0.0.0/0) to ensure global accessibility for the project.
* **Authentication Config:** Updated `development.js` with `authSource=admin` to manage role-based access control.
* **Vulnerability Testing:** Attempted SQL Injection login via `admin' OR '1'='1`.

## Current Status
Database connectivity is confirmed. Final record insertion is currently restricted by cloud-level admin permissions.
