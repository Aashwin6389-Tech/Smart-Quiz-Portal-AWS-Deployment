# AWS Architecture – Smart Quiz Portal

## Application Architecture

1. User accesses the application through a web browser.
2. Frontend is built using React and Vite.
3. Nginx serves the frontend on the EC2 instance.
4. Nginx forwards API requests to the Node.js and Express backend.
5. MongoDB Atlas stores application data.

## AWS Infrastructure

- Amazon EC2 – Application hosting
- Amazon VPC – Network isolation
- Security Groups – Network access control
- Amazon S3 – Object storage bucket created
- S3 VPC Endpoint – Private connectivity to S3

## Application Flow

Browser → Nginx → React Frontend

Browser → Nginx → Express Backend → MongoDB Atlas
