# Ubuntu-Budget-Team
Ubuntu Budget is a user-friendly personal budget tracking mobile application developed by a team of four students: Sibusiso Mhlongo, Brian Mlambo, Thando Nkoane, and Nomndeni Mdakane. The application is built using Kotlin in Android Studio.
Ubuntu Budget Application - User Guide


1. Application Overview

Ubuntu Budget is a personal finance management application that helps users track their expenses, manage budgets by category,
and maintain financial discipline. The application allows users to:

- Create a secure user account
- Add custom spending categories
- Record expenses with receipt images
- View transaction history
- Monitor budget vs actual spending
- Set monthly income and category limits

2. System Requirements

- Android 7.0 (API level 24) or higher
- Minimum 100MB free storage space
- Camera permission (optional, for receipt photos)
- Storage permission (optional, for uploading documents)

3. Installation Instructions

Method 1: Android Studio Installation (For Developers)
1. Clone the repository to your local machine
2. Open the project in Android Studio
3. Connect your Android device via USB or start an emulator
4. Click the "Run" button (green triangle) in Android Studio
5. Select your device from the list

Method 2: Direct APK Installation

1. Download the UbuntuBudget.apk file to your Android device
2. Open the APK file
3. If prompted, enable "Install from unknown sources" in Settings
4. Click "Install"
5. Click "Open" after installation completes


4. Step-by-Step User Guide

Step 1: Launch the Application

Locate the Ubuntu Budget icon on your device's home screen or app drawer and tap to open it.

The Main Activity screen will appear with two options:
- GET STARTED "Register" button for new users
- "Login" link for existing users


Step 2: Create a New Account (Registration)

Follow these steps to register as a new user:

1. On the Main Activity screen, tap the "Register" button

2. You will be presented with the Registration form containing the following fields:

 	Field Name	                    Description		                                             Example
 	************************************************************************************************************
	Name		                        Your first name 	                                          John
	Surname		                      Your last name		                                          Doe
	Email		                        Valid email address	                                        john.doe@example.com
 	Password	                      8+ chars with uppercase, lowercase, number, special char	  Ch&&sec@ke99!

3. Enter your personal information in each field

4. Tap the "Register" button at the bottom of the screen

5. Validation checks performed by the application:
   - All fields must be completed
   - Email must be in valid format
   - Password must meet security requirements:
     - Minimum 8 characters
     - At least one uppercase letter (A-Z)
     - At least one lowercase letter (a-z)
     - At least one number (0-9)
     - At least one special character (@$!%*?&)

6. Upon successful registration, you will see a "Registration successful" message

7. The application will automatically navigate you to the Login screen


Step 3: Log In to Your Account

Follow these steps to log in after registration:

1. On the Login screen, locate the two input fields:

	Field Name		                      Description
	************************************************************************
	Email			            The email address used during registration 
	Password		          The password created during registration 

2. Enter your registered email address

3. Enter your password

4. Tap the "Login" button

5. The application will verify your credentials against the secure database

6. Upon successful login, you will see a "Login successful" message

7. The application will automatically navigate you to the Home screen


Step 4: Access the Home Screen Dashboard

After successful login, you will see the Home screen with the following elements:

- User name and email displayed at the top
- Profile picture area
- Seven navigation buttons for accessing different features:

	Button Name		                Function
	*************************************************************
	Profile			          View and edit personal information
	Add Category		      Create spending categories
	Add Expenses		      Record new expenses
	View Transactions	    See all recorded expenses
	Budget Overview		    Monitor spending vs budget
	Settings		          Configure app preferences
	Logout			          Sign out of the application


Step 5: Set Up Your Profile (Recommended First Step)

Before adding expenses, complete your profile:

1. Tap the "Profile" button on the Home screen

2. Complete the following fields:

	Field Name		Description			Requirement
	********************************************************************
  Full Name		      Your complete name		              Required
	ID Number		      Your identification number	        Required
	Address			      Your physical address		            Required
  Monthly Income 		Your total monthly earnings	        Required
	Profile Picture 	Optional photo 			                Optional
	Bank Statement 		PDF document upload 		            Required

3. To add a profile picture:
   - Tap "Change Photo"
   - Choose "Take Photo" to use camera, or "Choose from Gallery" to select existing image

4. After completing all required fields, tap "Save Details"

5. You will see a "Profile updated successfully" confirmation


Step 6: Create Spending Categories

Categories help organize your expenses by type:

1. Tap the "Add Category" button on the Home screen

2. Complete the category form:

   	Field Name		    Description					                                          Example
	********************************************************************************************************
  	Category Name 		Name of the expense category			                  Groceries, Transport, Utilities
   	Description		    Brief description of what this category covers	        Monthly food shopping
   	Monthly Limit 		Maximum amount to spend in this category per month 	            5000.00

3. Tap "Save Category"

4. Your new category will appear in the list below the form

5. Repeat this process to create all needed categories (e.g., Food, Transport, Entertainment, Utilities, Rent)


Step 7: Add Your First Expense

1. Tap the "Add Expenses" button on the Home screen

2. Complete the expense form:

	Field Name		    Description			                    Instructions
 	********************************************************************************************************************
   	Date			      Transaction date 		        Tap the field to open date picker
 	  Start Time 		  Begin time of expense		    Tap to open time picker
 	  End Time		    End time of expense		      Tap to open time picker 
 	  Description		  What the expense was for	  Enter detailed description 
   	Category 		    Spending category 		      Select from dropdown list 
   	Expense Type 		Payment method 			        Cash, Card Payment, EFT, Fixed Expense, Variable Expense
   	Amount 			    Cost of the expense		      Enter numeric value
   	Receipt Image		Photo of receipt 		        Optional - tap "Add Receipt"

3. To add a receipt image:
   - Tap "Add Receipt"
   - Select "Take Photo" to capture receipt with camera
   - Select "Choose from Gallery" to select existing receipt image

4. Verify all information is correct

5. Tap the "Save Expense" button

6. You will see an "Expense saved successfully" confirmation


Step 8: View Your Transactions

1. Tap the "View Transactions" button on the Home screen

2. The screen displays a list of all recorded expenses with:
   - Transaction date
   - Category name
   - Description
   - Amount (colored red for expenses, green for income)
   - Expense type

3. To view transaction details:
   - Tap any transaction in the list
   - Select "View Details" from the options menu

4. To delete a transaction:
   - Tap the transaction in the list
   - Select "Delete Transaction"
   - Confirm deletion when prompted


Step 9: Monitor Budget Overview

1. Tap the "Budget Overview" button on the Home screen

2. The screen displays:
	
	Section 		Information Provided
	*******************************************************************************
   	Period 			      Current month and year
   	Total Spent 		  Sum of all expenses for the period
   	Budget Status 		Within budget, Over budget, or Budget fully utilized
  	Remaining Budget	Amount left to spend
   	Categories 		    Individual category spending with progress bars

3. The color indicators show your budget health:
   - Green: Within budget (under 80% of limit)
   - Orange: Approaching limit (80-99% of limit)
   - Red: Over budget (100% or more of limit)


Step 10: Configure Application Settings

1. Tap the "Settings" button on the Home screen

2. Available settings options:

	Setting 		Description
	****************************************************************
	  Dark Mode 		    Toggle between light and dark theme
   	Budget Limit 		  Set default budget alert threshold
   	Alert Limit 		  Configure spending notification limits
   	Clear All Data 		Delete all expense records
   	Logout 			      Sign out of the application


Step 11: Log Out of the Application

1. Tap the "Logout" button on the Home screen

2. A confirmation dialog will appear: "Are you sure you want to logout?"

3. Tap "Yes" to confirm or "No" to cancel

4. You will be returned to the Main Activity screen
