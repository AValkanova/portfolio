# API tests: Restful-Booker

A Postman collection that tests the [Restful-Booker](https://restful-booker.herokuapp.com) practice API, a booking service with create, read, update and delete operations and token-based authorization.

## What's covered

**Happy path**

| Request | What it checks |
|---------|----------------|
| Get all bookings | Response is a list, items have a booking id |
| Create booking | Status 200, id is returned, saved data matches what was sent |
| Get booking | The booking created in the previous step can be read back correctly |
| Get auth token | A token is received and saved for later requests |
| Update booking | Changed fields are updated, unchanged fields stay the same | 
| Delete booking | Status 201 (this API returns 201 Created for deletes) |
| Get deleted booking | Status 404, so the booking really is gone | 

**Negative tests**

| Request | Expected result |
|---------|-----------------|
| Update booking without token | 403 Forbidden |
| Login with wrong password | No token, a "reason" is returned |
| Create booking with missing field | 400 Bad Request (see known issue below) |

The collection uses variables ('baseURL', 'token', 'bookingID') and the scripts fill the last two in automatically, so nothing needs to be set up by hand. 

## Known issue

One negative test, **Create booking with missing field**, is expected to fail. The API returns `500 Internal Server Error` for a missing required field, where it should return `400 Bad Request`. The test is written for the correct behaviour, so it stays red until the API is fixed. Details: [BUG-API-01](bugs/BUG-API-01-missing-firstname-returns-500.md).

## Notes

- The credentials in the collection are the public demo credentials from the API's own documentation.
- Tools: Postman, with test scripts written in JavaScript.