# MILCO Financial Information System (v5)

Made-in-Lesotho Retail Cooperative (MILCO): .
**React** frontend, **Node.js** API, **PostgreSQL** database (managed in pgAdmin 4).

## Departments, users and permissions

Demo password for every account: **`milco2026`**

| Department | Username | Role | Can | Cannot |
| --- | --- | --- | --- | --- |
| Management & Administration | `manager` | General Manager | See everything. Approve large expenses, payments, journals, refunds, payroll and the budget. Set targets and approval limits. Manage users. | Approve own requests, record sales, change salaries |
| | `board` | Board Member | Read every report | Change anything |
| Finance & Accounting | `finance` | Finance Manager | Statements, payment vouchers, approve the Accountant's vouchers and journals, approve stock write-offs, void sales, set prices, verify M-Pesa/EcoCash, reconcile, budget, pay payroll, close periods | Approve own payments (they go to the GM), edit staff records |
| | `accountant` | Accountant | Record expenses and receipts, raise payment vouchers and journals (sent for approval), verify mobile money, reconcile, prepare the budget, pay approved payroll | Approve anything, close periods, change prices |
| Retail & Store Operations | `store` | Store Manager (Sefika Store) | Till, receive stock, request stock, report damaged stock, refunds up to the limit, approve cashier refunds, store dashboard | See payroll, change prices or costs, pay suppliers, write off stock without Finance, delete sales |
| | `cashier` | Cashier (Sefika Store) | Till (cash, M-Pesa, EcoCash, card), own sales, request refunds | Approve own refunds, see costs or company figures |
| | `online`, `wholesale` | Store Managers | As the Store Manager, for the Online Shop and Wholesale (including credit customers) | |
| Human Resources | `hr` | HR Officer | Employees, leave, attendance, prepare and submit payroll | Record sales, post financial transactions, pay payroll |


