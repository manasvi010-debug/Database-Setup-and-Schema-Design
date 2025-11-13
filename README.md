# Database-Setup-and-Schema-Design
CREATE TABLE Customer (
  CustomerID INT PRIMARY KEY,
  Name VARCHAR(100),
  Email VARCHAR(100),
  Address VARCHAR(255),
  Phone VARCHAR(20)
);

CREATE TABLE Category (
  CategoryID INT PRIMARY KEY,
  CategoryName VARCHAR(100)
);

CREATE TABLE Product (
  ProductID INT PRIMARY KEY,
  Name VARCHAR(100),
  CategoryID INT,
  Price DECIMAL(10, 2),
  StockQuantity INT,
  FOREIGN KEY (CategoryID) REFERENCES Category(CategoryID)
);

CREATE TABLE OrderTable (
  OrderID INT PRIMARY KEY,
  CustomerID INT,
  OrderDate DATE,
  TotalAmount DECIMAL(10, 2),
  FOREIGN KEY (CustomerID) REFERENCES Customer(CustomerID)
);

CREATE TABLE OrderItem (
  OrderItemID INT PRIMARY KEY,
  OrderID INT,
  ProductID INT,
  Quantity INT,
  Price DECIMAL(10, 2),
  FOREIGN KEY (OrderID) REFERENCES OrderTable(OrderID),
  FOREIGN KEY (ProductID) REFERENCES Product(ProductID)
);

CREATE TABLE Payment (
  PaymentID INT PRIMARY KEY,
  OrderID INT UNIQUE,
  PaymentDate DATE,
  PaymentAmount DECIMAL(10, 2),
  PaymentMethod VARCHAR(50),
  FOREIGN KEY (OrderID) REFERENCES OrderTable(OrderID)
);
