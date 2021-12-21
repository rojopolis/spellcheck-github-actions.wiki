# Testing entrypoint

## Testing with parameterized files

### Testing in local shell

```bash
INPUT_SOURCE_FILES="README.md CHANGELOG.md" INPUT_TASK_NAME=Markdown sh entrypoint.sh
```

### Testing Using Docker

```bash
docker run -e INPUT_SOURCE_FILES="README.md CHANGELOG.md" \
           -e INPUT_TASK_NAME=Markdown -it -v $PWD:/tmp \
           jonasbn/github-action-spellcheck:latest
```