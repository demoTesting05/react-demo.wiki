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














