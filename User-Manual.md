# User Manual 
In the following sections are instructions on how to navigate the MoneyLens application for each core feature.

## Sign In and Sign Up
On arrival to the MoneyLens app, you will be asked to sign up or sign in. 

To sign up, click the “Sign Up” button below the “Sign In” button and fill in the fields to create an account. After clicking the “Sign Up” button, you will be directed to set up two-factor authentication through Google Authenticator. Scan the QR code to set up Google Authenticator for the MoneyLens app, and enter the verification code. Once verified, you will be prompted to login in and verify with two-factor authentication. 

<img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/signin.png" height="300px"> <img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/signup.png" height="300px">

To sign in to an existing account, enter your credentials in the input fields and click the “Sign In” button. Then, enter the verification code as set up by Google Authenticator. Once verified, you will be redirected to the Dashboard.  

You can log out from the MoneyLens profile by clicking “Logout” at the bottom left of the page. 

## Import Transactions through Bank Connection
On the Bank Settings page you are able to connect your online banking account to import transactions from your account to your MoneyLens profile and receive live transaction updates. After clicking the “Connect Bank” button you will be directed to connect your account through our partner, Plaid. Click “Continue” then either enter your phone number to use an account with Plaid or “Continue as guest”. You will be able to select your banking institution from a list. Then, it will ask for your online banking account credentials. Then, you will be able to select the account(s) you want to connect to MoneyLens. After consent and confirmation is given, the transactions will load into MoneyLens which will be reflected in the Dashboard, Transactions, and Analytics pages. 

<img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/bank-settings.png" height="500px">

At first, only the last 2 months of transactions will be retrieved and MoneyLens will continue to retrieve the last 24 months of transactions in the background. You may choose to fetch the 24 months of transactions right away by clicking the “Fetch Historical Transactions (24 Months)” button on the Bank Settings page. 

If you no longer want to keep your bank accounts connected you can click the “Disconnect All Bank Accounts” button on the Bank Settings page to remove your account and associated transactions from your MoneyLens profile. 

## Import Transactions through CSV File
On the Bank Settings page, you have an option to import transactions by uploading a CSV file that you have downloaded from your online banking. First, you must have a banking account created for your MoneyLens profile. A banking account can be manually created or it can be an account that is connected to your online banking account. 

<img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/import-csv.png" height="500px">

To manually create an account click the “Create Account” button on the Bank Settings page. Then you can enter a name, account type, starting balance, currency and institution for the new account. The account will be listed when it is successfully created. 

Now, to import the transactions to an account. First, click the “Show CSV Import” button on the Bank Settings page. Then, click the “Select a CSV file” button and select the file from your computer, or drag and drop the file to the import field. Then, you will see a glimpse at the first six transactions in the file to review with the option to view them all. Different bank account types, or institutions may have a different CSV structure for files. For example, credit card transactions may only have one column for both debit and credit while a chequing account may have a column for debit and a separate column for credit transactions. You will have to confirm the correct columns for the transactions to accurately be imported. There is a checkbox to select if the CSV has two amount columns for debit and credit. You can select the account the import is associated with and select the correct columns for the date, name, category, and amount (or debit/credit). Not all files will have a category column so select the name column again for now and you can edit the category in the Transactions page. After clicking the “Import Transactions” button, you will receive a quick message at the top of the page to indicate when transactions are successfully imported. Transactions can then be viewed on the Transactions page. 

You may choose to delete your created account and all associated transactions by clicking the “Delete” button on the right side of a listed account on the Bank Settings page. 

Note: Any duplicate transactions of existing transactions will be ignored when importing transactions. 

## Dashboard
The dashboard displays a summary of your account and transactions. “Spending today” is the sum of debit transactions for the current day. The average spending section finds the average of debit transactions for everyday from the current day until the earliest transaction recorded. The account balance is the manually entered account balance with any new transactions from the date and time of the entered account added to it. There are also monthly stats of the earnings and spending. 

<img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/dashboard.png" height="500px">

In the graph, a visualization of earning and spending each month is shown by default for the last year. The graph may be filtered by the past month, past 12 weeks, past 6 months or past year. 

On the right the 20 most recent transactions are listed for a quick glance of spending and earning transactions. 

## Transactions
On the Transactions page you can view, filter and search all your transactions. At the top of the page you can search transactions by keywords like “e-transfer” or “starbucks” for example to list all related transactions. You may choose to filter transactions within a date range. In the Advanced Filters section you can also filter transactions by amount, category, transaction type, account or sort by Newest First, Oldest First, Largest Amount First, or Smallest Amount First. 

<img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/transactions.png" height="500px">

Within the list of transactions you are able to edit a transaction by clicking on the green writing icon on the right side. This editing feature is especially useful when reviewing transactions that were imported by CSV upload as a CSV may not have a category section, so you will be able to manually change the category. You can edit the date, name, amount and category of a transaction. To edit multiple transactions you may select transactions by clicking on the checkbox on the left side. Then, click the green writing icon in the pop up at the bottom of the page. 

Similarly to editing, you can delete transactions by clicking the red garbage icon on the right of a transaction or by selecting multiple transactions and clicking the red icon on the bottom of the page. 

## Analytics
On the Analytics page a more comprehensive breakdown of transactions is shown. There is a breakdown of averages spent, earned and saved, the sum of amounts spent, earned and saved, as well as the top earning and top spending sources. These stats can be calculated for the past week, month or year. 

Below the breakdown there is the same chart as on the Dashboard page with a visualization of earnings and spending for each month for the past year by default, or can be filtered to the Past Month, Past 12 Weeks, or Past 6 Months. 

<img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/analytics.png" height="500px">

On the right side of the page we have the pie chart of spending by category to see how you’re spending your money and a list of recurring expenses to help plan for expenses you can expect for next month. 

## Goals
On the Goals page you can create and track a savings goal or spending limit. To create a new goal, click the “Add New Goal” button on the top right of the page. Then, you’ll be able to select the goal type, name, amount, and account. 

<img src="https://github.com/Money-Lens/Money-Lens-App/blob/main/documentation/app-images/goals.png" height="500px">

For a savings goal, set the goal type to “Savings” and enter the goal name, amount, target date, account you want to link to the goal, and you can opt to add sub-goals. For example, if you want to save for a vacation the main goal name might be “Trip to the Bahamas” and the sub-goal names might be “Stays”, “Flights” and “Food”. The sum of the sub-goals must equal the main goal amount. After you “Save” the goal it will show up on the Goals page with a summary of the progress made, linked account, days remaining until the target date and a drop down listing the sub-goals. You can see more details of the goal by clicking “Details”. A pop-up will show the progress, time remaining, amount left to save to reach the goal and the daily savings needed to reach the goal by the target date. 

To create a spending limit, “Add New Goal” then select “Spending Limit” for the goal type and enter the goal name, limit amount, account you want to link to the goal, applicable category and the interval you want to set the limit for. For example, the spending limit goal might be to limit the amount you spend on fast food. The goal name might be “Fast Food” and the category could be “Fast Food” with a monthly interval. After you “Save” the goal it will show on the Goals page with a summary of the amount spent, linked account, category Similar to a Savings goal, you can see more details of the goal by clicking “Details” to view the progress, budget remaining, interval and max daily spending to achieve the goal. 

For both savings and spending limit goals you can edit or delete the goal by clicking “Edit” or “Delete” on the goal card. 

The goals will automatically assess new transactions and allocate positive net amounts to saving goals and evenly divide them among the goals and then the sub-goals. New transactions with a spending limit’s category will update the goal’s spent amount for that spending limit. You may manually add to the goals saving amount or amount spent by clicking the “Add Money” button on saving goals or “Add Spending” on spending limit goals.
