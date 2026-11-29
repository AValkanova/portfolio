# BUG-API-01: Creating a booking without firstname returns 500 Internal Server Error

**Environment:** Postman, macOS, restful-booker.herokuapp.com

**Endpoint:** POST /booking

**Severity:** Low

**Steps to reproduce:**
1. Send a POST request to https://restful-booker.herokuapp.com/booking
2. Set the header Accept: application/json
3. Use this JSON body (firstname is missing):

   {
       "lastname": "Test",
       "totalprice": 150,
       "depositpaid": true,
       "bookingdates": {
           "checkin": "2026-12-01",
           "checkout": "2026-12-05"
       },
       "additionalneeds": "Breakfast"
   }

**Expected result:** The server rejects the request with status 400 Bad Request and a message saying that firstname is required. No booking is created.

**Actual result:** The server returns 500 Internal Server Error. Response body: Internal Server Error.

**Related test:** "Create booking with missing field" in the Negative tests folder of the Postman collection (expected to fail).