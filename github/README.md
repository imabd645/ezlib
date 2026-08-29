# github

A simple, intuitive GitHub REST API client for EZ, powered by `httpx`.

## Install

```
ez install github
```

## Quick Start

```ez
use "github"

// Initialize with a Personal Access Token
client = github.Client("YOUR_GITHUB_TOKEN")

// Fetch a user
user = client.users.get("imabd645")
out "User: " + user["login"]

// List repos for a user
repos = client.repos.listForUser("imabd645")
get repo in repos {
    out "Repo: " + repo["name"]
}

// Create an issue
newIssue = client.issues.create("imabd645", "EZ-language", "Bug report", "Found a bug!")
out "Created issue #" + str(newIssue["number"])
```

## Features

- Fully supports the core GitHub v3 REST API.
- Leverages `httpx` to properly throw exceptions on 4xx/5xx status codes with helpful error messages.
- Cleanly scoped APIs (`client.repos`, `client.issues`, `client.users`, `client.pulls`).
