# Mars API
Mars will strictly return a 404 status code when no data is found, instead of:
- backend: HTTP Status: `200`, Body: `{"status": 404}`
- frontend: 😅

# Public API
The public API is basically the same as api.papermc.io, except that some behaviors may be different. 

The public API does not require authentication.

## projects-controller
`[GET] /v2/projects`

```json
{
    "projects": [
        "string"
    ]
}
```

## project-controller
`[GET] /v2/projects/{project}`

```json
{
  "project_id": "paper",
  "project_name": "Paper",
  "version_groups": [
    "string"
  ],
  "versions": [
    "string"
  ]
}
```

## version-controller
`[GET] /v2/projects/{project}/versions/{version}/builds`

```json
{
  "project_id": "paper",
  "project_name": "Paper",
  "version": "1.18",
  "builds": [
    {
      "build": 10,
      "time": "2024-07-04T06:08:52.783Z",
      "channel": "default",
      "promoted": true,
      "changes": [
        {
          "commit": "string",
          "summary": "string",
          "message": "string"
        }
      ],
      "downloads": {
        "application": {
          "name": "paper-1.18-10.jar",
          "sha256": "f065e2d345d9d772d5cf2a1ce5c495c4cc56eb2fcd6820e82856485fa19414c8"
        }
      }
    }
  ]
}
```

## version-build-controller
`[GET] /v2/projects/{project}/versions/{version}/builds/{build}`

```json
{
  "project_id": "paper",
  "project_name": "Paper",
  "version": "1.18",
  "build": 10,
  "time": "2024-07-04T06:12:43.218Z",
  "channel": "default",
  "promoted": true,
  "changes": [
    {
      "commit": "string",
      "summary": "string",
      "message": "string"
    }
  ],
  "downloads": {
    "application": {
      "name": "paper-1.18-10.jar",
      "sha256": "f065e2d345d9d772d5cf2a1ce5c495c4cc56eb2fcd6820e82856485fa19414c8"
    }
  }
}
```


# Private API
## Authenticate
Authentication is performed by carrying the mars_token field in the cookie.

## Create Project
`[POST] /v2/new/project`

```
{
    "project_id": "string"
}
```