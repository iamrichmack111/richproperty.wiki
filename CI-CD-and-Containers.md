# CI/CD and Containers

## Pipeline

![CI/CD Pipeline](assets/diagrams/cicd.svg)

RichProperty uses multiple GitHub Actions workflows.

## CI

On pushes and pull requests, CI validates:

- Python compilation
- Jinja template syntax
- Playwright JavaScript syntax
- shell scripts
- Docker Compose configuration
- Docker image build

## CodeQL

CodeQL performs security analysis for supported Python and JavaScript code.

## GHCR container publishing

The Container workflow builds and pushes multi-architecture images:

```text
linux/amd64
linux/arm64
```

Image:

```text
ghcr.io/iamrichmack111/richproperty:latest
```

Pull:

```bash
docker pull ghcr.io/iamrichmack111/richproperty:latest
```

Inspect:

```bash
docker buildx imagetools inspect \
  ghcr.io/iamrichmack111/richproperty:latest
```

## Release pipeline

Version tags trigger the release workflow.

Example:

```bash
git tag v0.7.0
git push origin v0.7.0
```

The GitHub Release contains source artifacts and can also host the narrated demo video.
