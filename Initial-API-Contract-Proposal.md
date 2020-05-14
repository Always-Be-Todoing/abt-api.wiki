# Initial API Contract Proposal

This is a work in progress. The goal of this document is to define version 1.0, the [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product), of the API contract. Below are just some thoughts for the json structure of different endpoints.

## /todo GET JSON Structure

At the most basic level, the todo list is returned on the GET. Each todo has a `todoTitle` and `todoComplete` value.

```json
{
  "todoList": [
    {
      "todoTitle": "Take out the trash",
      "todoComplete": false
    },
    {
      "todoTitle": "Walk the dog",
      "todoComplete": true
    },
    {
      "todoTitle": "Make dinner",
      "todoComplete": true
    }
  ]
}
```