# Adding an API Endpoint in Apiary with Request and Response Example

## Step 1: Start a New Endpoint

Start by giving your endpoint a name and specifying its URL:

```markdown
## Endpoint Name [URL]
```
For example:
```markdown
## User Collection [/users]
```

## Step 2: Define an HTTP Method

Next, specify the HTTP method that your endpoint will respond to:

```markdown
### Endpoint Action [HTTP_METHOD]
```
For example, to define a POST request:
```markdown
### Create a New User [POST]
```

## Step 3: Describe Request

If your endpoint requires certain parameters to be passed in the request, you can define them here. This is commonly used with `POST` and `PUT` requests. Here's an example:

```markdown
+ Request (application/json)
    + Attributes
        + username: `john_doe` (string, required) - The username of the user
        + email: `john_doe@example.com` (string, required) - The email of the user
```

## Step 4: Describe Response

You should describe the structure of the response that your endpoint will return. This includes the status code and the body of the response. For example:

```markdown
+ Response 201 (application/json)
    + Attributes
        + id: 1 (number) - The unique identifier of the user
        + username: `john_doe` (string) - The username of the user
        + email: `john_doe@example.com` (string) - The email of the user
```

Your finished endpoint will look something like this:

```markdown
## User Collection [/users]
### Create a New User [POST]
+ Request (application/json)
    + Attributes
        + username: `john_doe` (string, required) - The username of the user
        + email: `john_doe@example.com` (string, required) - The email of the user

+ Response 201 (application/json)
    + Attributes
        + id: 1 (number) - The unique identifier of the user
        + username: `john_doe` (string) - The username of the user
        + email: `john_doe@example.com` (string) - The email of the user
```
This is a step-by-step way to add an API endpoint with a request and response example in Apiary.
