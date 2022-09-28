# Database Schema
![Intent - Database Schema](https://github.com/coucode/intent/blob/main/assets/database_schema.png)

# Backend Routes

## Users
| **Method** | **Route**      | **Description**                       |
|------------|----------------|---------------------------------------|
|     GET    | /api/users     | Returns the information for all users |
|     GET    | /api/users/:id | Returns the information for one user  |

## Sessions
| **Method** | **Route**        | **Description**                                |
|------------|------------------|------------------------------------------------|
|     GET    | /api/auth/       | Returns the information for the logged in user |
|    POST    | /api/auth/signup | Signs a new user up                            |
|    POST    | /api/auth/login  | Logs in a user                                 |
|   DELETE   | /api/auth/       | Logs out a user                                |

## Categories
| **Method** | **Route**         | **Description**                                                   |
|------------|-------------------|-------------------------------------------------------------------|
|     GET    | /api/category/all | Returns all of the categories associated with the logged in user  |
|     GET    | /api/category/:id | Returns the information for a specific category                   |
|    POST    | /api/category/new | Creates a new category                                            |
|     PUT    | /api/category/:id | Updates an existing category                                      |
|   DELETE   | /api/category/:id | Deletes an existing category                                      |

## Topics
| **Method** | **Route**                            | **Description**                                        |
|------------|--------------------------------------|--------------------------------------------------------|
|     GET    | /api/category/:categoryId/topics/    | Returns all of the topics associated with the category |
|     GET    | /api/category/:categoryId/topics/:id | Returns the information for a specific topic           |
|    POST    | /api/category/:categoryId/topics/new | Creates a new topic                                    |
|     PUT    | /api/category/:categoryId/topics/:id | Updates an existing topic                              |
|   DELETE   | /api/category/:categoryId/topics/    | Deletes an existing topic                              |

## Steps
| **Method** | **Route**                                           | **Description**                                    |
|------------|-----------------------------------------------------|----------------------------------------------------|
|     GET    | /api/category/:categoryId/topics/:topicId/steps     | Returns all of the steps associated with the topic |
|    POST    | /api/category/:categoryId/topics/new                | Creates a new step                                 |
|     PUT    | /api/category/:categoryId/topics/:topicId/steps/:id | Updates an existing step                           |
|   DELETE   | /api/category/:categoryId/topics/:topicId/steps/:id | Deletes an existing step                           |

## Scores
| **Method** | **Route**                     | **Description**                                     |
|------------|-------------------------------|-----------------------------------------------------|
|     GET    | /api/topics/:topicId/scores   | Returns all of the scores associated with the topic |
|    POST    | /api/steps/:stepId/scores/new | Creates a new score entry for a particular step     |
|     PUT    | /api/steps/:stepId/scores/:id | Updates an existing score for a step                |
|   DELETE   | /api/steps/:stepId/scores/:id | Deletes an existing score for a step                |
|   DELETE   | /api/topics/:topicId/scores   | Deletes all scores related to a topic               |