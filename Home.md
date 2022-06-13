# Introduction
This document provides an architectural overview of the current user registration flow that allows a user to register itself with RCOM products/services. Also, explains the function and mechanisms used in the current registration process.

# User Types
* Standard User
* Emerald/Admin User

# Registration Flow
![Flowchart (1)](https://user-images.githubusercontent.com/107416170/173371713-c1d5ae83-1da2-467e-b39f-dd317dd07cf0.png)

# Package: RCOM-Raptor-UI_Subscription
The current subscription package contains all the subscription-related components i.e., forms, flows, pages, and hooks that facilitate user registration, verify email, sign in, and reset passwords.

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





