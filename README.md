# Git collaboration notes

Credit everyone who materially contributed to a Git commit. GitHub recognizes a co-author when the commit message ends with a `Co-authored-by` trailer and its email address belongs to that person’s GitHub account.

## Before committing

- Ask each co-author which address they want to use for attribution. GitHub provides a `users.noreply.github.com` address in **Settings → Emails** for contributors who keep their real email private.
- Leave a blank line between the commit description and the trailers. Add one trailer per co-author.

See [GitHub’s co-authoring documentation](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors).

## Example commit message

```text
Document the local setup

List the prerequisites and the commands for a clean checkout.

Co-authored-by: Example Contributor <12345678+example-user@users.noreply.github.com>
```

Replace the example name and address with the contributor’s details. If you are committing in GitHub’s web editor, put the summary on the first line and the co-author trailer in the extended description.

## Verify the trailers before merging

Run `git log -1 --format=%B | git interpret-trailers --parse` while the co-authored commit is checked out. The output should include one `Co-authored-by` entry per contributor. If you squash the pull request, check the proposed squash commit message and preserve those entries there too.
