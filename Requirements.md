# Business Management System

# 1. Functional Requirements

## 1.1 Manage Stock

The system shall:

1. Allow authorised users to add new products to the stock inventory.
2. Allow authorised users to remove products from the inventory.
3. Allow users to update product information, including product name, price and quantity.
4. Record the date on which new stock is received.
5. Record stock received within a specific month.
6. Calculate the total available stock by combining previously recorded stock and newly received stock.
7. Calculate the total current stock quantity for each product category.
8. Allow users to assign products to predefined categories.
9. Automatically deduct product quantities from available stock when a product is sold.
10. Notify users when stock reaches a predefined minimum quantity.
11. Maintain a history of stock movements, including stock received, sold, and adjusted.

## 1.2 Manage Treatments

The system shall:

1. Allow authorised users to add new treatments.
2. Allow authorised users to remove existing treatments.
3. Allow users to update treatment information, including treatment name and price.
4. Allow users to assign a discount percentage to each treatment category.
5. Allow users to categorise treatments according to their type.
6. Allow users to enable or disable treatments without permanently deleting them.
## 1.3 Daily Sales

The system shall:

1. Allow users to record daily sales transactions.
2. Allow users to select an existing client or register a new client when recording a sale.
3. Allow users to select one or more treatments or products when recording a sale.
4. Record the transaction date and payment information.
5. Automatically calculate the total daily sales.
6. Calculate product and treatment sales totals based on their respective categories and a specified date range.
7. The system shall calculate discounted treatment prices using the following formula:

Discounted Price = Original Price × (1 - Discount Percentage / 100)
8. The system shall calculate available stock using the following formula:

Total Available Stock = Previous Stock + Newly Received Stock - Stock Sold
9. Support multiple payment methods, including cash, card, and EFT.
10. Calculate and track outstanding payments.
11. Generate daily, weekly, and monthly sales reports.
12. Automatically apply the relevant category discount when calculating treatment prices.

## 1.4 Expenditures

The system shall:

1. Allow authorised users to add new expenditure records.
2. Allow authorised users to remove existing expenditure records.
3. Allow users to categorise each expenditure.
4. Record the month in which an expenditure was incurred or received.
5. Allow users to optionally specify the date on which an expenditure was received.

## 1.5 Client Management

1. Maintain client information, including names and contact details.
2. Allow users to view a client's previous transactions.
3. Allow users to update existing client information.

## 1.6 Expenditure Management

1. Calculate total expenditure over a selected date range.
2. Generate expenditure reports based on expenditure categories.
3. Allow users to distinguish between paid and outstanding expenditures.

## 1.7 Reports and Analytics

1. Generate reports showing total revenue over a specified period.
2. Calculate business profit by subtracting total expenditure from total sales.
3. Generate reports showing current stock levels.

# 2. Non-Functional Requirements

## 2.1 Security

The system shall:

1. Encrypt all data transmitted between the frontend and backend using HTTPS/TLS.
2. Use Firebase Authentication to securely authenticate users.
3. Verify JWT tokens on the backend to authenticate requests and enforce access control.
4. Prevent unauthorised users from accessing or modifying business information.

## 2.2 Availability

The system shall:

1. Remain available during the business's normal operating hours.
2. Perform scheduled system maintenance outside normal business operating hours whenever possible.
3. Notify users in advance of scheduled maintenance that may affect system availability.





















