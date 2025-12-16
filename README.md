A full-stack expense tracker application that helps users manage and monitor their daily expenses efficiently. Users can create expense items, record expenses, view detailed expense lists, and track total spending for today, this week, and this month.
 Features
User-based expense tracking
Add and manage expense items
Record expenses with date and amount
View all expenses in a table with edit & delete options
Dashboard summary (Today / Weekly / Monthly totals)
Popup forms for smooth user experience
Secure data handling using MySQL relationships
Frontend
React,JavaScript,CSS
Backend
Express.js,Database,MySQL

Database Design
users – stores user information
items – expense categories
expenses – user expenses linked with items
 How It Works
User logs in and user ID is stored locally
Expenses are saved with item ID and user ID
Backend calculates totals using SQL queries
Frontend fetches and displays real-time summaries


