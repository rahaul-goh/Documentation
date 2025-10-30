# VM WebInventory

Status: Done

# Vending Machine Web Inventory

This page documents the code used within the Web Inventory solution.

In the flowcharts, any lines that are colored blue have a Boolean value of TRUE and any lines that are colored red have a Boolean value of FALSE.

## 1. Summary

This page begins with the user entering the URL ([vmc.aicloud.aiholdings.com.my](http://vmc.aicloud.aiholdings.com.my/)). The user will then see a login prompt page, where they will input their username and password. Once the user has entered, they can view the dashboard which has different access levels based on their role.

### 1.1 System Architecture

VM WebInventory focuses on the Web Inventory part of the system architecture.

![Untitled Diagram-architecture.drawio.svg](Untitled_Diagram-architecture.drawio.svg)

### 1.2 Roles

There are 5 roles:

- Admin
Limited to only those at Mplex Technology, can view all tabs.
- Product Manager
Second highest access level.
- Accountant
Only has access to the Dashboard and Sale tabs.
- Supplier
This role has access to the Machine, Sale, and Dashboard tabs.
- Guest
Only can view the Dashboard.

## 2. Flowcharts

### 2.1 Main

This flowchart visualises the main general flow of the entire Vending Machine Web Inventory.

When the user first loads the page, they will be prompted with the login page.

After entering their details, the login will be authenticated through a different architecture, which will be explored below.

If the user successfuly authenticates, they can select the vending machines they wish to see, and be redirected to the role specific dashboards.

We can see that depending on the role of the user, there are different access rights available to them.

![WebInventory.mainFlow.drawio.svg](WebInventory.mainFlow.drawio.svg)

### 2.2 Dashboards

![webinventory-dashboards.drawio.svg](webinventory-dashboards.drawio.svg)

### Admin

In the admin page, we can see that all available tabs can be seen and accessed.

![Admin.png](Admin.png)

### Product Manager

In the product manager page, we can see that only the Machine, Sale and Product management tabs are available.

![ProductManager.png](ProductManager.png)

### Supplier

In the supplier page, we can see that only the Machine and Sale management tabs are available.

![Supplier.png](Supplier.png)

### Accountant

In the accountant page, we can see that only the Sale management tab is available.

![Accountant.png](Accountant.png)

### Guest

In the guest page, we can see that only the dashboard is available for the user to see.

![Guest.png](Guest.png)

### Payment Method Breakdown

The dashboard includes a detailed breakdown of sales by payment method. This is only visible to ADMIN, MPLEX_ADMIN, ACCOUNTANT, and PRODUCT MANAGER roles (hidden from GUEST and SUPPLIER).

**Supported Payment Methods:**

- **Alipay** - China-based digital wallet
- **Boost** - Malaysian e-wallet
- **GrabPay** - Southeast Asian digital payment
- **WeChat Pay (China)** - WeChat integrated payment
- **Maybank** - Malaysian bank cards
- **Touch 'n Go** - Malaysian e-wallet
- **MyDebit** - Malaysian debit card network
- **Visa Credit** - Visa credit cards

**Features:**

- Monthly breakdown by payment provider
- Payment method logos displayed
- Total amount processed per method
- Month selector dropdown
- Only displays payment methods with transactions (empty methods hidden)

### 2.3 Services

Below are the flowcharts for the main services available at the top of the navigation bar or background processes.

### Authenticate

The authenticate page takes two text fields, the user ID and password field and authenticates these details based on stored data in the database.

Each user ID has a corresponding role to it, which will determine which tabs are available to them.

![webinventory-authenticate.drawio.svg](webinventory-authenticate.drawio.svg)

Below is an image of the login screen.

![image.png](image.png)

### Select Machine & Change Machine

The select machine page depends on the roles of the user, admins, supplier and product managers can see all machines to perform maintenance or resupplies, while the guest and accountant will only see the machines associated with their company.

![webinventory-selectmachine.drawio.svg](webinventory-selectmachine.drawio.svg)

![image.png](image%201.png)

### Logout

The logout function simply redirects to the login page after removing tokens and clearing cache.

### 2.4 System Management

System management allows the user to access the company, specific machine, and view users on the system.

### Company

The company page allows for users to edit the existing companies or create new companies to be recorded in the database.

![webinventory-company.drawio.svg](webinventory-company.drawio.svg)

### Machine

This page has a lot of subpage interactions, for ease of viewing the flowchart has been split into two.

The first one is MachineMgmt which contains the pages MachineMgmt, CreateMachine, and a pointer to MachineSetting.

![webinventory-machinemgmt.drawio.svg](webinventory-machinemgmt.drawio.svg)

The second one is MachineSetting, which contains the pages MachineSetting, CreateSlot,SlotList and OfflineMgmt.

![webinventory-machinesetting.drawio.svg](webinventory-machinesetting.drawio.svg)

Attached below is an image showing the machine page:

![image.png](image%202.png)

### User

The User workflow contains two pages, UserList and UserForm.

![webinventory-user.drawio.svg](webinventory-user.drawio.svg)

UserList shows all the users currently registered in the database, and contains options to add a new user, or edit existing users.

Clicking these would direct the user to the UserForm page.

The UserForm page has two different views, depending on if the use clicked "Add User" or chose to Edit an existing user.

## 2.5 Machine Management

This sections allows users to manage and create new slots for the machines.

### Slot Management

The Slot Management page allows the user to view the current products in each slot.

![webinventory-slotmgmt.drawio.svg](webinventory-slotmgmt.drawio.svg)

As seen in the image attached below, you can also search by the slot number which uses the FilterFunc() function.

![image.png](image%203.png)

### Add Slot

The AddSlot page allows users to designate products to be added into slots for a machine.

![webinventory-addslot.drawio.svg](webinventory-addslot.drawio.svg)

In the image seen below, you specify the VMC (Vending Machine) ID, the product name, the total capacity, the total inventory, the measurement method, the location and finally the expiry date.

![image.png](image%204.png)

### Downtime Timeline

The DowntimeTimeline page allows users to view the downtime on any machines they may have access to.

![webinventory-downtime.drawio.svg](webinventory-downtime.drawio.svg)

As seen in the image below, users may also filter between the past 7 days and the past 30 days.

![image.png](image%205.png)

### Refill Management

Track and record inventory refills performed by staff members.

### Stock Movement Tracking

Track all stock movements (in/out).

**Stock Movement Types:**

- **Stock In**
    - New inventory received
    - Refills
    - Returns to stock
- **Stock Out**
    - Sales (automatic)
    - Damaged goods removal
    - Expired product removal
    - Inventory adjustments

### 2.6 Sale Management

The Sale Management section allows users to access pages that provide them with information on transaction history.

### Transaction History

The TransactionHistory page allows users to view the transactions from a specific machine within a date range.

![webinventory-transaction.drawio.svg](webinventory-transaction.drawio.svg)

After specifying the date range, the users may also download the chart as an excel file.

### 2.7 Product Management

This section allows users to manage the products that are under their machines. These products can be assigned to slots within the machines.

### Product List

The ProductList page allows users to view the current products that are assigned to that machine. This page has a subpage called ProductForm where users will be redirected upon clicking "Add New Product" or clicking on the product itself.

![webinventory-prodlist.drawio.svg](webinventory-prodlist.drawio.svg)

The below image shows the product list page, where users can view all current products, edit them, or create new ones. They can also click the next page button to view the continuation of the list.

![image.png](image%206.png)

When a user clicks on the Add New Product button they will be redirected to the ProductForm page in create mode.

The below image shows the ProductForm with arguments ?MODE=NEW

![image.png](image%207.png)

When a user clicks on a existing product in the product list page, they will be brought to the ProductForm in edit mode.

The below image shows the ProductForm with arguments ?MODE=EDIT&Product-PRODUCTID

![image.png](image%208.png)

### Product Category

The ProductCategory page allows users to create and delete product categories to assign to products.

![webinventory-prodcat.drawio.svg](webinventory-prodcat.drawio.svg)

The image below shows the ProductCategory page:

![image.png](image%209.png)

### Expire Product Management

The Expired Product Management feature allows users to enable a expiration date feature for products.

![image.png](image%2010.png)

The toggle will then allow the product to either have a expiration date or not.

### 2.8 Service Management

This section allows users to access any pages that are related to the service being provided.

### Customer Service

![webinventory-custserv.drawio.svg](webinventory-custserv.drawio.svg)

## 3. Dependencies

### Target Framework

- **.NET 9.0** (`net9.0`)

### NuGet Packages

| Package | Version | Purpose |
| --- | --- | --- |
| **Append.Blazor.Printing** | 6.3.0 | Print functionality for reports and receipts |
| **Blazor-ApexCharts** | 5.0.1 | Interactive charts and data visualization |
| **Blazored.LocalStorage** | 4.5.0 | Browser local storage access |
| **Microsoft.AspNetCore.Authorization** | 9.0.0 | Authorization policies |
| **Microsoft.AspNetCore.Components.Authorization** | 9.0.0 | Authentication state management |
| **Microsoft.AspNetCore.Components.WebAssembly** | 9.0.0 | Blazor WebAssembly runtime |
| **Microsoft.AspNetCore.Components.WebAssembly.DevServer** | 9.0.0 | Development server (dev-only) |
| **Microsoft.IdentityModel.JsonWebTokens** | 8.3.0 | JWT token handling |
| **MudBlazor** | 8.0.0-preview.7 | Material Design UI component library |
| **QRCoder** | 1.6.0 | QR code generation |
| **SixLabors.ImageSharp** | 3.1.7 | Image processing and manipulation |
| **System.IdentityModel.Tokens.Jwt** | 8.3.0 | JWT token validation and creation |
| **Toolbelt.Blazor.PWA.Updater** | 3.0.1 | PWA update notifications |

### JavaScript Dependencies

- **Service Worker** (`service-worker.js`) - PWA offline support and caching