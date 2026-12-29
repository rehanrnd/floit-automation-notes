# Before a webhook goes live

Four checks

- **Ask for a secret**: Require a header that only your sender knows
- **Check the input**: Reject a request with missing fields
- **Limit the size**: Cut long text before it reaches your database
- **Answer clearly**: Success or error, so the sender knows
