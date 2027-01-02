# Contributing

This document will show you how you can contribute to this project. Thanks for
reading!

## Cloning

- Fork and clone: `git clone https://github.com/{username}/discord-api-libs`
- Make the changes
- Commit changes: `git commit -m "changed x"`
- Push changes: `git push`
- Create pull request

> **Warning**: DO NOT run `src/get_data.js`. It is meant for the GitHub action.

## Libraries

To add your library, you can edit
[`data/repositories.json`](data/repositories.json). The library will
automatically be sorted from the GitHub action. While not strict, we have
requirements that all libraries on this list must satisfy:

- Must be related to the Discord API
- Must be open-source (e.g., GitHub, GitLab, BitBucket, ...)
- Must be awesome!

> **Note**: `data/languages.json` and `data/libraries.json` are generated files,
> so you don't have to touch them.

### AI Policy

Libraries that are generated or substantially assisted by AI/LLMs are welcome on
this list, but they must be disclosed:

- Say so in your pull request when you add the library.
- Disclosed libraries are labeled with **(AI-generated)** in the list, which is
  tracked in [`data/ai.json`](data/ai.json). Maintainers update that file, so you
  do not have to touch it.

Libraries that were not disclosed may be labeled or removed at the maintainers'
discretion.

## Resources

For resources, you can edit [`data/resources.json`](data/resources.json). If
none of the existing categories matches your resource, feel free to add a new
category.
