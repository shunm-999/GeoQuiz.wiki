# Apiary Documentation Guide

Apiary is a popular service used to design, develop, and document APIs. It is an excellent tool for creating API mockups, testing them, and sharing them with your team.

## Setting Up An Apiary Account

1. To get started with Apiary, you first need to create an account. Go to the [Apiary website](https://apiary.io/).
2. Click on the 'Sign Up' button and enter your details.

## Creating a New API Project

1. After logging into your Apiary account, click on the 'New API Project' button.
2. Enter a name for your API and a brief description.
3. Select the API Blueprint or Swagger format for your API documentation. Both have a different syntax, but Apiary provides an editor which helps in writing both.

## Writing API Documentation

Apiary uses API Blueprint, a Markdown-based document format for writing API descriptions and documentation. 

Here is a simple example of how to document a GET request to retrieve a list of questions:

```markdown
### List All Questions [GET]

+ Response 200 (application/json)

        [
            {
                "question": "Favourite programming language?",
                "published_at": "2015-08-05T08:40:51.620Z",
                "choices": [
                    {
                        "choice": "Swift",
                        "votes": 2048
                    }, {
                        "choice": "Python",
                        "votes": 1024
                    }, {
                        "choice": "Objective-C",
                        "votes": 512
                    }, {
                        "choice": "Ruby",
                        "votes": 256
                    }
                ]
            }
        ]

```

Another Example of how to document a POST request to create question:

```markdown
### Create a New Question [POST]

You may create your own question using this action. It takes a JSON
object containing a question and a collection of answers in the
form of choices.

+ Request (application/json)

        {
            "question": "Favourite programming language?",
            "choices": [
                "Swift",
                "Python",
                "Objective-C",
                "Ruby"
            ]
        }

+ Response 201 (application/json)

    + Headers

            Location: /questions/2

    + Body

            {
                "question": "Favourite programming language?",
                "published_at": "2015-08-05T08:40:51.620Z",
                "choices": [
                    {
                        "choice": "Swift",
                        "votes": 0
                    }, {
                        "choice": "Python",
                        "votes": 0
                    }, {
                        "choice": "Objective-C",
                        "votes": 0
                    }, {
                        "choice": "Ruby",
                        "votes": 0
                    }
                ]
            }
```

This creates an endpoint `/questions` which accepts a `GET` request, returning a `200` status code with an array of question objects.

## Previewing and Testing Your API

1. Once you've written your API documentation, you can preview it in Apiary. Click on the 'Preview' button to view your API documentation as it will appear to end-users.
2. You can test your API endpoints directly from Apiary. Go to the 'Inspector' section, select the method and endpoint you want to test, and click on 'Call Resource'.

## Sharing and Collaborating on Your API

1. Apiary allows you to invite other people to view and collaborate on your API. Click on the 'Team' section in your API project and invite members by their email address.
2. To share your API documentation publicly, go to the 'Settings' section and set the API Visibility to 'Public'. You can then share the provided URL with anyone.

## Conclusion

Apiary is a powerful tool for API design and documentation, allowing you to quickly mock up APIs, document them in a human-readable format, and share them with your team or the public. By spending some time learning Apiary, you can make your API development process much smoother and more efficient.
