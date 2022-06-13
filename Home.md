# Introduction
This document provides an architectural overview of the current user registration flow that allows a user to register itself with RCOM products/services. Also, explains the function and mechanisms used in the current registration process.

# User Types
* Standard User
* Emerald/Admin User

# Registration Architecture
![API flowchart with swimlanes example (1)](https://user-images.githubusercontent.com/107416170/173407090-97ab26bf-1795-4c57-9337-0a641315b6c5.png)

# Communication
Based on the current architecture, the web app communicates with backend services through the arc web socket application. Every time something happens on the arc side the arc exposes the appropriate event on the WebSocket application that in turn uses backend service(s) to perform the required functionality.
 
For example: Once the user email is verified, the WebSocket application exposes an event called EMAIL_VERIFIED that calls the Sailthru API to create a user account on the Sailthru side, send verified email to the user, send data to Reuters Product Connector and Link Free subscription.

# Authentication
Arc Identity server is responsible for managing user authentication, Once the user is successfully authenticated, it returns the JWT access token and refresh token as a response which is used to create a token scope on the client-side and is used in subsequent requests to access secured content/APIs
![Blank diagram](https://user-images.githubusercontent.com/107416170/173406244-51214d54-467a-48b4-8424-a2f983b2d2a5.png)

# Package: RCOM-Raptor-UI_Subscription
The current subscription package contains all the subscription-related components i.e., forms, flows, pages, and hooks that facilitate user registration, verify email, sign in, and reset passwords.

# Form-Libraries
* react-hook-form
* Yup

# Service Components
## 1. API Proxy (Middleware)
In the current subscription package, this component uses arc identity SDK that allows a user to communicate with the ARC API. It is also responsible for managing the JWT, sign-in, sign-out, registration, and any other self-service account management functions. This component is configured using an environment-specific API origin.
The ARC SDK provides following functions and properties to access ARC Identity features 
* Identity.signUp
* Identity.isLoggedIn 
* Identity.requestResetPassword
* Identity.resetPassword.
* Identity.getUserProfile
* Identity.updateUserProfile
* Identity.requestVerifyEmail
* Identity.verifyEmail
* Identity.updatePassword
* Identity.requestDeleteAccount
* Identity.extendSession
* Identity.requestOTALink
* Identity.redeemOTALink
* Identity.initFacebookLogin
* Identity.facebookSignOn
* Identity.initGoogleLogin
* Identity.googleSignOn
### Arc Custom Fields (Attributes)
The following custom fields are used to keep the user information on the arc side. These field are specific to reuters.com
* Access Code
* Access Code Validated
* Admin
* Afternoon Docket
* Announcements & Offers
* Country
* Daily Docket
* Geolocation
* Industry
* Industry Job Role
* Job Level
* Job Role/Job Area
* Newsletter Subscription
* Organization Account
* Organization Type
* Organization Type Segment
* Subscription Plan
* Subscription Status
* T&C Acceptance
* Registration Type
* Sailthru-uuid
* Reuters Power Up
* Reuters Auto File
* Global Healthcare
* Global Investor
* Technology Roundup
* Sustainable Switch
* Preferred Section
* onboardingOfferedCount

## 2. RCP Proxy
This component uses Reuters product connector API. It exposes the following functions to access subscription and payment-related features
* getZuoraHostPage
* createBillingAccount
* updateBillingAccount
* getBillingAccount
* createOrder
* getPaymentMethods
* getSubscriptions
### The same API is used to populate the following form-fields
* Industry
* Job Level
* Job Role
* Industry Legal


## 3. Sail Thru
This component is used to interact with Sailthru API to add a user to email to the mailing list to send newsletters

# SPA Routing
The routing for the MyView application has been configured using the following static route paths

## My View
* /myview
* /myview/:entity
* /myview/:entity/:value

## Preferences
* /preferences
* /preferences/:section

## Following-Feed
* /following-feed
* /following-feed/:entity  
* /following-feed/:entity/:value

## My-follows:
* /Myfollows
* /Myfollows/:entity
* /Myfollows/:entity/:value

## Saved:
* /Saved

Example: /following-feed/COMPANY/tesla


# RCOM Registration Journey
## Registration Flow
![Flowchart (1)](https://user-images.githubusercontent.com/107416170/173409893-22834acf-8ac9-4fd5-b485-5ac796e5be7e.png)

## Fields Captured
* First Name 
* Last Name
* Email
* Password
* Industry (Optional- Populated using RPC)
* Job Role/Job Area (Optional- Populated using RPC)
* Job Level (optional- Populated using RPC)
* Country/Territory (This field is populated using a static list and calls the native ARC geolocation API that examines the user’s IP Address and returns the country)

## Step one: Sign up
* To start the Registration journey users click on a ‘Register’ button and are directed to the www.reuters.com/signup page
* There is a ‘Register’ button inside the header on every page and also on the article page when a user has reached their article limit
* To start registration the user must enter their name (first name and surname) and also their e-mail address
* The e-mail address will be the ID of their account and must be unique
* If the address they enter already exists they will get an error message when clicking the button at the bottom the screen to ‘Sign Up’
* They are asked to enter a password with a particular format to ensure it is secure
* They are also asked for the industry they are associated with (although this is optional)
* The industries they must select from (in the drop-down list) are controlled by our CRM system Salesforce and are communicated via an API
* The API actually connects to RPC – Reuters Product Connector – which, in turn, makes a call to Salesforce to get the data
* Users will also be asked for a Job Role / Job Area and a Job Level
* The entries in these drop-downs are also controlled by Salesforce and communicated via the same RPC API
* If the user selects ‘Legal Services’ as their Industry then they will only be asked for a Job Role and the entries in the drop-down for Job Role will be   changed to those that are relevant to that Industry
* The user is also asked for their Country/Territory – this field is pre-filled by a Geolocation feature that ‘auto-detects’ where they are
* Geolocation is fulfilled by a native Arc API that examines their IP Address and returns the country
* At the end of this process, the user will see a number of check-boxes
* If the user has selected an Industry the first two check-boxes will be an offer of subscriptions to Newsletters
* The Newsletters that are offered are based on the user’s Industry – this mapping is held inside the UI
* If the user has not selected an Industry they will only be offered one Newsletter
* The next check-box is an agreement to receive updates on Reuters products – this is an agreement to receive marketing communications – about 25% of users will do this
* The final check-box is to agree to the terms and conditions (this is mandatory)
* Once the terms and conditions have been agreed to then the ‘Sign Up’ button is highlighted and can be clicked (provided all of the other mandatory fields are completed)
* At this point – if the email address already exists – they will get this message ‘Something went wrong. Refreshing may help, or try again shortly’ (at the top of the form – see note 1).
* If they are successful in Registering, then the page contents will change to show the ‘Confirmation sent’ message
* Confirmation message format is: ‘A confirmation link has been sent to <email address>. Once you confirm, you’ll be able to access the Reuters website’.


## Step Two: Confirmation and Sign In
* Once a user has signed up then they will be invited to complete their registration by clicking on the link in the confirmation email that is sent to them from Sailthru
* The user clicks on the link and goes to a page where they are told that their email is confirmed
* At this point, they are invited to Sign In
* When they arrive at the page their Arc Identity record is updated ‘email-verified’ is set to True (this happens whether they sign in or not)
* They will enter their email address and password and Sign In
* Once they are authenticated, they are taken to the onboarding screen where they are invited to select Topics that they are interested
* They can either select one or more Topics and click ‘Done’ (to create a My View’ profile) or they can ‘Skip’
* When this page is loaded their Arc Identity record is updated to add to the onboarding counter and set it to be 1 – regardless of whether they add Topics or not
* Nothing is added to the Arc Identity record to show whether Topics were selected or which ones
* If a user has selected some Topics these are added to a separate database managed in AWS – the key to which is the user’s Arc ID
* The page that a user is redirected to after they have been through onboarding depends on a number of things
* All users that select one or more Topics are redirected to the /myview/all/ page where they will see the latest stories associated with those Topics
* Users that have an Industry of ‘Legal Services’ and did not select any Topics will be directed to the /legal/ section page
* All other users will be directed to the homepage

## A successful Registration triggers a number of events
* An Arc Identity record is added containing: email address, password, type of subscription plan, newsletter choices, agreement to receive marketing, the user’s Sailthru ID
* The record has a unique 36-character code which is used to identify the user in analytics and also by other systems
* A user record is created in Sailthru (unless one already exists for that email address – see notes below)
* The Sailthru record has a unique 24-character code which is added to the Arc Identity record to link the accounts
* The user is added to a number of Sailthru lists
* One list is for the sending of the confirmation email – Sailthru list name: ‘Master’
* They will also be added to one or two Newsletter lists (if that have subscribed)
* If they agreed to receive Product information, they will be added to marketing list ‘RCOM- ‘
* They will also have an account created in Salesforce
* They will also have an account create in Eloqua – this account masters their preferences for marketing communications
The Confirmation e-mail is sent to user from Sailthru

## User Accounts in Arc
* When a user registers an account is created for them in Arc – the account is a record that is added to the Arc Identity table
* If the account already exists (as is the case with invited users who have already registered) the account details are overwritten by the new details (excluding the password)

### The record holds the following information
* Arc Identity ID (36 char alpha-numeric)
* Email address
* Password
* Subscription plan type – e.g. ‘Emerald’
* Subscription plan status – e.g. ‘NOT_PAID’
* Contact Type – e.g. ‘reuters-individual’
* Industry
* Job Role
* Job Level / Position
* Location / Country
* Sailthru UID (24 char alpha-numeric)
* Newsletter subscription details
* Eloqua Customer GUID (36 char alpha-numeric)
* Agreement to receive marketing communications (aka ‘opt-in’)
















