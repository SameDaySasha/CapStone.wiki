https://capstone-rc0h.onrender.com/


#
![](https://gcdnb.pbrd.co/images/OJIaQDkOZGAf.png?o=1)

# Core User Stories (for the MVP)

## For Managers

### Listing Creation 
As a manager, I want to be able to create property listings to showcase available properties to potential customers.

### Listing Management 
As a manager, I want to edit or delete listings to ensure that the property details are up-to-date and relevant.

### Showing Scheduling and Management 
As a manager, I want to schedule, reschedule or cancel property showings to effectively manage property visits.

### Bid Management (Stretch Goal)
As a manager, I want to review and manage bids (accept, decline, counter with a final offer) to negotiate the property price with potential customers.

### Analytics (Stretch Goal) 
As a manager, I want to track the performance metrics of listings and showings to make informed business decisions.

## For Customers

### View Listings 
As a customer, I want to view property listings to find properties that match my criteria.

### Attend Showings (Stretch)
As a customer, I want to RSVP and change my mind about showings to visit the properties I am interested in.

### Bid on Properties 
As a customer, I want to place, counter, or finalize bids on properties to negotiate the purchase price.

# Stretch Goal User Stories (For Salespeople, if time permits)

## Team Management (for Managers) 
As a manager, I want to invite salespeople to my team and oversee their performance to expand the business operations.

## Listing and Showing Management (for Salespeople) 
As a salesperson, I want to create and manage listings and showings to assist the manager in handling business operations.

## View Performance Metrics (for Salespeople) 
As a salesperson, I want to view my performance metrics to track my sales and improve performance.


**API Documentation**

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
   - [Update Bid Status](#update-bid-status)
   - [Delete a Bid](#delete-a-bid)
5. [Showing Routes](#showing-routes)
   - [Create a Showing](#create-a-showing)
   - [Update a Showing](#update-a-showing)
   - [Review a Showing](#review-a-showing)
   - [Delete a Showing](#delete-a-showing)
   - [RSVP for a Showing](#rsvp-for-a-showing)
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

### Get All Listings

**Endpoint:**
- URL: `/listings`
- Method: GET

**Headers:**
- Content-Type: application/json

**Description:**
This endpoint retrieves all the listings available in the database. It is primarily used to display the listings on the home page of the website. This route does not require authentication.

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  [
    {
      "id": 1,
      "created_by": 1, 
      "title": "Beautiful Family Home",
      "description": "A lovely 4-bedroom family home with a large backyard.",
      "address": "123 Main St",
      "city": "Springfield",
      "state": "FL",
      "country": "USA",
      "zip_code": "12345",
      "price": 500000.00,
      "main_image": "url/to/main/image1.jpg",
      "created_at": "2023-09-14T10:00:00Z",
      "updated_at": "2023-09-14T10:00:00Z"
    },
    {
      "id": 2,
      "created_by": 1,  
      "title": "Modern Apartment",
      "description": "A modern 2-bedroom apartment in the city center.",
      "address": "456 Elm St",
      "city": "Springfield",
      "state": "FL",
      "country": "USA",
      "zip_code": "12346",
      "price": 300000.00,
      "main_image": "url/to/main/image2.jpg",
      "created_at": "2023-09-14T10:05:00Z",
      "updated_at": "2023-09-14T10:05:00Z"
    }
  ]

**Error Response:**
- Status Code: 500
- Body:
  ```json
  {
    "error": "Error with GetAllListingsRoute",
    "message": "Internal server error"
  }

### Get Listing by ID

**Description:**
This endpoint retrieves the details of a specific listing by its ID. It is utilized to display detailed information about a particular listing on its individual page.

- Require Authentication: Yes

**Request:**
- URL: `/listings/<int:id>`
- Method: GET
- Headers:
  - Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 1,
    "created_by": 1, 
    "title": "Beautiful Family Home",
    "description": "A lovely 4-bedroom family home with a large backyard.",
    "address": "123 Main St",
    "city": "Springfield",
    "state": "FL",
    "country": "USA",
    "zip_code": "12345",
    "price": 500000.00,
    "main_image": "url/to/main/image1.jpg",
    "created_at": "2023-09-14T10:00:00Z",
    "updated_at": "2023-09-14T10:00:00Z"
  }

**Error Responses:**
- If the listing ID does not exist:
  - Status Code: 404
  - Body:
    ```json
    {
      "error": "Error with GetListingByIDRoute",
      "message": "Listing not found"
    }
- If there is a server error:
  - Status Code: 500
  - Body:
    ```json
    {
      "error": "Error with GetListingByIDRoute",
      "message": "Internal server error"
    }

### Create New Listing

**Description:**
This endpoint allows the manager to create a new listing. It is essential for adding new properties to the platform.

- Require Authentication: Yes

**Request:**
- URL: `/listings`
- Method: POST
- Headers:
  - Content-Type: application/json
- Body:
  ```json
  {
    "title": "Spacious Loft",
    "description": "A modern and spacious loft in the city center.",
    "address": "456 High St",
    "city": "Springfield",
    "state": "FL",
    "country": "USA",
    "zip_code": "12345",
    "price": 750000.00,
    "main_image": "url/to/main/image.jpg"
  }

**Successful Response:**
- Status Code: 201
- Body:
  ```json
  {
    "id": 2,
    "created_by": 1,  
    "title": "Spacious Loft",
    "description": "A modern and spacious loft in the city center.",
    "address": "456 High St",
    "city": "Springfield",
    "state": "FL",
    "country": "USA",
    "zip_code": "12345",
    "price": 750000.00,
    "main_image": "url/to/main/image.jpg",
    "created_at": "2023-09-14T12:00:00Z",
    "updated_at": "2023-09-14T12:00:00Z"
  }

**Error Responses:**
- If there are missing fields or other validation errors, a 400 status code will be returned along with a JSON object containing error messages.
  - Status Code: 400
  - Body:
    ```json
    {
      "errors": {
        "title": ["Title can't be blank"],
        "price": ["Price must be a positive number"]
      }
    }

### Update Listing

**Description:**
This endpoint allows the manager to update the details of an existing listing. This functionality is crucial for maintaining the accuracy and relevance of the property listings on the platform.

- Require Authentication: Yes

**Request:**
- URL: `/listings/<int:id>`
- Method: PUT
- Headers:
  - Content-Type: application/json
- Body:
  ```json
  {
    "title": "Modern Loft",
    "description": "A newly renovated and modern loft in the city center.",
    "address": "456 High St, Suite 101",
    "city": "Springfield",
    "state": "FL",
    "country": "USA",
    "zip_code": "12345",
    "price": 765000.00,
    "main_image": "url/to/new/main/image.jpg"
  }

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 2,
    "created_by": 1, 
    "title": "Modern Loft",
    "description": "A newly renovated and modern loft in the city center.",
    "address": "456 High St, Suite 101",
    "city": "Springfield",
    "state": "FL",
    "country": "USA",
    "zip_code": "12345",
    "price": 765000.00,
    "main_image": "url/to/new/main/image.jpg",
    "created_at": "2023-09-14T12:00:00Z",
    "updated_at": "2023-09-14T14:00:00Z"
  }

**Error Responses:**
- If the listing with the given ID does not exist:
  - Status Code: 404
  - Body:
    ```json
    {
      "errors": {
        "detail": "Listing not found"
      }
    }
- If there are missing fields or other validation errors:
  - Status Code: 400
  - Body:
    ```json
    {
      "errors": {
        "title": ["Title can't be blank"],
        "price": ["Price must be a positive number"]
      }
    }

### Delete Listing

**Description:**
This endpoint allows the manager to remove a listing from the platform. This could be due to various reasons including the property being sold, withdrawn from the market, etc.

- Require Authentication: Yes

**Request:**
- URL: `/listings/<int:id>`
- Method: DELETE
- Headers:
  - Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "message": "Listing deleted successfully"
  }

**Error Responses:**
- If the listing with the given ID does not exist:
  - Status Code: 404
  - Body:
    ```json
    {
      "errors": {
        "detail": "Listing not found"
      }
    }
- If the user trying to delete the listing is not authenticated or not the manager:
  - Status Code: 403
  - Body:
    ```json
    {
      "errors": {
        "detail": "Permission denied"
      }
    }

### Create a Showing

**Description:**
This endpoint allows the manager to create a new showing for a specific listing. The manager needs to specify the listing ID, the time of the showing, and the initial status of the showing.

- Require Authentication: Yes (Manager Only)

**Request:**
- URL: `/listings/<int:listing_id>/showings`
- Method: POST
- Headers:
  - Content-Type: application/json
- Body:
  ```json
  {
    "time": "2023-09-20T14:00:00Z",
    "status": "Open"
  }

**Successful Response:**
- Status Code: 201
- Body:
  ```json
  {
    "id": 1,
    "created_by": 1,
    "listing_id": 1,
    "time": "2023-09-20T14:00:00Z",
    "status": "Open",
    "created_at": "2023-09-15T10:00:00Z",
    "updated_at": "2023-09-15T10:00:00Z"
  }

### Update a Showing

**Description:**
This endpoint allows a manager to update the details of a showing, such as changing the time or updating the status. The manager needs to specify the listing ID and the showing ID to update a specific showing.

- Require Authentication: Yes (Manager Only)

**Request:**
- URL: `/listings/<int:listing_id>/showings/<int:showing_id>`
- Method: PUT
- Headers:
  - Content-Type: application/json
- Body:
  ```json
  {
    "time": "2023-09-20T15:00:00Z",
    "status": "Closed"
  }

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 1,
    "created_by": 1,
    "listing_id": 1,
    "time": "2023-09-20T15:00:00Z",
    "status": "Closed",
    "created_at": "2023-09-15T10:00:00Z",
    "updated_at": "2023-09-19T10:00:00Z"
  }

### Review a Showing

**Description:**
This endpoint allows users to view the details of a scheduled showing for a particular listing. It can be used to populate a widget on the listing page, displaying the time and status of the showing. This helps potential customers to be aware of the upcoming showings for a specific listing.

- Require Authentication: No

**Request:**
- URL: `/listings/<int:listing_id>/showings/<int:showing_id>`
- Method: GET
- Headers:
  - Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "id": 1,
    "created_by": 1,
    "listing_id": 1,
    "time": "2023-09-20T15:00:00Z",
    "status": "Open",
    "created_at": "2023-09-15T10:00:00Z",
    "updated_at": "2023-09-19T10:00:00Z"
  }

### Delete a Showing

**Description:**
This endpoint allows the listing manager to delete a scheduled showing. It helps in managing and updating the showing schedule effectively, ensuring that canceled or outdated showings are removed from the system promptly.

- Require Authentication: Yes

**Request:**
- URL: `/listings/<int:listing_id>/showings/<int:showing_id>`
- Method: DELETE
- Headers:
  - Content-Type: application/json

**Successful Response:**
- Status Code: 200
- Body:
  ```json
  {
    "message": "Showing successfully deleted"
  }

**Error Response:**
- Status Code: 400
- Body:
  ```json
  {
    "error": "Error with deleteShowingRoute - Showing not found"
  }
- or
- Status Code: 403
- Body:
  ```json
  {
    "error": "Error with deleteShowingRoute - Unauthorized access"
  }
### RSVP for a Showing

**Description:**
***(Stretch)***
This endpoint allows a customer to RSVP for a showing. It helps in organizing the showings more effectively by keeping a track of interested customers. The RSVP system will facilitate better communication between the listing managers and potential buyers.

- Require Authentication: Yes

**Request:**
- URL: `/listings/<int:listing_id>/showings/<int:showing_id>/rsvp`
- Method: POST
- Headers:
  - Content-Type: application/json
- Body:
  ```json
  {
    "user_id": 12345
  }

**Successful Response:**
- Status Code: 201
- Body:
  ```json
  {
    "message": "RSVP successfully created",
    "showing": {
      "id": 1,
      "listing_id": 101,
      "time": "2023-10-01T15:00:00Z",
      "status": "Open",
      "created_at": "2023-09-14T10:00:00Z",
      "updated_at": "2023-09-14T10:00:00Z",
      "rsvps": [
        {
          "user_id": 12345,
          "username": "johndoe",
          "rsvp_time": "2023-09-15T10:00:00Z"
        }
      ]
    }
  }

**Error Response:**
- Status Code: 400
- Body:
  ```json
  {
    "error": "Error with rsvpRoute - Invalid input data"
  }
- or
- Status Code: 403
- Body:
  ```json
  {
    "error": "Error with rsvpRoute - Unauthorized access"
  }
## Bid Routes

### Place a Bid

**Description:**
**(Stretch Goal):**This endpoint allows a customer to place a bid on a listing. It is a crucial function that enables the bidding system where potential buyers can place bids on listings they are interested in.

- Require Authentication: Yes

**Request:**
- URL: `/listings/<int:listing_id>/bids`
- Method: POST
- Headers:
  - Content-Type: application/json
- Body:
  ```json
  {
    "amount": 250000.00,
    "status": "pending"
  }

**Successful Response:**
- Status Code: 201
- Body:
  ```json
  {
    "message": "Bid successfully placed",
    "bid": {
      "id": 1,
      "created_by": 12345,
      "listing_id": 101,
      "amount": 250000.00,
      "status": "pending",
      "created_at": "2023-09-15T10:00:00Z",
      "updated_at": "2023-09-15T10:00:00Z"
    }
  }

**Error Response:**
- Status Code: 400
- Body:
  ```json
  {
    "error": "Error with placeBidRoute - Invalid input data"
  }
- or
- Status Code: 403
- Body:
  ```json
  {
    "error": "Error with placeBidRoute - Unauthorized access"
  }
### Update Bid Status

**Endpoint:**

- URL: `/bids/<int:bid_id>/status`
- Method: POST
- Headers:
  - Content-Type: application/json
  - Authorization: Bearer {token}
- Body:
  ```json
  {
    "action": "counter", // Can be 'accept', 'decline', or 'counter'
    "amount": 500000 // Required if action is 'counter'
  }

**Successful Response:**

- Status Code: 200
- Body:
  ```json
  {
    "message": "Bid status updated successfully",
    "bid": {
      "id": 1,
      "listing_id": 1,
      "amount": 500000,
      "status": "countered",
      "created_at": "2023-09-20T10:00:00Z",
      "updated_at": "2023-09-20T10:30:00Z"
    }
  }

**Error Response:**

- Status Code: 400/403/404
- Body:
  ```json
  {
    "error": "Detailed error message"
  }

### Delete A Bid

**Endpoint:**

- URL: `/bids/<int:bid_id>`
- Method: DELETE
- Headers:
  - Content-Type: application/json
  - Authorization: Bearer {token}

**Description:**
This endpoint allows a user to delete a bid, typically as a response to a rejection from the other party. Deleting a bid is a definitive action and once a bid is deleted, it cannot be retrieved. This is a critical part of the bid negotiation process, providing a means to close a bid dialogue that won't proceed to a sale.

**Successful Response:**

- Status Code: 200
- Body:
  ```json
  {
    "message": "Bid successfully deleted",
    "bid_id": 1
  }

**Error Response:**

- Status Code: 400/403/404
- Body:
  ```json
  {
    "error": "Detailed error message"
  }

## Image Routes

### Add Images to a Listing 

**Description:**
Allows the manager to add additional images to a listing to enhance the visual representation of the property.

**Require Authentication:** True (Manager Only)

**Request:**

- URL: `/listings/<int:listing_id>/images`
- Method: POST
- Headers:
  - Content-Type: application/json
- Body:
  ```json
  {
    "url": "http://example.com/path/to/image.jpg"
  }

**Successful Response:**

- Status Code: 201
- Body:
  ```json
  {
    "id": 101,
    "listing_id": 1,
    "url": "http://example.com/path/to/image.jpg",
    "created_at": "2023-09-15T10:00:00Z",
    "updated_at": "2023-09-15T10:00:00Z"
  }

**Error Response:**

- Status Code: 400
- Body:
  ```json
  {
    "error": "Invalid input data"
  }
- Status Code: 403
- Body:
  ```json
  {
    "error": "Forbidden, only managers can add images to listings"
  }
### View Images for a Listing 

**Description:**
Allows users to view all the images attached to a specific listing. This would typically be used to populate an image gallery or carousel on the listing detail page.

**Require Authentication:** False

**Request:**

- URL: `/listings/<int:listing_id>/images`
- Method: GET
- Headers:
  - Content-Type: application/json

**Successful Response:**

- Status Code: 200
- Body:
  ```json
  {
    "images": [
      {
        "id": 101,
        "listing_id": 1,
        "url": "http://example.com/path/to/image1.jpg",
        "created_at": "2023-09-15T10:00:00Z",
        "updated_at": "2023-09-15T10:00:00Z"
      },
      {
        "id": 102,
        "listing_id": 1,
        "url": "http://example.com/path/to/image2.jpg",
        "created_at": "2023-09-15T10:05:00Z",
        "updated_at": "2023-09-15T10:05:00Z"
      }
    ]
  }

**Error Response:**

- Status Code: 404
- Body:
  ```json
  {
    "error": "Listing not found"
  }
