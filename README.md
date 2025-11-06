# Order Management Using MongoDB Database

This project demonstrates CRUD operations on an Order Management system using MongoDB.

## Project Structure
- `orders.json` - Sample data for the orders collection
- `queries.txt` - MongoDB queries for CRUD operations

## Setup Instructions

1. **Start MongoDB**
   ```bash
   mongod
   ```

2. **Connect to MongoDB Shell**
   ```bash
   mongo
   ```

3. **Create and use database**
   ```javascript
   use order_management
   ```

4. **Insert sample data**
   ```javascript
   db.orders.insertMany([
     // Copy the content from orders.json file
   ])
   ```

## Sample Data Overview

The orders collection contains 5 sample orders with the following structure:
- `order_id`: Unique identifier for each order
- `customer_name`: Name of the customer
- `items`: Array of items in the order
- `total_amount`: Total amount of the order
- `order_status`: Current status (pending, shipped, delivered)

## CRUD Operations

### 1. Read Operations
- Retrieve orders by status
- Retrieve orders by customer name
- Retrieve orders by amount criteria

### 2. Update Operations
- Update total amount
- Update order status

### 3. Delete Operations
- Delete specific orders by order_id

## Testing

Test all queries in MongoDB Shell or MongoDB Compass using the queries provided in `queries.txt`.

## Queries Performed

1. Retrieve all orders with status "shipped"
2. Update total amount for order_id 1 to 70000
3. Delete order with order_id 4
4. Retrieve order by customer name "Alice Johnson"
5. Update order status for order_id 2 to "delivered"
6. Retrieve all orders with total_amount >= 15000