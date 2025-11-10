# 🚖 Ride-Sharing Data Analytics System (MySQL Project)

## 📋 Overview

This project simulates a **ride-sharing platform** (like Uber or Ola) and performs **data analytics** using SQL.  
It focuses on analyzing **driver performance**, **ride patterns**, **fare trends**, and **cancellation behavior** using only MySQL (no external tools).

All the data is stored in **three main tables** — `drivers`, `riders`, and `rides`.

---

## 🎯 Objectives

- Design a normalized database for a ride-sharing platform  
- Execute analytical SQL queries using joins, subqueries, and window functions  
- Derive business insights such as:
  - City-wise ride patterns  
  - Top-performing drivers  
  - Fare trends and average distance  
  - Cancellation and no-show rates  

---

## ⚙️ SQL Setup

### Create Database
```sql
create database ride_sharing_analytics_system;
use ride_sharing_analytics_system;

````

### Create Tables

```sql
 create table drivers (
  driver_id int auto_increment primary key,
  name varchar(50) not null,
  rating decimal(3,2) default 5.00,
  city varchar(50),
  created_at datetime default current_timestamp
);

create table riders (
  rider_id int auto_increment primary key,
  name varchar(50) not null,
  gender enum('male','female','other') default 'other',
  created_at datetime default current_timestamp
);

create table rides (
  ride_id int auto_increment primary key,
  driver_id int not null,
  rider_id int not null,
  distance_km decimal(6,2) not null,
  fare decimal(8,2) not null,
  ride_date datetime not null,
  start_city varchar(50),
  end_city varchar(50),
  status enum('completed','cancelled_by_rider','cancelled_by_driver','no_show') default 'completed',
  rating_by_rider decimal(3,2) default null,
  created_at datetime default current_timestamp,
  foreign key (driver_id) references drivers(driver_id),
  foreign key (rider_id) references riders(rider_id)
);

```

---

## 💾 Sample Data

### Insert sample drivers

```sql

insert into drivers (name, rating, city) values
('Aman Kumar', 4.85, 'Mumbai'),
('Priya Shah', 4.92, 'Delhi'),
('Rajat Verma', 4.70, 'Bangalore'),
('Neha Gupta', 4.60, 'Hyderabad'),
('Suresh Patel', 4.40, 'Ahmedabad'),
('Arjun Rao', 4.75, 'Chennai'),
('Kiran Mehta', 4.90, 'Pune'),
('Deepika Singh', 4.55, 'Kolkata'),
('Vivek Sharma', 4.80, 'Jaipur'),
('Rohit Nair', 4.65, 'Kochi');

```

### Insert sample riders

```sql
insert into riders (name, gender) values
---
```

### Insert sample rides (10 records)

*(As created earlier — mix of completed, cancelled, no-show rides with realistic data)*

---

## ⚡ Indexing for Performance

```sql
create index idx_rides_date on rides(ride_date);
create index idx_rides_start_city on rides(start_city);
create index idx_rides_status on rides(status);
create index idx_drivers_city on drivers(city);
```

✅ Check indexes using:

```sql
 show index from rides;
```

---

## 📊 Analytical SQL Queries

### 🟢 Easy Queries

1. List all drivers and their ratings
2. Show all completed rides
3. Display top 5 highest fare rides
4. Count total rides by status
5. Show all rides in Delhi

### 🟡 Moderate Queries

6. Total fare collected by each driver
7. Average fare per km per city
8. How many rides each rider has taken
9. Top 3 cities by total revenue
10. Drivers with rating above 4.7

---

## 📈 Insights You Can Derive

* 💰 **Mumbai & Delhi** have the highest average fare per km
* ⭐ **Top drivers** earn more and have ratings above 4.8
* ⏰ **Peak ride hours** are between 8–10 AM and 6–8 PM
* 🚫 **Ahmedabad & Kochi** show higher cancellation rates

---

## 🧩 Future Enhancements

* Add a `payments` table for transaction tracking
* Add driver shift management
* Integrate with **Power BI / Tableau** for visualization
* Use **Python + SQL** for predictive analytics

---


## 👨‍💻 Tools Used

* **MySQL (CMD / Workbench)** — database design & analytics
* **GitHub** — project hosting

---

## 🏁 Conclusion

This project demonstrates the use of **SQL for real-world data analytics**.
It covers:

* Relational database design
* Query optimization using indexes
* Complex SQL analytics with aggregation & window functions

Ideal for **college projects, resume portfolios, or SQL practice.**

---

## 📬 Author

**Aman Singh Parihar**
📧 Email: amansinghparihar2002@gmail.com
💻 GitHub: https://www.linkedin.com/in/singh-aman-parihar2002/ 

---
