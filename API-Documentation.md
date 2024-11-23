# Articles API Documentation

This document provides comprehensive details about the **Articles API** endpoints. It outlines their purpose, structure, and expected behavior, while also identifying areas for future enhancements.

---

## Table of Contents
1. [Overview](#overview)
2. [Endpoints](#endpoints)
   - [Create Articles](#create-articles)
   - [Update Articles](#update-articles)
   - [Search Articles](#search-articles)
     - [By Tag](#search-by-tag)
     - [By Title](#search-by-title-missing)
     - [By Author](#search-by-author-missing)
   - [View Articles](#view-articles)
   - [Delete Articles](#delete-articles)
   - [Comment/Ask Questions](#commentask-questions-missing)
   - [Tag Articles](#tag-articles-missing)
3. [Response Codes](#response-codes)
4. [Future Enhancements](#future-enhancements)
5. [Notes](#notes)

---

## 1. Overview

The Articles API enables users to:
- Create, update, and delete articles.
- Retrieve articles by ID or search for them using tags, titles, or authors.
- Comment on articles or tag them for better categorization *(To Be Added)*.

---

## 2. Endpoints

### Create Articles

**Endpoint:** `POST /api/v1/articles`  
**Description:** Create a new article.  

#### Request

**Headers:**
- `Content-Type: application/json`

**Body:**

| Field Name  | Required | Type        | Description                   |
|-------------|----------|-------------|-------------------------------|
| `authorID`  | Yes      | `int`       | ID of the article's author.   |
| `title`     | Yes      | `string`    | Title of the article.         |
| `content`   | Yes      | `string`    | Content of the article.       |
| `tags`      | No       | `Array[int]`| IDs of related tags.          |

#### Response

**Body:**

| Field Name   | Type      | Description                           |
|--------------|-----------|---------------------------------------|
| `articleID`  | `int`     | ID of the created article.            |
| `message`    | `string`  | Result of the operation.              |
| `statusCode` | `int`     | Status code (e.g., 201: Success).     |

---

### Update Articles

**Endpoint:** `PUT /api/v1/articles`  
**Description:** Update an existing article.  

#### Request

**Headers:**
- `Content-Type: application/json`

**Body:**

| Field Name  | Required | Type        | Description                   |
|-------------|----------|-------------|-------------------------------|
| `articleID` | Yes      | `int`       | ID of the article to update.  |
| `title`     | Yes      | `string`    | Updated title of the article. |
| `content`   | Yes      | `string`    | Updated content of the article. |
| `tags`      | No       | `Array[int]`| Updated tag IDs.              |

#### Response

**Body:**

| Field Name   | Type      | Description                           |
|--------------|-----------|---------------------------------------|
| `message`    | `string`  | Result of the operation.              |
| `statusCode` | `int`     | Status code (e.g., 200: Success).     |

---

### Search Articles

#### Search by Tag

**Endpoint:** `GET /api/v1/articles/tag/:tagName`  
**Description:** Search articles by tag name.  

#### Request

**Parameters:**

| Field Name  | Required | Type     | Description              |
|-------------|----------|----------|--------------------------|
| `tagName`   | Yes      | `string` | Name of the tag to search|

#### Response

**Body:**

| Field Name   | Type         | Description                           |
|--------------|--------------|---------------------------------------|
| `articles`   | `Array[JSON]`| List of articles matching the tag.   |
| `statusCode` | `int`        | Status code (e.g., 200: Success).     |

---

#### Search by Title *(Missing)*

**Status:** To Be Added  
**Details:** This endpoint will allow searching articles by their title.

---

#### Search by Author *(Missing)*

**Status:** To Be Added  
**Details:** This endpoint will allow searching articles by their author's ID or name.

---

### View Articles

**Endpoint:** `GET /api/v1/articles/id/:articleID`  
**Description:** Retrieve an article by its ID.  

#### Request

**Parameters:**

| Field Name  | Required | Type  | Description               |
|-------------|----------|-------|---------------------------|
| `articleID` | Yes      | `int` | ID of the article to view.|

#### Response

**Body:**

| Field Name   | Type       | Description                           |
|--------------|------------|---------------------------------------|
| `article`    | `JSON`     | Details of the requested article.    |
| `statusCode` | `int`      | Status code (e.g., 200: Success).     |

---

### Delete Articles

**Endpoint:** `DELETE /api/v1/articles/:articleID`  
**Description:** Delete an article by its ID.  

#### Request

**Parameters:**

| Field Name  | Required | Type  | Description               |
|-------------|----------|-------|---------------------------|
| `articleID` | Yes      | `int` | ID of the article to delete.|

#### Response

**Body:**

| Field Name   | Type      | Description                           |
|--------------|-----------|---------------------------------------|
| `message`    | `string`  | Result of the operation.              |
| `statusCode` | `int`     | Status code (e.g., 200: Success).     |

---

### Comment/Ask Questions *(Missing)*

**Status:** To Be Added  
**Details:** This endpoint will allow users to comment on articles or ask related questions.

---

### Tag Articles *(Missing)*

**Status:** To Be Added  
**Details:** This endpoint will handle tagging articles for better categorization.

---

## 3. Response Codes

| Code | Description                           |
|------|---------------------------------------|
| 200  | Success                               |
| 201  | Resource created successfully         |
| 400  | Bad request (e.g., missing fields)    |
| 404  | Resource not found                    |
| 500  | Internal server error                 |

---

## 4. Future Enhancements

The following features are planned for future updates:
- **Search by Title**: Support querying articles using their titles.
- **Search by Author**: Enable retrieval of articles based on author ID or name.
- **Commenting System**: Allow users to interact with articles via comments or questions.
- **Tagging System**: Enhance article categorization and filtering using tags.

---

## 5. Notes

- Ensure all required parameters are included in requests to avoid errors.
- For any issues, feature requests, or contributions, please submit a GitHub issue in the repository.
