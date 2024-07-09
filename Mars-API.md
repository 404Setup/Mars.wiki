# Mars API
Mars will strictly return a 404 status code when no data is found, instead of:
- backend: HTTP Status: `200`, Body: `{"status": 404}`
- frontend: 😅

## API Version
- Public API: 1.3.0
- Private API: 1.1.0

## Error Schema
```
{
    "error": "string"
}
```

## Result Schema
```
{
    "result": "string"
}
```

# Public API
The public API is basically the same as api.papermc.io, except that some behaviors may be different. 

The public API does not require authentication.

## index-controller
`[Any] /`

### Before v1.3.0
```json
{
    "server": "Tranic Mars",
    "github": "https://github.com/LevelTranic/Mars",
    "docs": "https://github.com/LevelTranic/Mars/wiki/Mars-API",
    "platform": "windows/amd64"
}
```

### v1.3.0
```json
{
    "server": "Tranic Mars",
    "github": "https://github.com/LevelTranic/Mars",
    "docs": "https://github.com/LevelTranic/Mars/wiki/Mars-API",
    "platform": "windows/amd64",
    "version": {
        "core": "v1.3.0",
        "private_api": "v1.1.0",
        "public_api": "v1.3.0",
        "database": "v1.2.0"
    }
}
```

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
    "project_id": "levelbukkit",
    "project_name": "levelbukkit",
    "version": "1.20.6",
    "builds": [
        {
            "build": 1,
            "time": "2024-07-03T15:06:54Z",
            "channel": "default",
            "promoted": false,
            "changes": {
                "commit": "string",
                "summary": "string",
                "message": "string"
            },
            "downloads": {
                "bundler": {
                    "name": "levelbukkit-bundler-1.20.6-R0.1-SNAPSHOT-mojmap.jar",
                    "sha256": "14f78ffd94d596ed33f7f92f391f9e18a571885f5a22329cbdebcbef5418cfd1"
                },
                "paperclip": {
                    "name": "levelbukkit-paperclip-1.20.6-R0.1-SNAPSHOT-mojmap.jar",
                    "sha256": "958274a3add23b5599e6426f63c0bde77718619f77f46645c2b6b0a646724cf6"
                }
            }
        },
        {
            "build": 2,
            "time": "2024-07-03T20:20:27Z",
            "channel": "default",
            "promoted": false,
            "changes": null,
            "downloads": null
        }
    ]
}
```

## version-build-controller
`[GET] /v2/projects/{project}/versions/{version}/builds/{build}`

```json
{
    "project_id": "levelbukkit",
    "project_name": "levelbukkit",
    "channel": "default",
    "version": "1.20.6",
    "build": 1,
    "promoted": false,
    "time": "2024-07-03T15:06:54Z",
    "changes": {
        "commit": "string",
        "summary": "string",
        "message": "string"
    },
    "downloads": {
        "bundler": {
            "name": "levelbukkit-bundler-1.20.6-R0.1-SNAPSHOT-mojmap.jar",
            "sha256": "14f78ffd94d596ed33f7f92f391f9e18a571885f5a22329cbdebcbef5418cfd1"
        },
        "paperclip": {
            "name": "levelbukkit-paperclip-1.20.6-R0.1-SNAPSHOT-mojmap.jar",
            "sha256": "958274a3add23b5599e6426f63c0bde77718619f77f46645c2b6b0a646724cf6"
        }
    }
}
```

## download-controller
### v1.0.0
`[GET] /v2/projects/{project}/versions/{version}/builds/{build}/downloads`

### v1.1.0
`[GET] /v2/projects/{project}/versions/{version}/builds/{build}/downloads/{downloadID}`

## version-family-controller
### Before v1.3.0
not support

### v1.3.0
`[GET] /v2/projects/{project}/version_group/{family}`

Result:
```json
{
    "project_id": "levelbukkit",
    "project_name": "levelbukkit",
    "version_group": "1.20",
    "versions": [
        "1.20.4",
        "1.20.5",
        "1.20.6"
    ]
}
```

## version-family-builds-controller
not support

# Private API
## Authenticate
Authentication is performed by carrying the mars_token field in the cookie.

## Create Project
`[POST] /v2/new/project`

Schema:
```json
{
    "project_id": "string"
}
```

## Create Version Family/Group
`[POST] /v2/new/version_family`

Schema:
```
{
    "name": "string",
    "project": "string"
}
```

## Create Version
`[POST] /v2/new/version`

Schema:
```json
{
    "version": "string",
    "group": "string",
    "project": "string"
}
```

## Create Build
`[POST] /v2/new/build`

Schema:
```json
{
    "project": "string",
    "version": "string",
    "family": "string",
    "channel": "string",
    "promoted": "bool",
    "changes": [
        {
            "commit": "string",
            "summary": "string",
            "message": "string"
        }
    ] <- omitempty
}
```

Result:
```json
{
    "project": "string",
    "version": "string",
    "family": "string",
    "build_id": "int"
}
```

## Create Download (external link) [v1.3.0+]
`[POST] /v2/new/external_download`

> This API and Create Download coexist

### Post Params
- project: string
- version: string
- build: int
- file: map[string]string

example:
```bash
curl -X POST -b 'mars_token=****************' --data '{"project":"vine","version": "1.20.6","build": 1,"file": {"tranic": "https://github.com/LevelTranic","404": "https://github.com/404Setp"}' 'http://127.0.0.1:7743/v2/new/external_download'
```

## Create Download

### Params [With Query]
- project: string
- version: string
- filename: string [Deprecated in `v1.1.0`]
- build: int

### v1.0.0
`[POST] /v2/new/download?project=string&version=string&build=int&filename=string`

File: `application=@file.jar`

example: 
```
curl -X POST -F 'application=@levelbukkit-paperclip-1.20.6-R0.1-SNAPSHOT-mojmap.jar' -b 'mars_token=****************' 'http://127.0.0.1:7743/v2/new/download?project=levelbukkit&version=1.20.6&build=1&filename=levelbukkit-paperclip-1.20.6-R0.1-SNAPSHOT-mojmap.jar'
```

### v1.1.0
`[POST] /v2/new/download?project=string&version=string&build=int`

#### Changes
- Deprecated `filename` query parameter
- Support uploading multiple files at the same time
- In the same build, if the file hash is different, it is appended to the existing downloads
- The file header is no longer required to be `application`

File: `application1=@file.jar, application2=@file2.jar, application3=@file3.jar`

example: 
```
curl -X POST -F 'paperclip=@levelbukkit-paperclip-1.20.6-R0.1-SNAPSHOT-mojmap.jar' -F 'bundler=@levelbukkit-bundler-1.20.6-R0.1-SNAPSHOT-mojmap.jar' -b 'mars_token=****************' 'http://127.0.0.1:7743/v2/new/download?project=levelbukkit&version=1.20.6&build=1'
```

### v1.3.0
`[POST] /v2/new/download`

Schema:
```json
{
    "project": "string",
    "version": "string",
    "build": "int",
    "file": {
        "bundler": "https://github.com/abc",
        "paperclip": "https://github.com/def"
    } <- This structure is only needed when the file is not stored on Mars.
}

#### Changes
- [Download API (Private)] All Recycled (after successful call, default: false)
- [Download API (Private)] Adjust GC position
- [Download API (Private)] buildID can no longer be 0

File: `application1=@file.jar, application2=@file2.jar, application3=@file3.jar`

example: 
```
curl -X POST -F 'paperclip=@levelbukkit-paperclip-1.20.6-R0.1-SNAPSHOT-mojmap.jar' -F 'bundler=@levelbukkit-bundler-1.20.6-R0.1-SNAPSHOT-mojmap.jar' -b 'mars_token=****************' 'http://127.0.0.1:7743/v2/new/download?project=levelbukkit&version=1.20.6&build=1'
```