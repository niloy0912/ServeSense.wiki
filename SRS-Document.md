# Project Title: Restaurant Dashboard Features (Owner/Manager View)
_NOTE: SRS DOC IS NOT COMPLETE_

## Introduction

**1.1 Purpose:**

This project's purpose is to build a reliable and efficient software system that helps restaurant owners and managers handle the daily tasks . It will keep track of sales accurately, simplify managing reservations with real-time updates on table availability, and provide live updates on orders. The system will also provide the facilities  to update the menu, manage staff's schedules and roles, and keep an eye on inventory to avoid running out of stock. By bringing all these features together, the software will make running a restaurant easier, help managers make smarter decisions, and create a better experience for customers.

**1.2 Intended Audience:**

1. Restaurant Owner
2. Restaurant Managers
3.Stuff members
4. Business Analysts
5. IT and Support Teams

**1.3 Intended Use**

The Restaurant Management Dashboard is designed to make running a restaurant easier and more organized. It brings all the important tasks into one simple system, so restaurant owners, managers, and staff can focus more on serving customers and less on paperwork or confusion.

With this software, users can:
* Keep track of how much the restaurant is earning every day, week, or month.
* Manage reservations easily; see who’s coming, update bookings, or cancel if needed.
* Check the current status of tables; know which ones are free, reserved, or occupied in real-time.
* Follow customer orders as they move from the kitchen to the table or for delivery.
* Update the menu anytime; add new dishes, change prices, or highlight best-sellers.
* See reports and charts that show what’s selling well and when the restaurant is busiest.
* View staff profiles, assign tasks, and keep an eye on attendance.
* Get alerts when ingredients are running low, about to expire, or need to be restocked.

**1.4 Product Scope**

The Restaurant Management Dashboard is a web-based software system aimed at streamlining key restaurant activities. It centralizes management of reservations, orders, tables, menus, staff, and sales analytics into a unified system. By enabling real-time data visualization and intuitive controls, the system will empower restaurant managers to make quick, informed decisions and optimize workflows. The key business goals are:
* Improved efficiency
* Reduced manual errors
* Better customer experience
* Higher profit margins via data-driven decisions

**1.5 Risk Definitions**

Risks involved in this system include:
* System Failure Risk: Dashboard may become inaccessible during peak hours if scalability isn’t properly implemented.
* Data Breach Risk: Customer or financial data could be exposed without robust access control and encryption.
* Connectivity Risk: As a web-based system, real-time updates are dependent on reliable internet connectivity.
* User Adoption Risk: Staff may struggle to use the system if it's not intuitive.
* Third-party Service Failure: API or integration services like SMS/email may be unreliable or unavailable.
* Inaccurate Reporting: Bugs in analytics modules may result in false business insights.


## Overall Description

**2.1 Product Perspective**

The dashboard is a new standalone system but can integrate with existing POS systems or third-party services like SMS/email providers. It operates in a client-server environment with a web frontend (HTML, CSS, JavaScript) and a backend (Django) interfacing with a relational database (MySQL).

**2.2 Product Functions**

The main features of the system include:
* Sales Monitoring
* Reservation Handling
* Real-Time Table Layout
* Order Progress Tracking
* Menu Management
* Analytics Reporting
* Staff Role & Shift Management
* Inventory Tracking & Alerts

Each module is interconnected to reflect real-time changes across the system.

**2.3 User Classes and Characteristics**

| User Class       | Description |
|------------------|-------------|
| **Owner/Manager** | Full access; needs operational and financial insights |
| **Chef/Kitchen Staff** | Access to live order view only |
| **Waiters/Service Staff** | Access to tables and order input |
| **Admin/Support** | Full system access and configuration |

---

**2.4 Operating Environment**

The Restaurant Management Dashboard will run on desktop computers, laptops, and tablets. It will support common operating systems like Windows 10+, macOS, and latest Linux distributions.
The system is web-based and works best on contemporary browsers such as Google Chrome, Firefox, Edge, or Safari. An internet connection is required for cloud syncing and real-time updating.
The backend will run on a standard server using technologies like Node.js or Django with a database like MySQL or PostgreSQL. The front end will be responsive and built using the latest web frameworks like React.

**2.5 Design and Implementation Constraints**

The system must be web-based and responsive, ensuring smooth use across desktops, laptops, and tablets.
It must support commonly used web browsers (Chrome, Firefox, Edge, Safari).
Internet connectivity is required for real-time features like order updates, reservations, and inventory syncing.
The system must use a relational database (e.g., MySQL or PostgreSQL) for structured data management.
Security must be maintained for user authentication, staff data, and financial information.
The design should remain user-friendly and accessible to both technical and non-technical users.
Integration with third-party services (like email or SMS notifications) may be limited based on budget or API availability.




## Specific Requirements
### 3.1 Functional Requirements

#### 3.1.1 Header Summary Cards

**3.1.1.1 Display Total Sales (Today, This Week)**

As a restaurant owner/manager, I want to see the total sales for today and this week so that I can monitor financial performance at a glance.

Success

* Dashboard shows accurate figures for today's and weekly sales.
* Sales data updates in real-time or on refresh.

Failure

* If sales data is unavailable, a "No Data" message is displayed.
* If there's a data fetching error, a retry option and error message appear.

**3.1.1.2 Show Number of Reservations**

As a restaurant manager, I want to view the total number of reservations for today so I can prepare seating and staff accordingly.

Success

* Accurate number of reservations is displayed on the dashboard.
* Clicking the card opens a detailed reservation list.

Failure

* If reservation data cannot be loaded, a "Data unavailable" message appears.

**3.1.1.3 Indicate Active Orders in Progress**

As a manager, I want to see how many orders are currently in progress so I can monitor kitchen load.

Success

* Active order count is shown with live updates.
* Card indicates whether the order volume is normal or high.

Failure

* System error leads to empty or inaccurate order count.
* System shows a warning if live data is interrupted.

**3.1.1.4 Total Customers Served**

As a manager, I want to track the number of customers served today so I can evaluate restaurant traffic.

Success

* Counter reflects the number of customers served based on completed orders.
* Updates automatically as orders are completed.

Failure

* Counter may freeze or display zero if the backend is down.

#### 3.1.2 Live Table Status

**3.1.2.1 Real-Time Visual Layout of Tables (Occupied, Reserved, Free)**

As a manager, I want to see a live layout of the tables so I can monitor which ones are occupied, reserved, or free.

Success

* Status updates without needing a page refresh.
* Each table displays real-time status via color indicators.
Failure

* Table map doesn't load or shows outdated data if connection fails.

**3.1.2.2 Show Table Capacity and Estimated Time Left**

As a manager, I want to view each table's seating capacity and remaining time for ongoing reservations.

Success

* Hovering over tables reveals capacity and estimated time left.
* System notifies when a table is about to be free.
Failure

* Capacity/time data is missing or not syncing properly.

#### 3.1.3 Reservations Overview

**3.1.3.1 Display Upcoming Reservations with Time and Customer Name**

As a manager, I want to see a list of upcoming reservations to plan the dining room.

Success

* List is ordered by time and shows customer names.
* Supports filtering by time slot.

Failure

* If data fails to load, an error prompt appears with retry option.

**3.1.3.2 Allow Accept/Edit/Cancel Options for Reservations**

As a manager, I want to accept, edit, or cancel a reservation to manage table availability.

Success

* Edit and cancel actions are confirmed via pop-up.
* Successful actions reflect immediately in the system.

Failure

* Failed action displays an error message with retry options.

#### 3.1.4 Order Tracking
**3.1.4.1 Live Kitchen Order Queue by Table/Delivery**

As a manager, I want to view live kitchen orders by table or delivery to monitor order flow.

Success

* Orders are sorted by time and source (table or delivery).
* Updates every few seconds or in real-time.

Failure

* If feed fails, a "No Orders Found" or system error appears.

**3.1.4.2 Track Status: Pending, Cooking, Served**

As a manager, I want to see the status of each order so I can ensure timely service.

Success

* Status is color-coded and changes automatically.
* Delayed orders are flagged.

Failure

* Status doesn't update due to API issues or backend failure.

#### 3.1.5 Menu Management

**3.1.5.1 Add/Edit/Delete Food Items**

As a manager, I want to manage the menu items to keep offerings up to date.

Success

* Menu items are added/edited/deleted and reflected in real-time.

Failure

* Invalid inputs are flagged. Failed actions show an error message.

**3.1.5.2 Manage Pricing and Availability**

As a manager, I want to update item prices and availability based on stock and season.

Success

* Prices can be edited and items marked as "Unavailable".

Failure

* System validation errors or unsaved changes show a warning.

**3.1.5.3 Highlight Best-Selling Dishes**

As a manager, I want to see top-selling dishes to optimize the menu.

Success

* Best-sellers are highlighted based on sales analytics.

Failure

* If analytics fail, the section shows "Data Not Available".

#### 3.1.6 Sales & Analytics

**3.1.6.1 Generate Sales Reports (Daily/Weekly/Monthly)**

As a manager, I want to generate sales reports to analyze performance trends.

Success

* Reports show graphs and totals with filters by time.

Failure

* Reports fail to load or export due to data issues.

**3.1.6.2 Show Popular Item Reports**

As a manager, I want to view which items are most popular to inform marketing.

Success

* Items are ranked by order frequency.

Failure

* If ranking fails, report displays empty with message.

**3.1.6.3 Visual Heatmaps for Peak Time Analysis**

As a manager, I want to see heatmaps of peak hours to optimize staffing.

Success

* Heatmaps show customer volume by hour/day.

Failure

* Heatmaps don't render due to missing data or visualization error.

#### 3.1.7 Staff Management

**3.1.7.1 View Current On-Duty Staff**

As a manager, I want to see who is on duty to coordinate shifts.

Success

* Staff list updates in real-time.

Failure

* List fails to load or shows incorrect data.

**3.1.7.2 Assign Roles: Waiter, Chef, Admin**

As a manager, I want to assign specific roles to staff for better organization.

Success

* Roles are assigned via dropdown and saved successfully.

Failure

* Assignment fails with an error message if permissions are invalid.

**3.1.7.3 Track Attendance and Shifts**

As a manager, I want to monitor attendance and shift logs.

Success

* Logs are time stamped and filterable.

Failure

* Attendance data unavailable due to sync issues.

#### 3.1.8 Inventory Alerts

**3.1.8.1 Low Stock Warnings**

As a manager, I want to be alerted when inventory is low so I can reorder in time.

Success

* Notifications show when the threshold is breached.

Failure
* No alert is triggered due to backend delay.

**3.1.8.2 Expiry Alerts**

As a manager, I want to receive expiry notifications to ensure food safety.

Success

* Items nearing expiry are listed in the alert panel.

Failure

* System fails to calculate or notify about expiry.

**3.1.8.3 Reorder Tracking System**

As a manager, I want to track re-orders for inventory planning.

Success

* Reorder history is listed and categorized by item.

Failure

* History may be incomplete if logs are missing.

### 3.2 Non-Functional Requirements

**3.2.1 Performance**

Restaurant Management Dashboard must offer high performance with real-time responsiveness. Chief performance requirements are:
* Real-Time Updates: The table status, order progress, and reservations must update in real-time without page refresh.
* Fast Load Time: All the pages and dashboard components should load within 2–3 seconds in regular internet conditions.
* Responsive Design: The system must perform effectively across different devices and screen sizes, e.g., desktops, laptops, and tablets.
* Concurrent Users: The system should accommodate several users (waiters, managers, kitchen personnel) working at the same time without delay or lag.

**3.2.2 Security**

The system will incorporate strong security measures to protect sensitive data and manage user access. Some of the key security measures are:
* Access Control: Role-based access control will be used such that users (for example, admin, manager, waiter, chef) will be allowed access only to the functionalities relevant to their role.
* User Authentication: Safe login using username and password; multi-factor authentication (MFA) support optionally if required.
* Data Privacy: Customer's and financial data, such as customer information and sales history, will be stored securely and kept away from unauthorized users.
* Session Management: Automatically logging out after a period of inactivity to prevent unauthorized use.
* Data Transmission: Data transmission between client and server will be encrypted using HTTPS.

**3.2.3 Usability**

The system will be designed with a simple and intuitive user interface to ensure ease of use for all users, especially restaurant managers and owners who may not have technical backgrounds.
* User-Friendly Design: Clear navigation, clean layout, and consistent design across all pages to reduce confusion.
* Dashboard Overview: A central dashboard will provide a quick summary of key metrics like sales, reservations, and orders.
* Minimal Training Required: The system should be easy to learn and operate with little to no training.
* Responsive Interface: UI will adjust smoothly across different devices and screen sizes.
* Quick Actions: Common tasks like editing the menu, checking reservations, or viewing table status will be accessible in a few clicks.

**3.2.4 Availability (System Uptime Expectations)**

- 99.5% monthly uptime  
- Maintenance announcements 24 hrs prior  
- Critical operations should degrade gracefully if offline  

**3.2.5 Compatibility**

- Chrome (v100+), Firefox (v90+), Safari (v14+), Edge (v90+)  
- Windows, macOS, and Linux support  
- Tablet-friendly layout  

**3.2.6 Maintainability and Support**

- Modular codebase with proper documentation  
- REST API for frontend/backend communication  
- Version-controlled source (e.g., Git)  
- Error logs and audit trails  
- Ticket-based support system  

