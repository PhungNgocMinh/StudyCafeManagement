# Study Cafe Management

Study Cafe Management is a Windows application for managing a cafe and study space.
The program uses Windows Forms, .NET Framework 4.7.2, Entity Framework 6,
and SQL Server to manage tables, items, ingredients, recipes, customers,
employee accounts, orders, payments, and reports.

## Features

- Manage item categories, products, tables, customers, ingredients, and recipes.
- Manage employee accounts and role-based permissions.
- Display a floor-by-floor table map and create takeaway invoices.
- Search for items and add or remove items from an invoice.
- Check inventory according to recipes, process payments, deduct inventory,
  and add customer loyalty points.
- Report revenue and the top five best-selling items within a selected date range.
- Automatically update table statuses from empty to in use and vice versa.

## Requirements

- Windows
- Visual Studio with support for .NET Framework desktop application development
- .NET Framework 4.7.2
- SQL Server or SQL Server Express
- SQL Server Management Studio (SSMS)
- Windows Authentication for the default SQL Server instance `.`

## Installation

### 1. Create the database

1. Open SQL Server Management Studio.
2. Connect to the SQL Server instance used by the application.
3. Open `StudyCafeManagement\Create_StudyCafeManagement_Database.sql`.
4. Select **Execute** to run the entire script.

The script creates the `QuanLyCaPheHocTap` database, its tables, constraints,
and sample data. It is intended only for new installations. If the database
already exists, the script stops and does not modify existing data.

### 2. Configure the connection

The default connection string in `StudyCafeManagement\App.config` is:

```xml
Data Source=.;Initial Catalog=QuanLyCaPheHocTap;Integrated Security=True;TrustServerCertificate=True
```

If SQL Server is running under a different instance on your computer, update
the `Data Source` value in:

- `StudyCafeManagement\App.config`
- `StudyCafeManagement\Forms\FrmLogin.cs`
- The report forms that use a separate SQL connection string

### 3. Open and run the application

1. Open `StudyCafeManagement.sln` in Visual Studio.
2. Select **Restore NuGet Packages** if Visual Studio has not restored them automatically.
3. Entity Framework is declared in
   `StudyCafeManagement\packages.config`.
4. Select the `Debug` configuration and `Any CPU` platform.
5. Press `F5` or select **Start** to run the application.

## Default Accounts

The database script creates three default accounts. All of them use the
password `123456`.

| Account | Role |
|---|---|
| `admin` | Administrator |
| `thungan01` | Cashier |
| `phache01` | Barista |

It is recommended to change the password after the first login.

## Using the Application

### 1. Login

When the application starts, the `FrmLogin` login screen appears. Enter the
username and password, then select **Login**. Locked accounts cannot log in.
After a successful login, the account name and role are displayed in the
status bar of the main window.

<img width="502" height="452" alt="login" src="https://github.com/user-attachments/assets/d7783c0c-9893-441e-ae49-fb2d63688e73" />

### 2. Role-based permissions

- **Admin:** Has full access to categories, products, tables, customers,
  ingredients, recipes, accounts, permission groups, operations, and reports.
- **Cashier:** Opens tables and adds items, processes payments, and views
  revenue and best-selling items.
- **Barista:** Opens tables and adds items.

Select **System > Logout** to log out. Select **System > Change Password**
to change the password of the currently logged-in account.

<img width="1280" height="720" alt="role" src="https://github.com/user-attachments/assets/03681dad-dfba-41c3-8c98-d142e9d1dcbf" />

### 3. Manage categories

In the **Category Management** menu, the Admin can:

- Add, edit, and delete item categories.
- Add, edit, and delete products.
- Update product prices, statuses, and images.
- Add, edit, and delete tables and hourly table rental prices.
- Add, edit, and delete customers.
- Manage inventory ingredients.
- Configure ingredient recipes for each product.
- Manage employee accounts and permission groups in the **System** menu.

Category, product, and table codes are usually generated automatically.
Item names and prices must be valid before saving. Product statuses can be
`Available`, `Out of Stock`, or `Discontinued`.

#### Product images

In the **Products** form, select **Browse...** to choose a `.jpg`, `.jpeg`,
`.png`, or `.bmp` image file. The simplest approach is to place images in the
`Images` folder in the repository root and then enter the image file name in
the image field. The database script already contains sample image names for
the files in the `Images` folder.

<img width="1280" height="720" alt="category" src="https://github.com/user-attachments/assets/d5c9dd73-2b12-439d-85df-ff96a60b96bb" />

<img width="1280" height="720" alt="customer" src="https://github.com/user-attachments/assets/6c27ed28-d5d9-41af-9079-492e964987f2" />

<img width="1280" height="720" alt="table" src="https://github.com/user-attachments/assets/fdf55bf0-6564-417f-9b43-97b5ae108857" />

<img width="1280" height="720" alt="customer" src="https://github.com/user-attachments/assets/df039f3f-fc31-4f94-b004-5c2ce18d4683" />

<img width="1280" height="720" alt="ingredient" src="https://github.com/user-attachments/assets/b2c730d4-c757-4c41-8b38-9d40ee441e3b" />

<img width="1280" height="720" alt="recipe" src="https://github.com/user-attachments/assets/d63e4e6a-84ad-4f01-80bc-a718868e754f" />

<img width="1280" height="720" alt="employee" src="https://github.com/user-attachments/assets/8cbafb31-af8e-431e-a9fd-e5dd682b225e" />

<img width="1280" height="720" alt="role" src="https://github.com/user-attachments/assets/37068d55-3d41-4ee6-ab91-f9424ca38640" />

### 4. Open a table and create an order

Select **Operations > Table Map & Ordering**.

1. Select the floor and table type in the map.
2. Select an empty table, then confirm **Open Table**.
3. Select a category or enter an item name to filter the list.
4. Select an item, enter the quantity and a note if needed, then select **Add**.
5. Select an item in the invoice list to remove or adjust it if necessary.
6. Select **Payment** to open the payment form.

Tables currently in use have a different color from empty tables. A table
cannot have a new invoice added while it has an invoice with the `Pending`
status.

<img width="1280" height="720" alt="order" src="https://github.com/user-attachments/assets/dda9a387-00c4-487f-9203-4c1b50d6d688" />

### 5. Takeaway orders

In the **Table Map & Ordering** form, select **Takeaway** instead of choosing
a table. Add products to the invoice and open the payment form as with a
table order. Takeaway orders do not include table rental charges.

### 6. Payment

Pay for an invoice with the `Pending` status using the **Payment** button.

- For table orders: the system calculates usage time by the hour and the table
  rental charge.
- For takeaway orders: no table charge is calculated.
- Enter the customer's phone number to apply customer information.
- Loyalty customers receive a 10% discount on the total amount.
- After a successful payment, the system deducts ingredients according to the
  recipe, adds loyalty points, locks the invoice, and releases the table.

To cancel an unpaid invoice, use the **Cancel Invoice** button in the ordering
form. The associated table will be returned to the `Empty` status.

<img width="682" height="644" alt="payment" src="https://github.com/user-attachments/assets/0e380a44-0e46-4f47-9c81-e70f20cc347f" />

### 7. View reports

Select the items in the **Operations** menu:

- **Revenue:** Select a start date and an end date, then select **Statistics**.
  The report includes only paid invoices and displays revenue by date.
- **Best-Selling Items:** Select a date range and view the top five products
  by quantity sold in paid invoices.
  
<img width="1280" height="720" alt="income" src="https://github.com/user-attachments/assets/aa1fa975-2fd4-4dc0-8e03-d18e25361a78" />

<img width="1280" height="720" alt="bestSeller" src="https://github.com/user-attachments/assets/aade493a-9f11-4e37-8ce4-9d327c99d872" />

## Directory Structure

```text
StudyCafeManagement.sln
StudyCafeManagement\
  Create_StudyCafeManagement_Database.sql
  App.config
  CoffeeShopDbContext.cs
  Forms\
  Helpers\
  Models\
  Properties\
Images\
README.md
```

## Troubleshooting

- **Cannot connect to SQL Server:** Check that SQL Server is running, verify
  the instance name in the connection string, and confirm Windows Authentication
  permissions.
- **Database already exists:** The new installation script stops automatically
  to prevent overwriting data. Do not run the script again when the database
  already exists.
- **Login failed:** Check that the account is `Active`, verify the username
  and password, and note that `123456` is the password for the sample accounts.
- **Product images are not displayed:** Check that the files are in the `Images`
  folder or enter the exact file name in the image field.
- **Entity Framework package is missing:** Select **Restore NuGet Packages** or
  run **NuGet Package Restore** for the solution in Visual Studio.
