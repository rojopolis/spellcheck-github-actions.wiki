The primary notes on development of this repository is included in the README. This page contains notes on tips and tricks for developing on the Spellcheck GitHub Action. I mostly write these for myself, since I cannot always remember all the small things.

# Pushing the Docker image to DockerHub

```bash
# login
$ cat DOCKERHUB_ACCESS_TOKEN | docker login -u jonasbn --password-stdin

# Tag 
$ docker tag jonasbn/github-action-spellcheck:TAGNAME

# Push
$ docker push jonasbn/github-action-spellcheck:TAGNAME
```

`Latest` is not built automatically from master at this time, so remember to tag and push `Latest` also.

```
# Tag 
$ docker tag jonasbn/github-action-spellcheck:Latest

# Push
$ docker push jonasbn/github-action-spellcheck:Lates
```

