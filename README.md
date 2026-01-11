# 📦 Inventory Management System

A full-featured web-based inventory management system built with Django. Designed to help small businesses and warehouses track stock levels, manage products, and generate reports in real-time.

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

*This README.md was written with the help of AI (DeepSeek)*

## ✨ Live Demo
🔗 **Demo Link:** [https://github.com/RockyT22/Inventory-Management-System]
👤 **Demo Credentials:**
- Admin: `admin / admin123`
- Staff: `staff / staff123`

## 📌 Features

### Core Inventory Management
- **Product Catalog**: Add, edit, and categorize products with SKU, name, description, price, and stock levels
- **Stock Operations**: Receive new stock, deduct for sales, and adjust quantities
- **Low Stock Alerts**: Automatic warnings when items fall below threshold
- **Supplier Management**: Track supplier information and purchase history

### User & Security
- **Role-Based Access Control**: 
  - Admin: Full system access
  - Staff: View inventory, process stock-ins/outs
  - Viewer: Read-only access
- **Authentication System**: Secure login, registration, and password reset

### Reporting & Insights
- **Dashboard Analytics**: Overview of total products, low stock items, recent activity
- **Transaction History**: Complete audit trail of all stock movements
- **Export Data**: Export product lists to CSV format

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- pip (Python package manager)
- Virtualenv (recommended)

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/[your-username]/Inventory-Management-System.git
   cd Inventory-Management-System
