# ShiftSec demo service

A small PHP and Apache web service used to demonstrate ShiftSec. The image in `demo/Dockerfile` pins an outdated PHP base image on purpose, so ShiftSec can detect the vulnerable version and propose an update through a pull request.

The `main` branch is protected by a ruleset: changes need a pull request with at least one approval, and approvals are dismissed when new commits are pushed.

Build and run the service locally:

```sh
docker build -t shiftsec-demo ./demo
docker run --rm -p 127.0.0.1:8082:80 shiftsec-demo
```

Do not deploy this image anywhere reachable from the internet.
