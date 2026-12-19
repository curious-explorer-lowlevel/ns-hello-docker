# Hello Docker

Open Actions → Docker greeting → Run workflow on main. Select profile to use the existing builder or explicit to run the Namespace Buildx setup action first.

The job compiles a static Linux AMD64 Go program and stages only that binary and Dockerfile. Buildx loads the image into the job's Docker engine. The non-root container runs without networking and must print Hello from Docker. Nothing is pushed to a registry.

## Try it on a Linux AMD64 machine with Go and Docker

    CGO_ENABLED=0 go build -o hello main.go
    docker buildx build --load -t hello:demo .
    docker run --rm --network none hello:demo
