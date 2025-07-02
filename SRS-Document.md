# Project Title: Restaurant Dashboard Features (Owner/Manager View)
_NOTE: SRS DOC IS NOT COMPLETE_

## 3. Specific Requirements
### 3.1.1 Header Summary Cards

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

### 3.1.2 Live Table Status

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

### 3.1.3 Reservations Overview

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

### 3.1.4 Order Tracking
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

### 3.1.5 Menu Management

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

### 3.1.6 Sales & Analytics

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

### 3.1.7 Staff Management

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

### 3.1.8 Inventory Alerts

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
