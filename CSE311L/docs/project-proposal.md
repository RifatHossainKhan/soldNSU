# CSE311L Project Proposal — SoldNSU

| | |
|---|---|
| **Course** | CSE311L — Database Management System Lab |
| **Section** | 4 |
| **Group** | Team 07 |
| **Lab Instructor** | Md. Amanullah Shah |
| **Semester** | Fall 2026 |

**Members**

| Name | Student ID |
|---|---|
| MD Rifat Hossain Khan | 2233150642 |
| H M Imrul Kayes Emon | 2232979642 |
| Rebecca Sultana Asha | 2312640642 |
| Marsia Tabassum Zidni | 2513804042 |

## 1. Project title and description

**Title:** SoldNSU — Campus Marketplace for NSU Students

**Description:** SoldNSU is a web marketplace where NSU students list, find and buy each other's used items, such as books, lab equipment and electronics, and chat with sellers inside one admin-moderated platform.

## 2. Problem statement

NSU students constantly buy and sell used textbooks, lab equipment and electronics, but today this happens in scattered Facebook groups and chat threads where posts get buried, prices are unclear and there is no way to tell whether a seller is really an NSU student. Buyers cannot search or filter by category, and sellers have no simple way to mark an item as sold or keep track of the people interested in it. A database is needed because the system must store and connect members, listings, categories, conversations and moderation decisions reliably, keep them consistent with constraints and foreign keys, and answer queries such as "approved, unsold electronics under 5,000 BDT" quickly. A central database also lets admins approve listings, suspend abusive users and produce reports from the stored data.

## 3. Core features / scope

1. **Member accounts:** students register and log in with hashed passwords; admins can suspend or restore any account.
2. **Product listings (full CRUD):** members create posts with title, description, price, photo, category and segment, view and edit them, mark them as sold, and admins can delete them.
3. **Browse and search:** anyone can browse approved, unsold listings by segment (University Educational / Universal) and category, and search by keyword.
4. **Private buyer–seller chat:** a buyer can message the seller about a specific post, and both sides see their conversations in an inbox.
5. **Admin moderation:** admins approve or reject new posts and moderate the public universal chat before messages are shown.
6. **Reports:** an admin Reports page shows per-category, per-segment and per-seller statistics and each post's status history, built from SQL views and a trigger-filled audit log.

## 4. Technical stack

| Layer | Technology |
|---|---|
| Local server | XAMPP |
| Database | MySQL (provided through XAMPP) |
| Backend | Python, Flask, PyMySQL |
| Frontend | HTML, CSS, Jinja2 templates |
| Version control | GitHub (github.com/RifatHossainKhan/soldNSU) |

## 5. Team roles

| Member | Role | Responsibilities |
|---|---|---|
| MD Rifat Hossain Khan | Backend developer | Flask routes, login and sessions, connecting each CRUD operation to MySQL |
| H M Imrul Kayes Emon | Database designer | ER diagram, relational schema, constraints, indexes, views, triggers and stored procedures |
| Rebecca Sultana Asha | Frontend developer | Page layouts and templates, forms, styling and usability |
| Marsia Tabassum Zidni | Testing and documentation | Sample data, example SQL queries, testing every feature, README and project report |
