The process is as follows:

- Tag a new release and push it
- Use the CI for the release process
- Use [the Action that increases the version](https://github.com/cobbler/koan/actions/workflows/increase-version.yml)
  1. Specify the input that the Action requires.
  2. Merge the PR that is being opened by it.