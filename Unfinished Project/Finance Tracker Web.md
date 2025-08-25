Date: 13 May 2025
Tags: [[Go]] [[Project]]
# Project Overview
The Finance Tracking App enables users to track their income and expenses, categorize transactions, set budgets, and analyze their financial behavior over time. It is aimed at individuals who want to improve personal financial management.
## Functional Requirements
| ID    | Description                                                                                     | Priority      |
| ----- | ----------------------------------------------------------------------------------------------- | ------------- |
| FR-01 | User can register and log in using email and password                                           | Must Have ✅   |
| FR-02 | User can add a new transaction (income or expense) with amount, category, date, and description | Must Have     |
| FR-03 | User can view a list of all transactions                                                        | Must Have     |
| FR-04 | User can edit or delete a transaction                                                           | Must Have     |
| FR-05 | User can filter transactions by date, category, or type (income/expense)                        | Should Have ✅ |
| FR-06 | User can view monthly summary reports (e.g., total income, expenses, balance)                   | Should Have   |
| FR-07 | User can set monthly budget limits for specific categories                                      | Should Have   |
| FR-08 | System categorizes transactions based on user input                                             | Must Have     |
| FR-09 | User can export transactions as CSV or PDF                                                      | Could Have    |
| FR-10 | User receives notifications for overspending in a category                                      | Could Have    |
## Non-functional Requirements
| ID     | Description                                                                   | Priority    |
| ------ | ----------------------------------------------------------------------------- | ----------- |
| NFR-01 | System must encrypt sensitive user data (passwords, financial data)           | Must Have   |
| NFR-02 | App must support up to 100,000 users concurrently                             | Should Have |
| NFR-03 | Pages must load in under 2 seconds for 95% of requests                        | Should Have |
| NFR-04 | App must be responsive and usable on mobile, tablet, and desktop              | Must Have   |
| NFR-05 | System should provide 99.9% uptime                                            | Should Have |
| NFR-06 | Codebase must follow clean architecture and be well-documented                | Should Have |
| NFR-07 | System must use HTTPS for all data transmission                               | Must Have   |
| NFR-08 | App must support latest versions of Chrome, Firefox, Safari, iOS, and Android | Should Have |
For the visualization use [Tremor](https://tremor.so/)

# Core Entities
User
- Id
- Username
- Password
Transaction
- id
- user_id
- amount
- category
- description
- date
# API
**User**
```bash
GET /auth/login

Body Request:
{
	"username": "user",
	"password": "user"
}

Response: 
{
	id: 1,
	username: user1,
}

POST /auth/register

Body Request:
{
	"username": "user",
	"password": "user"
}

Response: 
{
	id: 1,
	username: user1,
}
```

**Transaction**
```bash
GET /transactions

Response:
{
	"amount": 100,
	"type": "INCOME",
	"date": 2022-01-20,
}

POST /transaction

Request body: 
{
	"amount": 50.50,
	"type": "EXPENSE",
	"user": {
	
		"id": 1
	}
}

GET /transactions?type=expense
GET /transactions?type=income
```

# High-level Design
