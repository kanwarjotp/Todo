# Dev Notes

Author: Kanwar Singh

API end points to be developed:

1. GET /api/todoitems, gets all to-do items, request body is none, response is an array
2. GET /api/todoitems/{id}, get an ite by id, none, todo items
2a. I want to make, GET /api/todoitems/{search_query}, get an item based on search query, none, array of closest matches
3. POST /api/todoitems, adds a new items, request is todo items, response is also todo items
4. PUT /api/todoutems/{id}, updates an existing item, response is todo item, empty
5. DELETE /api/todoitems/{id}, delete an item, no request body, no response body