# API Documentation

This documentation provides detailed information about the API endpoints of my application, including examples of JSON inputs and outputs for both successful and error cases. The idea is to use these examples directly in Postman or for fetch requests in my application.

## Table of Contents

1. [User Routes](#user-routes)
   - [Get User by ID](#get-user-by-id)
2. [Authentication Routes](#authentication-routes)
   - [Authenticate](#authenticate)
   - [Login](#login)
   - [Logout](#logout)
   - [Sign Up](#sign-up)
3. [Listing Routes](#listing-routes)
   - [Get All Listings](#get-all-listings)
   - [Get Listing by ID](#get-listing-by-id)
   - [Create New Listing](#create-new-listing)
   - [Update Listing](#update-listing)
   - [Delete Listing](#delete-listing)
4. [Bid Routes](#bid-routes)
   - [Place a Bid](#place-a-bid)
   - [View All Bids](#view-all-bids)
   - [Accept, Decline or Counter a Bid](#accept-decline-or-counter-a-bid)
5. [Showing Routes](#showing-routes)
   - [Create a Showing](#create-a-showing)
   - [RSVP for a Showing](#rsvp-for-a-showing)
   - [View All Showings](#view-all-showings)
6. [Image Routes](#image-routes)
   - [Add Images to a Listing](#add-images-to-a-listing)
   - [View Images for a Listing](#view-images-for-a-listing)

## User Routes

### Get User by ID

**Endpoint:**
- URL: `/users/<int:id>`
- Method: GET

**Headers:**
- Content-Type: application/json

**Description:**
This endpoint is used for various purposes such as viewing a user's profile, editing a user's profile, verifying a user's details, tracking user activity, facilitating user communication, and for admin dashboard functionalities.

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 1,
    "username": "johndoe",
    "email": "johndoe@example.com",
    "created_at": "2023-09-14T10:00:00Z",
    "updated_at": "2023-09-14T10:00:00Z"
  }

## Authentication Routes

### Authenticate

**Description:**
This endpoint is used to authenticate a user's session. It verifies whether a user is logged in and returns the user's details if they are authenticated.

- Require Authentication: False

**Request:**
- URL: `/auth`
- Method: GET
- Body: N/A

**Headers:**
- Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 1,
    "username": "johndoe",
    "email": "johndoe@example.com",
    "created_at": "2023-09-14T10:00:00Z",
    "updated_at": "2023-09-14T10:00:00Z"
  }

**Error Response:**
- Status Code: 401
- Body:
  ```json
  {
    "errors": ["Unauthorized"]
  }

### Login

**Description:**
This endpoint is used to log a user into the application. It requires the user's email and password for authentication.

- Require Authentication: False

**Request:**
- URL: `/auth/login`
- Method: POST
- Body: 
  ```json
  {
    "email": "johndoe@example.com",
    "password": "123456"
  }
- Headers:
  - Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 1,
    "username": "johndoe",
    "email": "johndoe@example.com",
    "created_at": "2023-09-14T10:00:00Z",
    "updated_at": "2023-09-14T10:00:00Z"
  }

**Error Response:**
- Status Code: 401
- Body:
  ```json
  {
    "errors": ["Invalid email or password"]
  }

### Logout

**Description:**
This endpoint is used to log a user out of the application. It ends the user's session and redirects them to the login page.

- Require Authentication: True

**Request:**
- URL: `/auth/logout`
- Method: GET
- Body: N/A
- Headers:
  - Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "message": "User logged out"
  }

**Error Response:**
- Status Code: 401
- Body:
  ```json
  {
    "errors": ["Unauthorized"]
  }

### Sign Up

**Description:**
This endpoint allows a new user to sign up for the application. It requires the user to provide a username, email, and password.

- Require Authentication: False

**Request:**
- URL: `/auth/signup`
- Method: POST
- Body: 
  ```json
  {
    "username": "demoUser",
    "email": "newuser@example.com",
    "password": "password123"
  }
- Headers:
  - Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 2,
    "username": "demoUser",
    "email": "newuser@example.com"
  }

**Error Response:**
- Status Code: 401
- Body:
  ```json
  {
    "errors": ["error message 1", "error message 2"]
  }


