Checklist for Dockerfile

Base image pinned
Dependencies before source
Runs as non-root
.dockerignore: .git, .env
Lean final stage

multistage gives you slim runtime, full toolchain
 no secret to create for github container registry, Github creates a GITHUB_TOKEN for every workflow run, you just reference it as secrets.GITHUB_TOKEN, it short lived and expire when job end,


 scan the image for vulnerabilities with trivy
 
THE ANSWER

Who did what

Claude
wrote the first draft

WHAT I CHANGED

scoped the permissions

stopped pushes from PRs

added SHA tagging