Personal Finance Tracker
========================

A comprehensive Java-based personal finance management system that helps you track expenses, set budgets, achieve financial goals, and gain insights into your spending habits.

📁 Project Structure
-------------------
- Budget.java          - Budget management with spending limits
- DataStorage.java     - File-based data persistence system
- FinanceManager.java  - Core financial logic and analytics
- FinancialGoal.java   - Savings goal tracking
- MainApp.java         - User interface and menu system
- Transaction.java     - Income/expense transactions
- User.java           - User account management
- UserManager.java    - User authentication and registration

🚀 Features
----------
✅ **Transaction Management**
  - Add income and expense transactions
  - View transactions by category or date range
  - Delete transactions when needed

✅ **Budget Tracking**
  - Set monthly spending limits by category
  - Real-time budget monitoring
  - Alerts when approaching or exceeding limits

✅ **Financial Goals**
  - Create savings goals with target amounts and dates
  - Track progress towards goals
  - Get notifications for completed or overdue goals

✅ **Analytics & Reports**
  - Current balance and net worth
  - Category-wise spending analysis
  - Monthly savings rate calculation
  - Comprehensive financial reports

✅ **Smart Notifications**
  - Low balance warnings
  - Budget limit alerts
  - Goal progress updates
  - Negative balance alerts

🛠️ Installation & Setup
-----------------------
1. Ensure you have Java JDK 8 or later installed
2. Download all .java files to the same directory
3. Compile all files:
javac *.java


Run the application:
java MainApp



📊 Data Storage
--------------
The application automatically creates the following directory structure:
data/
├── users/ - User profiles and authentication
├── transactions/ - Individual transaction records
├── budgets/ - Budget configurations and tracking
├── goals/ - Financial goal progress
├── reports/ - Generated financial reports
└── notifications/ - User notifications and alerts



🎯 Usage Guide
-------------
1. **First Time Setup**
   - Register a new account with username, password, email, and monthly income
   - Login with your credentials

2. **Adding Transactions**
   - Use option 1 from main menu
   - Specify date, description, category, amount, and type (income/expense)

3. **Setting Budgets**
   - Use option 3 from main menu
   - Set monthly spending limits for different categories

4. **Creating Financial Goals**
   - Use option 6 from main menu
   - Define goal name, target amount, and deadline

5. **Viewing Reports**
   - Use options 9-12 for various analytics and reports
   - Generate comprehensive reports for complete financial overview

🔐 Security Notes
----------------
- Passwords are stored in plain text (for educational purposes)
- In production, implement proper password hashing
- Data is stored locally in serialized files

⚠️ Important Notes
-----------------
- The application creates necessary directories automatically
- All data is persisted between sessions
- Regular backups of the data directory are recommended
- Notifications are checked automatically on login and transaction additions

📈 Sample Use Cases
------------------
- Track daily expenses and income
- Monitor spending against budget limits
- Save for specific goals (vacation, emergency fund, etc.)
- Analyze spending patterns over time
- Generate monthly financial reports

For questions or issues, check the generated log files in the data directory for detailed error information.