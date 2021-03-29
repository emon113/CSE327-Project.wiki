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