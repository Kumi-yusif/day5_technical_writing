# DAY 5 ASSIGNMENT: TECHNICAL WRITING

## A) USER MANUAL PROCEDURE

### Topic: How to Create a GitHub Repository and Make Your First Commit

### 1. Introduction

GitHub is an online platform that allows developers to store, manage, and share their code. Git is a tool used to track changes in project files.

This procedure explains how a beginner can create a GitHub repository, connect it to a local project, and make the first commit.

### 2. Prerequisites

Before starting, the user needs:

1. A computer with internet access.
2. A GitHub account.
3. Git installed on the computer.
4. A terminal or command-line application.
5. A basic understanding of folders and files.
6. Git configured with a username and email address.

### 3. Step-by-Step Procedure

**Step 1: Open the GitHub website.**

Action: Open a web browser and visit https://github.com.

Expected result: The GitHub homepage appears.

**Step 2: Sign in to GitHub.**

Action: Enter your GitHub username and password.

Expected result: Your GitHub dashboard opens.

**Step 3: Open the new repository page.**

Action: Click the New repository option.

Expected result: The repository creation page appears.

**Step 4: Enter the repository name.**

Action: Type `aheen_day_two` in the repository name field.

Expected result: The repository name appears in the field.

**Step 5: Create the repository.**

Action: Click the Create repository button.

Expected result: A new repository is created on GitHub.

**Step 6: Open the terminal.**

Action: Launch the terminal application on your computer.

Expected result: A command-line window opens.

**Step 7: Create a project folder.**

Action: Run `mkdir aheen_day_2`.

Expected result: A new folder named `aheen_day_2` is created.

**Step 8: Enter the project folder.**

Action: Run `cd aheen_day_2`.

Expected result: The terminal moves into the project folder.

**Step 9: Initialize Git.**

Action: Run `git init`.

Expected result: Git initializes a new local repository.

**Step 10: Create a README file.**

Action: Run `echo "# My First GitHub Project" > README.md`.

Expected result: A README.md file is created.

**Step 11: Stage the file.**

Action: Run `git add README.md`.

Expected result: The README file is added to the staging area.

**Step 12: Make the first commit.**

Action: Run `git commit -m "Initial commit"`.

Expected result: Git saves the first commit in the local repository.

**Step 13: Set the main branch.**

Action: Run `git branch -M main`.

Expected result: The current branch is named main.

**Step 14: Connect the GitHub repository.**

Action: Run `git remote add origin https://github.com/YOUR-USERNAME/aheen_day_two.git`, replacing YOUR-USERNAME with your GitHub username.

Expected result: The local repository is connected to GitHub.

**Step 15: Upload the project.**

Action: Run `git push -u origin main`.

Expected result: The committed README file is uploaded to GitHub.

### 4. Screenshot Description

**Screenshot 1: GitHub Repository**

The screenshot should show the newly created GitHub repository named `aheen_day_two`. It should display the repository name and its main page.

**Screenshot 2: Terminal Commit**

The screenshot should show the terminal after running the `git commit -m "Initial commit"` command. It should display a successful commit message.

**Screenshot 3: Successful GitHub Upload**

The screenshot should show the GitHub repository containing the uploaded README.md file.

### 5. Troubleshooting

**Common problem: Authentication failed when pushing to GitHub.**

This error can happen when the user enters an incorrect password or has not configured GitHub authentication.

**Solution:**
- Check that the GitHub username is correct.
- Make sure GitHub authentication is configured.
- Use a Personal Access Token or an appropriate authentication method if Git requests credentials.

### 6. Conclusion

Creating a GitHub repository and making a first commit helps beginners understand how to manage and store their projects. Git makes it possible to track changes, while GitHub allows developers to share their work online.

---

## B) API REFERENCE ENTRY

### 1. API Overview

**API Name:** Task Management API

**Endpoint Name:** Create a New Task

**HTTP Method:** POST

**Endpoint Path:**

`/api/v1/projects/{projectId}/tasks`

### 2. Description

This endpoint allows an authenticated user to create a new task inside an existing project management application.

The user provides a task title, optional description, assignee ID, due date, and priority level.

When the task is successfully created, the API returns the new task details and a unique task ID.

### 3. Request Parameters

#### A. Path Parameters

| Parameter | Data type | Requirement | Description |
|---|---|---|---|
| projectId | String | Required | Unique ID of the project where the task will be created. |

#### B. Query Parameters

No query parameters are required for this endpoint.

#### C. Request Body Parameters

| Parameter | Data type | Requirement | Description |
|---|---|---|---|
| title | String | Required | Name or title of the task. |
| description | String | Optional | Additional information about the task. |
| assigneeId | String | Required | ID of the user assigned to the task. |
| dueDate | String (ISO 8601 date) | Required | Date when the task should be completed. |
| priority | String | Required | Priority level: low, medium, or high. |

### 4. Required Request Headers

| Header | Requirement | Description |
|---|---|---|
| Authorization | Required | Contains the user's access token. |
| Content-Type | Required | Specifies that the request body is JSON. |
| Accept | Optional | Specifies that the client expects a JSON response. |

Example:

`Authorization: Bearer YOUR_ACCESS_TOKEN`

`Content-Type: application/json`

`Accept: application/json`

### 5. Example Request

**HTTP Request:**

`POST /api/v1/projects/PRJ-102/tasks`

**Request Body:**

```json
{
  "title": "Complete database assignment",
  "description": "Finish the MySQL database exercises",
  "assigneeId": "USR-205",
  "dueDate": "2026-12-05",
  "priority": "high"
}
```

### 6. Successful Response

**HTTP Status Code: 201 Created**

This response means the task was successfully created.

**Example Response Body:**

```json
{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "id": "TASK-501",
    "projectId": "PRJ-102",
    "title": "Complete database assignment",
    "description": "Finish the MySQL database exercises",
    "assigneeId": "USR-205",
    "dueDate": "2026-12-05",
    "priority": "high",
    "status": "pending",
    "createdAt": "2026-11-29T08:30:00Z",
    "updatedAt": "2026-11-29T08:30:00Z"
  }
}
```

### 7. HTTP Response Codes

| Status Code | Meaning | Explanation |
|---|---|---|
| 201 | Created | The task was successfully created. |
| 400 | Bad Request | The request contains invalid JSON or malformed data. |
| 401 | Unauthorized | The user is not authenticated or the access token is invalid. |
| 403 | Forbidden | The authenticated user does not have permission to create tasks in the project. |
| 404 | Not Found | The specified project or assignee does not exist. |
| 422 | Unprocessable Entity | The request contains invalid field values, such as an unsupported priority level or missing required fields. |
| 500 | Internal Server Error | An unexpected server error occurred while processing the request. |

### 8. Validation Rules

The API should follow these validation rules:

1. The title must not be empty.
2. The description can be left empty.
3. The assignee ID must belong to an existing user.
4. The due date must use a valid date format.
5. The priority must be low, medium, or high.
6. The user must be authenticated.
7. The project must exist, and the user must have permission to create tasks in it.

### 9. Conclusion

This API endpoint provides a structured way to create tasks in a project management application. It uses the POST method to receive task information and returns a successful response when the task is created.

Proper documentation helps developers understand how to use the endpoint, what information is required, and how to handle possible errors.