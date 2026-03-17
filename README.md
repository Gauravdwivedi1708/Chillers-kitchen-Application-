# Chillers Kitchen – Smart Table Ordering System

## Overview

Chillers Kitchen is a tablet-based food ordering system designed for dine-in restaurants. The solution allows customers to browse the menu and place orders directly from tablets installed at their tables, reducing dependency on manual order-taking and improving overall service efficiency.

The system connects customer orders to the kitchen in real time, enabling faster preparation, better accuracy, and a smoother dining experience.

---

## Problem Statement

The existing manual process led to:

* Delays in order processing during peak hours
* High dependency on serving staff
* Increased operational costs
* Lack of sales tracking and customer insights
* Frequent interruptions affecting customer experience

---

## Proposed Solution

A digital ordering system where:

* Customers place orders through table-mounted tablets
* Orders are sent instantly to the kitchen dashboard
* Admin can monitor orders and generate reports
* Customer data is stored for future insights

---

## Key Features

### Customer Module

* Mobile number login with OTP
* Digital menu browsing
* Add to cart and modify order
* Order confirmation with GST calculation
* Payment method selection (Cash/Card)

### Kitchen Module

* Real-time order notifications
* Order status update (New → Preparing → Ready)

### Admin Module

* Live order tracking
* Menu management (Add/Update/Delete items)
* Sales reports (Daily, Monthly, Best Selling)
* Customer data management

---

## System Architecture

The system consists of:

* Tablet Application (Customer Interface)
* Kitchen Dashboard
* Admin Panel
* On-Premise Server & Database
* Wi-Fi Network for communication

---

## Process Flow

Customer → Login → Browse Menu → Add to Cart → Place Order → Kitchen Dashboard → Food Preparation → waiter Deliver → Payment Recording

<img width="639" height="1002" alt="chillers kitchen PROCCESS FLOW" src="https://github.com/user-attachments/assets/c5923588-837a-4288-8c6d-8b7b299f3f12" />


---

## Use Case Diagram

Covers interactions between:

* Customer
* Chef
* Admin

<img width="827" height="1169" alt="use case daigram chillers kitchen" src="https://github.com/user-attachments/assets/8a9776d5-01db-4c7c-ad9b-71ae748654e0" />


---

## Wireframes

The UI/UX wireframes include:

* Login Screen
* Menu Screen
* Cart Screen
* Order Confirmation
* Kitchen Dashboard
* Admin Panel

![chillers kitchen Wireframing](https://github.com/user-attachments/assets/583376b7-8cc8-4147-9c71-5399af2f7b42)


---

## Documentation

This project is supported with complete business and technical documentation:

* **BRD (Business Requirement Document)** – Defines business goals, problems, and KPIs
* **FRD (Functional Requirement Document)** – Describes system behavior and user interactions
* **SRS (Software Requirement Specification)** – Covers detailed functional and non-functional requirements

All documents are available in the `/docs` folder.

---

## Tech Stack (Planned)

* Frontend: Android (Tablet Application)
* Backend: Server-based application
* Database: Relational Database
* Network: Local Wi-Fi (On-Premise)

---

## Key Metrics (Target)

* Order processing time: < 2 minutes
* Order transmission: < 3 seconds
* Customer data capture: ~90%
* Staff reduction: 20 → 12–14

---

## Assumptions

* Stable Wi-Fi connectivity
* Tablets installed on each table
* Staff training provided before deployment

---

## Limitations

* Single restaurant branch support
* No inventory automation
* No loyalty program integration

---

## Author

**Gaurav Dwivedi**
Business Analyst

---

## Notes

This project demonstrates end-to-end requirement analysis including business, functional, and system-level documentation along with supporting diagrams.
