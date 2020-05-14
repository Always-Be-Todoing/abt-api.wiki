This is a work in progress. The goal of this document is to define version 1.0, the [MVP](https://en.wikipedia.org/wiki/Minimum_viable_product), of the API contract. Below are just some thoughts for the json structure of different endpoints.

## /todo GET JSON Structure

At the most basic level, the todo list is returned on the GET. Each todo has a `guid`, `todoTitle`, and `todoComplete` value.

```json
{
  "todoList": [
    {
      "guid": "04e947a3-30d0-4142-a985-2378f2a564c2",
      "todoTitle": "Take out the trash",
      "todoComplete": false
    },
    {
      "guid": "f2827f88-532a-429a-a4c0-69ecea5284a0",
      "todoTitle": "Walk the dog",
      "todoComplete": true
    },
    {
      "guid": "ddbce5f4-4071-453a-bd2f-a666a5000221",
      "todoTitle": "Make dinner",
      "todoComplete": true
    }
  ]
}
```