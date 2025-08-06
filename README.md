# Library Management System - SQL Database Project

This project implements a comprehensive library management system database using SQL Server. The project demonstrates database design, data manipulation, and advanced SQL queries through a Jupyter Notebook environment.

## Project Overview

The library management system includes:
- **Database Schema**: Complete relational database design for a library system
- **Sample Data**: Realistic test data including 100+ authors, books, readers, and borrowing records
- **Advanced Queries**: Complex SQL operations including procedures, triggers, and analytical queries
- **Business Logic**: Practical library management features like book search, borrowing history, and overdue tracking

## Database Structure

### Core Tables
- `Autor` - Authors information (100 sample authors)
- `Ksiazka` - Books catalog with ISBN, title, publisher, publication year
- `Egzemplarz` - Individual book copies with purchase dates
- `Czytelnik` - Library readers with contact information
- `Wypozyczenie` - Borrowing records with dates and return status
- `Autor_Ksiazki` - Many-to-many relationship between authors and books

### Key Features
- **Stored Procedures**: 
  - `SzukajKsiazki` - Search books by ISBN or author/title
  - `PrzejrzyjHistorieWypozyczen` - View borrowing history for readers
- **Advanced Queries**: Popular books analysis, overdue tracking, availability checks
- **Data Integrity**: Foreign key constraints and business rules
- **Realistic Data**: 500+ sample records across all tables

## Technical Details

- **Database**: SQL Server with 512MB size limit
- **Language**: T-SQL (Transact-SQL)
- **Environment**: Jupyter Notebook with SQL kernel
- **Data Volume**: 100 authors, 100 books, 500+ copies, extensive borrowing records

## Getting Started

### Prerequisites
- SQL Server or SQL Server Express
- Jupyter Notebook with SQL kernel support, or VS Code with Jupyter extension
- SQL Server connection capability

### Setup Instructions
1. Open `projekt.ipynb` in your preferred environment
2. Execute the database creation cell to set up the `Biblioteka` database
3. Run the table creation cells to establish the schema
4. Load sample data by executing the INSERT statements
5. Test the stored procedures and queries

### Database Location
The database is configured to be created at: `C:\DB\Biblioteka.mdf`
(Modify the path in the first cell as needed for your environment)

## Usage Examples

- **Search for books**: Use the `SzukajKsiazki` procedure with ISBN or author details
- **Check borrowing history**: Query reader records with `PrzejrzyjHistorieWypozyczen`
- **Analyze popular books**: Run the analytical queries for book popularity trends
- **Manage inventory**: Track book copies and their availability status

## Project Structure

```
projekt.ipynb          # Main notebook containing:
├── Database setup     # Database and table creation
├── Sample data        # INSERT statements for test data
├── Stored procedures  # Business logic procedures
├── Complex queries    # Analytical and reporting queries
└── Usage examples     # Demonstration of features
```

## Educational Value

This project demonstrates:
- **Database Design**: Proper normalization and relationship modeling
- **SQL Mastery**: Advanced T-SQL features and best practices
- **Real-world Application**: Practical library management scenarios
- **Performance Considerations**: Efficient query design and indexing concepts
- **Data Analysis**: Business intelligence and reporting queries

## License

This project is created for educational and portfolio demonstration purposes.
