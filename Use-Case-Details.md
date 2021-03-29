## Title: Login
### Actor: Pharmacist
### Scenario:
1. Input username and password.
2. Check username and password (User authentications).
### Precondition:
1. Pharmacist must be on the Login page.
### Postcondition:
1. Successful: Pharmacist will be redirected to his/her homepage.
2. Unsuccessful: Pharmacist will stay on the same page and an error message will be shown. 
3. Exception: 
1.Reload the page or stay on the same page in case of an error.
### Exception:
1. No database connection.
2. Required page not found.

## Title: Search
### Actor: Pharmacist
### Scenario:
**Search Medicine**
1. Pharmacist has to navigate to the medicines page to conduct the search.
2. Pharmacist can search by the medicine name, the generic or the company name.
3. Pharmacist can sort the search results by ascending price, descending price, ascending stock, descending stock.

**Search Sales**
1. Pharmacist has to navigate to the sales page to conduct the search.
2. Pharmacist can search by the order id.

**Search Company**
1. Pharmacist has to navigate to the companies page to conduct the search.
2. Pharmacist can search by the company name.

**Search Representatives**
1. Pharmacist has to navigate to the representatives page to conduct the search.
2. Pharmacist can search by the representative name. 
### Precondition:
1. Pharmacist must be logged in to the application.
2. Pharmacist must be on the specific page where he wants to conduct the search.
3. Pharmacist must press the required button for the results to load.
### Postcondition:
1. Successful: Pharmacist gets the desired search results.
2. Unsuccessful: Pharmacist does not get any resutls and sees an error message.
3. Exception: Stay on the same page and display all medicines.
### Exception:
1. No database connection.
2. Search button functionality is faulty.

## Title: Delete
### Actor: Manager
### Scenario:
**Delete Medicine**
1. Manager has to navigate to the medicines page.
2. Manager can press the delete button of the corresponding medicine.
3. Manager will be prompted with a confirmation dialog box.
4. Manager can press confirm to delete the medicine.
5. Manager can press cancel to halt deletion.

**Delete Employee**
1. Manager has to navigate to the employees page.
2. Manager can press the delete button of the corresponding employee.
3. Manager will be prompted with a confirmation dialog box.
4. Manager can press confirm to delete the employee.
5. Manager can press cancel to halt deletion.

**Delete Company**
1. Manager has to navigate to the companies page.
2. Manager can press the delete button of the corresponding company.
3. Manager will be prompted with a confirmation dialog box.
4. Manager can press confirm to delete the company.
5. Manager can press cancel to halt deletion.

**Delete Representative**
1. Manager has to navigate to the representatives page.
2. Manager can press the delete button of the corresponding representative.
3. Manager will be prompted with a confirmation dialog box.
4. Manager can press confirm to delete the representative.
5. Manager can press cancel to halt deletion.
### Precondition:
1. Manager must be logged in.
2. Manager must be on the specific page where he wants to conduct the deletion.
3. Manager must press the required buttons for successful deletion.
### Postcondition:
1. Successful: Manager deletes the desired entity.
2. Unsuccessful: Manager fails in deletion and the entity exists as before.
3. Exception: Stay on the same page if possible.
### Exception:
1. No database connection.
2. Delete button functionality is faulty.

## Title: Add to cart
### Actor: Pharmacist
### Scenario:
1. Pharmacist has to navigate to the medicines page to add medicine to the cart.
2. Pharmacist can add medicine to the cart by filling up the quantity input field in that medicine’s row and pressing the add to cart button (+).
3. Check if the medicine stock is equal or more than the required quantity or not.
### Precondition:
1. Pharmacist must be logged in to the application.
2. Pharmacist must be on the medicine page.
3. Pharmacist must press the add to cart button (+) after filling the quantity input field.
### Postcondition:
1. Successful: The page will reload and the medicine will be added to the cart.
2. Unsuccessful: The page will reload and an error message will be shown (i.e. Medicine not available in required quantity).
3. Exception: 
1.Stay on the same page and display all medicines.
### Exception:
1. No database connection.
2. Add to cart button is faulty.
## Title: View
### Actor: Pharmacist
### Scenario:

**View Medicine**
1. Pharmacist has to navigate to the medicines page.

**View Employee**
1. Pharmacist has to navigate to the medicines page.

**View Company**

1. Pharmacist has to navigate to the company page.


**View Representatives**

1. Pharmacist has to navigate to the representatives page.


**View Shortage**

1. Pharmacist has to navigate to the shortage page.

### Precondition:
1. Pharmacist must be logged in.
2. Pharmacist must be on the page he/she wants to view .
### Postcondition:
1. Successful: Pharmacist can view the required page..
2. Unsuccessful: Stay on the same page with an error message. 
3. Exception: Stay on the same page if possible.
### Exception:
1. No database connection.
2. Required page not found
## Title: Update
### Actor: Manager
### Scenario:

**Update Medicine**
1. Manager has to navigate to the Update page.
2. Manager can press the update button from the corresponding medicine.
3. Manager will be redirected to the update medicine page.
4. Manager can update each medicine’s stock, purchase price, retail price, shelf no, expiry date.
5. Manager can press the update button after filling up the updated information.

**Update Company**
1. Manager has to navigate to the Company page.
2. Manager can press the update button from the corresponding company.
3. Manager will be redirected to the update company page.
4. Manager can update a company’s address, email and phone number.
5. Manager can press the update button after filling up the updated information.

**Update Representatives**
1. Manager has to navigate to the Representative page.
2. Manager can press the update button from the corresponding representatives.
3. Manager will be redirected to the update representatives page.
4. Manager can update a representative’s email and phone number.
5. Manager can press the update button after filling up the updated information.

**Update Pharmacist’s Information**
1. Manager has to navigate to the Employees page.
2. Manager can press the update button from the corresponding pharmacist.
3. Manager will be redirected to the update pharmacist’s information page.
4. Manager can update a pharmacist's address, email, phone number and salary.
5. Manager can press the update button after filling up the updated information.

### Precondition:
1. Manager must be logged in.
2. Manager must be on a page where he/she wants to update.
### Postcondition:
1. Successful: Manager will be redirected to the previous page.
2. Unsuccessful: Stay on the same page with an error message.
3. Exception: Stay on the same page if possible.
### Exception:
1. Update button is faulty.
2. No database connection.


## Title: View Employees
### Actor: Manager
### Scenario:
1. Manager has to navigate to the employees page to view employees.
2. Manager can view all employees classified into managers and pharmacists.
### Precondition:
1. Manager must be logged in to the application.
2. Manager must be on the employees page.
### Postcondition:
1. Successful: Manager gets list of all pharmacists and managers.
2. Unsuccessful: Manager gets a blank page with some error message.
3. Exception: Reload the page in case of an error.
### Exception:
1. No database connection.
2. Required page not found.

## Title: Update Profile 
### Actor: Pharmacist
### Scenario:
1. Pharmacist has to navigate to his profile by pressing username.
2. Pharmacist can press the update profile button.
3. Pharmacist will be redirected to update profile page.
4. Pharmacist can update their own phone number, email and address.
5. Pharmacist can press the update button after filling up the updated information.
### Precondition:
1. Pharmacist must be logged in.
2. Pharmacist must be on his/her own profile page. 
### Postcondition:
1. Successful: Pharmacist will be redirected to his/her profile with updated information.
2. Unsuccessful: Pharmacist will stay on the same page and an error message will be shown. 
3. Exception: 
1.Reload the page or stay on the same page in case of an error.
### Exception:
1. No database connection.
2. Update button is faulty.

## Title: Logout
### Actor: Pharmacist
### Scenario:
1. Pharmacist can press the log out button on the side navigation bar to log out from the application.
### Precondition:
1. Pharmacist must be logged in.
2. Pharmacist must be on a page where the side navigation bar is accessible.
### Postcondition:
1. Successful: Pharmacist gets logged out and redirected to the login page.
2. Unsuccessful: Pharmacist stays logged in and sees some sort of error message.
3. Exception: Stay on the same page if possible.
### Exception:
1. Logout button functionality is faulty.
2. Login page not found.

## Title: View all sales
### Actor: Manager
### Scenario:
1. Manager has to navigate to the Sales page.
2. Manager can see all the sales made till that time. 
### Precondition:
1. Manager must be logged in to the system.
2. Manager must be on the sales page.
### Postcondition:
1. Successful: Manager gets all the information about all the sales
2. Unsuccessful: Manager gets a blank page with some error message.
3. Exception: Reload the page in case of an error.
### Exception:
1. No database connection.
2. Required page not found.
3. System crashes.

## Title: Keep Notes
### Actor: Pharmacist
### Scenario: 

**View Notes**
1. Pharmacists have to log into the system so that the home page is loaded.
2. If Pharmacists are on Another page they must navigate to the Home page
3. There will be a Notes widget on the home page where the pharmacist can see all the listed notes.

**Add Notes**
1. Pharmacists have to log into the system so that the home page is loaded.
2.  If Pharmacists are on Another page they must navigate to the Home page
3. There will be a Notes widget in the home and a button to add notes in it.
### Precondition:
1. Pharmacists must be logged in to the system successfully.
2. Pharmacists must be on the home page.
### Postcondition:
1. Successful: Pharmacists are able to view and add notes.
2. Unsuccessful: Notes are not seen in the widget and you can not add new notes.
### Exception:
1. No database connection.
2. Required page not found.
3. System crashes.

## Title: Add
### Actor: Manager
### Scenario:

**Add Employee**
1. Manager has to navigate to the Employees page.
2. The employees page contains an Add button clicking which will allow the manager to add information about a new employee.
3. After filling up the required information there will be a submit button to add the new employee to the database.
 
**Add Medicines**
1. Manager has to navigate to the Medicines page.
2. The Medicines page contains an Add button clicking which will allow the manager to add information about a new Medicines.
3. After filling up the required information there will be a submit button to add the new Medicine to the database.

**Add Company**
1. Manager has to navigate to the Company page.
2. The Company page contains an Add button clicking which will allow the manager to add information about a new Medicines Company.
3. After filling up the required information there will be a submit button to add the new Medicine Company to the database.

**Add Representatives**
1. Manager has to navigate to the Representatives page.
2. The Representatives page contains an Add button clicking which will allow the manager to add information about a new Representatives.
3. After filling up the required information there will be a submit button to add the new Representatives to the database. 
### Precondition:
1. Manager must be logged in to the system.
2. Manager must be on the required page.
3. Manager must fill out the required information.
4. Manager must click the submit button.
### Postcondition:
1. Successful: The new information will be added to the database. 
2. Unsuccessful: No information is added to the database and gets an error message. 
3. Exception: Stays on the same page and displays all the already present information in the database.
### Exception:
1. No database connection.
2. Required page not found.
3. System crashes.

## Title: Change Medicine Stock
### Actor: Pharmacist
### Scenario:
1. Pharmacists have to navigate to the Update Stock page.
2. There will be a search bar and a table of all the listed medicines in the store and beside all the medicines a space to input stock amount and a confirmation button.
3. Pharmacists can use the search bar or scroll to find the desired medicines of which they want to update stock.
### Precondition:
1. Pharmacists must be logged in to the system.
2. Pharmacists must be on the Update Stock page.
3. Pharmacists must fill out the right stock amount and click the confirmation button.
### Postcondition:
1. Successful: The stock amount of the respective medicine gets updated and if the medicine was listed in the shortage list it gets removed automatically.  
2. Unsuccessful: The stock does not get updated.
3. Exception: Stay on the same page and display all medicines with the previous stock.
### Exception:
1. No database connection.
2. Required page not found.
3. System crashes.