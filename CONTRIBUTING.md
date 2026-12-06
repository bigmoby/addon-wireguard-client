# Contributing

When contributing to this repository, please first discuss the change you wish
to make via issue, email, or any other method with the owners of this repository
before making a change.

Please note we have a code of conduct, please follow it in all your interactions
with the project.

## Issues and feature requests

You've found a bug in the source code, a mistake in the documentation or maybe
you'd like a new feature? You can help us by submitting an issue to our
[GitHub Repository][github]. Before you create an issue, make sure you search
the archive, maybe your question was already answered.

Even better: You could submit a pull request with a fix / new feature!

## Pull request process

1. Search our repository for open or closed [pull requests][prs] that relates
   to your submission. You don't want to duplicate effort.

1. You may merge the pull request in once you have the sign-off of two other
   developers, or if you do not have permission to do that, you may request
   the second reviewer to merge it for you.

## Using AI tools

**Using AI assistants and coding agents (Claude, Copilot, ChatGPT, Gemini, Cursor, Codex and any other) is absolutely allowed.** Use them as much as you like.

It's only a matter of responsibility: **the author of a commit or a pull request is the only one responsible for it**, not the tool that helped write it. So:

1. **You must understand every line you send.** You should be able to answer questions about your change during the review.
1. **You must test it.** Make sure the CI checks pass (add-on linter, hadolint, shellcheck, yamllint and the test build), and try the change on a real Home Assistant installation or in the devcontainer (see [Local Development](README.md#local-development)).
1. **No AI signatures in commits or pull requests.** This applies to every AI tool or agent, not just one. Please remove `Co-Authored-By:` lines (or similar trailers) for any AI tool, bot accounts added as co-authors, links to AI sessions, and lines like "Generated with ..." before you push. An AI can't be responsible for a change, so only the people who are should sign it.

Pull requests that look generated and never tested may be closed without a full review. Again, this is not about the tool: it's about who takes responsibility for the change.

[github]: https://github.com/bigmoby/addon-wireguard-client/issues
[prs]: https://github.com/bigmoby/addon-wireguard-client/pulls
