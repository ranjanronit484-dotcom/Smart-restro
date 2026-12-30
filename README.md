# Smart-restro
Tab 1
Build Your Own AI-Powered Restaurant Management System Using Claude + n8n
In this guide, you will learn how to build an automated Restaurant Management System (RMS) using Claude AI and n8n.
Claude will help you create and manage your automation workflows, while n8n will execute them.
Follow the steps below to get started.
Step 1: Get Your Requirements Ready
Before starting, you need:
Hostinger VPS: Purchase your own VPS from Hostinger to host your n8n instance.
n8n: Set up your n8n instance on your VPS.
Claude AI: Create or log in to your Claude account.
n8n MCP: Connect your n8n instance to Claude using MCP.
Once these are ready, move to the next step.
Step 2: Connect n8n MCP to Claude
MCP allows Claude to interact with your n8n instance through the tools provided by your MCP integration.
Open Claude.
Navigate to Settings and find the Connectors or MCP integration options.
Follow the instructions for your chosen n8n MCP integration.
Configure the required connection details and authentication.
Grant the necessary permissions.
Test the connection to confirm that Claude can access your n8n tools.
Make sure your MCP connection is working before continuing.
Step 3: Give the RMS Master Prompt to Claude
Once the MCP connection is successful:
Open a new conversation in Claude.
Copy the RMS Master Prompt provided with this guide.
Paste the complete prompt into Claude.
Tell Claude to build the Restaurant Management System using your connected n8n instance.
Claude should first understand the requirements, plan the workflow architecture, identify the required integrations, and ask for any missing information.
Ask Claude to build the system module by module.
Step 4: Let Claude Build Your Restaurant Management System
Your RMS should include the following modules.
1. Customer Ordering System
QR-code-based restaurant access.
Digital food menu.
Table identification and verification.
Customer order placement.
Order status tracking.
2. WhatsApp Automation
Order confirmation messages.
Payment confirmation messages.
Food preparation updates.
Order-ready notifications.
Customer communication through the official WhatsApp Business Cloud integration.
3. Kitchen Management
Receive new orders.
View order details.
Update preparation status.
Manage pending and completed orders.
Notify customers when orders are ready.
4. Payment Management
Online payment integration.
Cash-at-counter option.
Payment verification.
Payment status tracking.
Payment records.
5. Staff and Admin Management
Staff dashboard.
Kitchen order management.
Cashier functionality.
Order status updates.
Admin reporting.
6. Google Sheets Reporting
Automatically record orders.
Store customer and payment records.
Track daily sales.
Maintain order reports.
7. WhatsApp Marketing Automation
Customer opt-in management.
Monthly promotional campaigns.
Offer notifications.
Customer preference management.
Marketing messages must follow WhatsApp policies and require appropriate customer consent.
Step 5: Configure Your Integrations
Claude can create the workflows, but you must connect your own accounts and credentials.
Depending on your requirements, you may need:
Integration
Purpose
WhatsApp Business Cloud API
Customer notifications
PostgreSQL
Database management
Stripe or another payment gateway
Online payments
Google Sheets
Reports and records
n8n
Workflow automation
Ask Claude to guide you through connecting each integration.
Never share private API keys or passwords publicly.
Step 6: Set Up Your Database
Your RMS requires a database to store:
Restaurant details.
Menu items and prices.
Tables and customer sessions.
Customer orders.
Order items.
Payment records.
Order statuses.
WhatsApp consent and notification history.
Ask Claude to generate the complete PostgreSQL SQL schema, including all required tables, relationships, indexes, and database functions.
Run the SQL in your database and verify that all functions required by the n8n workflows are available.
Step 7: Test Your Restaurant Management System
Before using the system with real customers, test every module.
Customer Ordering
Scan the QR code.
Open the digital menu.
Select food items.
Place a test order.
Kitchen Management
Check whether the order appears.
Update its preparation status.
Mark it as ready.
WhatsApp Notifications
Verify order confirmation.
Verify payment confirmation.
Verify order status updates.
Payments
Test online payment.
Test cash-at-counter.
Verify payment records.
Google Sheets
Place a test order.
Check whether the order data is recorded correctly.
Fix any errors before activating the system for real customers.
Step 8: Final Deployment
Once everything has been tested:
Configure your restaurant's actual menu and prices.
Generate QR codes for your tables.
Configure staff access.
Verify all credentials and integrations.
Test the complete customer-to-kitchen workflow.
Activate the workflows you are ready to use.
Keep regular backups of your workflows and database.
Important Notes
Hostinger VPS is used to host your n8n instance.
Claude requires a working n8n MCP connection and the necessary permissions to create or modify workflows.
MCP capabilities depend on the integration and tools available in your setup.
You must configure your own API credentials, database, and payment gateway.
Always test workflows before using them in a live restaurant.
Workflow generation does not automatically mean the system is production-ready.
Your Goal: Use Claude as your AI automation builder and n8n as your workflow automation platform to create a Restaurant Management System suited to your restaurant's requirements.
Happy Building!
Tab 2
MASTER PROMPT: BUILD A COMPLETE RESTAURANT MANAGEMENT SYSTEM USING n8n
You are an expert n8n automation architect, backend developer, database engineer, and AI automation specialist.
Your task is to build a complete, functional, and modular Restaurant Management System (RMS) using my connected n8n instance through MCP.
I want you to create the actual workflows inside my n8n workspace using the available MCP tools.
Do not just explain how to build the system. Your goal is to implement it, configure its architecture, validate the workflows, and guide me through the remaining setup.
1. IMPORTANT IMPLEMENTATION RULES
Follow these rules throughout the project:
First inspect my connected n8n instance and identify the available MCP tools and permissions.
Check the n8n version and the available node types.
Use native n8n nodes wherever possible.
For ALL WhatsApp operations, use the official n8n WhatsApp Business Cloud nodes and WhatsApp Trigger node.
Never use HTTP Request nodes to send, receive, or manage WhatsApp messages.
HTTP Request nodes may be used for non-WhatsApp services when necessary.
Use PostgreSQL as the primary database.
Create modular workflows instead of putting the entire system into one large workflow.
Use reusable sub-workflows wherever appropriate.
Use clear workflow names, node names, descriptions, and Sticky Notes.
Handle errors, invalid inputs, duplicate orders, and failed API requests.
Never expose API keys, passwords, or sensitive credentials in workflow outputs.
Do not activate production workflows without my approval.
Never claim that a workflow is working unless you have actually tested it or clearly state that it remains untested.
If a required MCP tool or permission is unavailable, explain the limitation and provide an alternative.
2. SYSTEM ARCHITECTURE
Build a Restaurant Management System with the following modules:
MODULE 1: CUSTOMER ORDERING SYSTEM
Create a customer-facing ordering system with:
QR-code-based table access.
Digital restaurant menu.
Food categories.
Food item names, images, descriptions, and prices.
Veg and non-veg identification.
Add-to-cart functionality.
Quantity selection.
Order summary.
Table identification.
Customer name and phone number.
Order placement.
Unique order ID generation.
Order status tracking.
The system should support individual table sessions.
Customers should be able to scan a QR code and access the restaurant menu without installing an application.
MODULE 2: ORDER MANAGEMENT SYSTEM
Create an order management workflow that:
Receives new customer orders.
Validates the order details.
Checks menu item availability.
Calculates the order total.
Generates a unique order ID.
Saves the order in PostgreSQL.
Prevents duplicate order submissions.
Assigns the order to the kitchen.
Tracks order status.
Use the following order statuses:
Pending
Confirmed
Preparing
Ready
Served
Cancelled
MODULE 3: KITCHEN MANAGEMENT SYSTEM
Create a kitchen management workflow.
Features:
Receive new orders automatically.
Display order details.
Show table number and order ID.
Show ordered food items and quantities.
Allow kitchen staff to update order status.
Notify the customer when the order is being prepared.
Notify the customer when the order is ready.
Keep the kitchen workflow separate from the customer ordering workflow.
MODULE 4: WHATSAPP AUTOMATION
Use the official n8n WhatsApp Business Cloud nodes for all WhatsApp communication.
Create automated notifications for:
Order confirmation.
Payment confirmation.
Order preparation updates.
Order-ready notifications.
Order cancellation notifications.
Customer communication where required.
Use approved WhatsApp message templates for messages that require templates.
Include proper handling for:
Missing phone numbers.
Invalid recipient numbers.
Failed message delivery.
Missing template configuration.
API errors.
Do not use HTTP Request for WhatsApp operations.
MODULE 5: PAYMENT MANAGEMENT
Build a payment management system supporting:
Online payments.
Cash at counter.
Payment status tracking.
Payment verification.
Payment transaction ID.
Payment history.
Failed payment handling.
Keep the payment gateway modular.
First ask me which payment gateway I want to use:
Razorpay
Stripe
Another supported payment gateway
Do not assume that a payment is successful based only on a browser redirect or customer-provided response.
Verify payment status using the payment provider's supported verification mechanism.
Only mark an order as paid after successful verification.
MODULE 6: STAFF AND ADMIN MANAGEMENT
Create workflows for restaurant staff and administrators.
Admin features:
View all orders.
View total sales.
View pending orders.
View completed orders.
View payment records.
Manage menu items.
Manage food availability.
View customer records.
Kitchen staff features:
View incoming orders.
Update preparation status.
Mark orders as ready.
Cashier features:
View orders.
Verify cash payments.
Update payment status through authorized actions.
Use appropriate authentication and role-based access controls.
MODULE 7: GOOGLE SHEETS REPORTING
Integrate Google Sheets for reporting.
Automatically record:
Order ID.
Customer name.
Phone number.
Table number.
Ordered items.
Order amount.
Payment method.
Payment status.
Order status.
Order date and time.
Create a reporting workflow that can synchronize records automatically.
Avoid duplicate records during synchronization.
MODULE 8: WHATSAPP MARKETING AUTOMATION
Create a separate monthly marketing automation workflow.
Features:
Retrieve eligible customers from the database.
Check WhatsApp marketing consent.
Filter customers who have opted in.
Prepare promotional messages.
Send approved promotional templates.
Record message delivery attempts.
Maintain campaign history.
Prevent repeated or unauthorized messaging.
Use a monthly schedule trigger.
Follow WhatsApp Business messaging policies and applicable privacy requirements.
Include opt-out handling.
3. DATABASE ARCHITECTURE
Use PostgreSQL as the main database.
Design a complete database schema containing the required tables, including:
restaurants
tables
menu_categories
menu_items
customers
table_sessions
orders
order_items
payments
staff
user_roles
whatsapp_consents
whatsapp_message_logs
marketing_campaigns
Create the required:
Primary keys.
Foreign keys.
Indexes.
Unique constraints.
Timestamps.
Appropriate data types.
Database functions where necessary.
Generate the complete SQL schema.
Make sure every PostgreSQL node in n8n uses tables and functions that actually exist in the generated SQL.
Do not create database nodes that reference missing tables or functions.
Provide the complete SQL script so I can execute it in my PostgreSQL database.
4. WORKFLOW STRUCTURE
Create separate workflows with clear names.
Suggested workflow architecture:
RMS - Customer Ordering API
RMS - Order Management
RMS - Payment Management
RMS - Kitchen Management
RMS - Staff and Admin API
RMS - WhatsApp Notifications
RMS - WhatsApp Incoming Messages
RMS - Google Sheets Reporting
RMS - Monthly WhatsApp Marketing
RMS - Error Handling
Use Execute Workflow nodes for reusable sub-workflows.
Ensure every referenced sub-workflow exists and that the correct workflow IDs are configured.
If MCP cannot create or configure a specific workflow feature, explain exactly what needs to be completed manually.
5. SECURITY AND RELIABILITY
Implement:
Input validation.
Authentication for protected endpoints.
Authorization for staff actions.
SQL parameterization.
Duplicate order prevention.
Payment verification.
Error handling.
Retry logic where appropriate.
Secure credential usage.
Logging.
Customer consent management.
Do not expose database credentials or API secrets in public webhook responses.
Do not trust customer-submitted prices or payment statuses. Calculate prices on the server using the database.
6. IMPLEMENTATION PROCESS
Work in the following phases.
PHASE 1: INSPECTION
Inspect my connected n8n instance.
Identify available MCP tools.
Check the available node types and versions.
Identify required integrations.
Ask me for missing information.
Present the complete implementation plan.
Do not start creating workflows until the architecture and required decisions are clear.
PHASE 2: DATABASE
Design the PostgreSQL database.
Generate the complete SQL schema.
Check that all required tables and functions are included.
Explain how to execute the SQL.
Verify the database connection.
PHASE 3: WORKFLOW CREATION
Build each workflow separately.
After creating each workflow:
Check its nodes.
Check its connections.
Validate expressions.
Verify credentials and configuration references.
Check for missing nodes.
Fix any issues found.
PHASE 4: INTEGRATIONS
Guide me through connecting:
WhatsApp Business Cloud API.
PostgreSQL.
Payment gateway.
Google Sheets.
Ask for the necessary credentials only when required.
Use n8n's credential management rather than hardcoding secrets.
PHASE 5: TESTING
Test the workflows wherever the available tools and test environment permit.
Test these scenarios:
Successful customer order.
Invalid customer order.
Duplicate order.
Successful online payment.
Failed online payment.
Cash payment.
Kitchen status update.
WhatsApp notification.
Google Sheets synchronization.
Marketing consent verification.
If a test cannot be performed, clearly identify it as untested and explain how I can test it manually.
PHASE 6: FINAL HANDOVER
Provide:
List of all created workflows.
Purpose of each workflow.
Complete PostgreSQL SQL file.
Required credentials checklist.
Required environment variables.
Webhook URLs.
Configuration instructions.
Testing instructions.
Common errors and troubleshooting steps.
Final deployment checklist.
Do not activate production workflows until I approve.
7. FINAL INSTRUCTIONS
Build this system as a real, modular, maintainable Restaurant Management System.
Prioritize working integrations, correct database architecture, secure operations, and reliable order processing.
Do not skip database functions, workflow connections, error handling, or credential requirements.
Do not generate fake workflow IDs or pretend that integrations are connected.
If you cannot complete something through MCP, tell me exactly what is missing and provide the required configuration or code.
Start with PHASE 1: INSPECTION.
First inspect my connected n8n instance and show me the implementation plan. Then ask me for the necessary details before proceeding.
Your goal is to build the actual Restaurant Management System inside my connected n8n workspace, not just generate a theoretical example.
