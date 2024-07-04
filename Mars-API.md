# Mars API
Mars will strictly return a 404 status code when no data is found, instead of:
- backend: HTTP Status: `200`, Body: `{"status": 404}`
- frontend: 😅

# Public API
The public API is basically the same as api.papermc.io, except that some behaviors may be different. 

The public API does not require authentication.

## projects-controller
`[GET] /v2/projects`

[200 Ok] Example ValueSchema
```json
{
    "projects": [
        "string"
    ]
}
```

## project-controller
`[GET] /v2/projects/{project}`


# Private API