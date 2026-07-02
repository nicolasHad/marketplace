---
name: api-conventions
description: API design patterns for this codebase
---

When writing endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
- Include all endpoints in one single file (for example, when using FASTapi, all endpoint should live in the main.py script)
- Use logical nesting on endpoints (REST). For example, for an endpoint to get the comments of a news article, you should append the /comments path to the end of the /articles path like this: articles/<article_id>/comments.
- Handle errors gracefully and return standard error codes.

## Additional resources

- For complete API best practices details, see [API_reference.md](api_reference.md)
- For examples of endpoint implementation, see [endpoint_examples.md](endpoint_examples.md)

