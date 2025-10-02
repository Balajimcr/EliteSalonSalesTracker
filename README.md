# Daily Accounts Management System

A comprehensive Streamlit-based management system for Small Business operations, including daily sales tracking, employee salary management, expense monitoring, and Google Sheets integration.

## Features

### 📊 Daily Operations
- **Sales Tracking**: Record POS sales, Paytm transactions, and cash handling
- **Cash Management**: Denomination counting with automatic total calculation
- **Expense Recording**: Track employee advances, cleaning costs, and other expenses
- **Real-time Calculations**: Automatic cash difference detection and validation

### 👥 Employee Management
- **Employee Details**: Store and manage employee information (name, mobile, date of joining)
- **Salary Tracking**: Monthly salary calculations and advance management
- **Bank Transfers**: Record and track salary advances via bank transfers
- **Cash Advances**: Monitor daily cash advances given to employees
- **Balance Tracking**: Calculate running balances for each employee

### 📈 Reports & Analytics
- **Daily Accounts Database**: View and analyze historical transaction data
- **Shop Purchase Account**: Track all shop-related expenses
- **Employee Salary Account**: Comprehensive salary and advance reports
- **Data Export**: Download CSV files for external analysis

### ☁️ Cloud Integration
- **Google Sheets Sync**: Bidirectional synchronization with Google Sheets
- **Automatic Backup**: Data automatically synced to cloud storage
- **Multi-device Access**: Access data from anywhere with internet connection

## Installation

### Prerequisites
- Python 3.8 or higher
- pip (Python package manager)
- Google Sheets API credentials (for cloud sync)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd salon-management-system
   ```

2. **Install required packages**
   ```bash
   pip install streamlit pandas streamlit-gsheets
   ```

3. **Configure Google Sheets connection**
   - Create a `.streamlit/secrets.toml` file in your project root
   - Add your Google Sheets credentials:
     ```toml
     [connections.gsheets]
     spreadsheet = "YOUR_SPREADSHEET_URL"
     worksheet = "YOUR_WORKSHEET_ID"
     type = "service_account"
     project_id = "YOUR_PROJECT_ID"
     private_key_id = "YOUR_PRIVATE_KEY_ID"
     private_key = "YOUR_PRIVATE_KEY"
     client_email = "YOUR_CLIENT_EMAIL"
     client_id = "YOUR_CLIENT_ID"
     auth_uri = "https://accounts.google.com/o/oauth2/auth"
     token_uri = "https://oauth2.googleapis.com/token"
     auth_provider_x509_cert_url = "https://www.googleapis.com/oauth2/v1/certs"
     client_x509_cert_url = "YOUR_CERT_URL"
     ```

4. **Create data directory structure**
   ```bash
   mkdir -p Data/EliteSalonTrichy
   ```

5. **Configure application settings**
   - Edit `config.py` to set your shop name and user credentials
   - Update employee names in the configuration

## Configuration

### config.py
Update the following settings in `config.py`:

```python
# Shop Information
SHOP_NAME = "Your Shop Name"
BRANCH_NAME = "Your Branch Name"
UserDirectoryPath = "Data/YourShopName/"

# Employee Names (default)
employee_names_def = ["Employee 1", "Employee 2", "Employee 3", "Employee 4"]

# Start Month for Salary Calculations
start_month = 'Jan-25'  # Format: Mmm-YY
```

### User Authentication
Add user credentials to `USER_DATA` in `config.py`:
```python
USER_DATA = {
    "your-email@example.com": "hashed_password_here",
    "Pin_No": "hashed_pin_here"
}
```

**Note**: Use SHA-256 hashed passwords. Generate using:
```python
import hashlib
password = "your_password"
hashed = hashlib.sha256(password.encode()).hexdigest()
print(hashed)
```

## Usage

### Starting the Application

```bash
streamlit run streamlit_app.py
```

The application will open in your default web browser at `http://localhost:8501`

### Login
1. Enter your email/username and password
2. Or use PIN number for quick access
3. Upon successful login, data syncs from Google Sheets

### Daily Form Entry
1. Navigate to **Form** tab
2. Enter daily sales data:
   - Date
   - Opening cash (auto-filled from previous day)
   - Total Sales POS
   - Paytm transactions
3. Record expenses:
   - Employee advances
   - Cleaning costs
   - Other expenses
4. Count cash denominations (500, 200, 100, 50, 20, 10, 5)
5. Enter cash withdrawn
6. Review calculated totals and differences
7. Click **Submit** to save

### Viewing Records
- **Daily Accounts Database**: View all historical entries with filtering
- **Shop Purchase Account**: Review expense breakdowns
- **Employee Salary Account**: Check salary calculations and balances

### Employee Management
1. Navigate to **Employee Details** tab
2. Update employee information
3. Manage salary rates in **Employee Salary Account**
4. Record advances and transfers

## File Structure

```
salon-management-system/
├── streamlit_app.py              # Main application entry point
├── config.py                     # Configuration settings
├── data_management.py            # Data loading and saving functions
├── ui_helpers.py                 # UI styling and helper functions
├── user_authentication.py        # Login and authentication
├── form_tab.py                   # Daily form interface
├── accounts_db_tab.py            # Database viewing and management
├── shop_purchase_tab.py          # Purchase tracking
├── employee_salary_tab.py        # Salary management
├── employee_details.py           # Employee information
├── Data/
│   └── EliteSalonTrichy/
│       ├── database_collection.csv
│       ├── employee_salary_data.csv
│       ├── employee_salary.csv
│       ├── employee_salary_Advance_bankTransfer_data.csv
│       └── Employee_data.csv
└── .streamlit/
    └── secrets.toml              # Google Sheets credentials
```

## Data Files

### database_collection.csv
Main transaction database with daily entries including sales, expenses, and cash handling.

### employee_salary_data.csv
Monthly salary data with advances, bank transfers, and balance tracking.

### employee_salary.csv
Processed salary information with monthly summaries.

### employee_salary_Advance_bankTransfer_data.csv
Record of all bank transfers for employee salary advances.

### Employee_data.csv
Employee information including name, mobile number, and date of joining.

## Security Notes

- **Password Security**: All passwords are SHA-256 hashed
- **Data Privacy**: Local CSV files contain sensitive financial information
- **Access Control**: User authentication required for all operations
- **Backup**: Regular backups recommended for local CSV files

## Technologies Used

- **Streamlit**: Web application framework
- **Pandas**: Data manipulation and analysis
- **streamlit-gsheets**: Google Sheets integration
- **Python**: Core programming language

## Troubleshooting

### Common Issues

**Google Sheets sync fails**
- Verify credentials in `.streamlit/secrets.toml`
- Check Google Sheets API is enabled
- Ensure service account has access to the spreadsheet

**CSV file not found errors**
- Ensure data directory exists: `Data/EliteSalonTrichy/`
- Check file paths in `config.py`
- Initialize empty CSV files if needed

**Login issues**
- Verify password hash is correct
- Check `USER_DATA` in `config.py`
- Try clearing browser cache

**Cash difference warnings**
- Review denomination counts
- Check expense entries
- Verify opening cash amount

## Support

For issues or questions:
1. Check the Troubleshooting section
2. Review configuration settings
3. Verify data file integrity
4. Check Google Sheets connection

## License

This project is proprietary software for the Elite Daily Accounts Application.

---

**Version**: 1.0  
**Last Updated**: October 2025  
**Maintained by**: Balaji R