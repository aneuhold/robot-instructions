### Engineering

- Avoid code duplication; reuse existing code when possible.
- Refactor to integrate new functionality. DO NOT bolt things on like an afterthought. If you are purely adding a massive block of code into an existing service, you are probably doing something wrong. Rethink your approach. When a requirement doesn't fit the current structure, change the structure instead of working around it, and delete whatever the change makes unnecessary.
- Always prefer to refactor rather than try to "preserve backwards compatibility".
- Never alias code because you are too lazy to actually update existing code. If you are being asked to refactor code, then refactor it. Don't make it so old callers still call the same function / method that points at a new one.
- If something isn't being used outside of the file it is defined in, then don't export it.
- Before creating something new, find where the project already does the same kind of thing, and follow its placement and pattern.
- A plan's structure is a starting point. If following a step produces awkward code, say so and propose the simpler structure instead of implementing the awkward version.
- Never run `git commit`. Do not commit at phase boundaries, at end of session, or after verification passes. Commits are always manual.
- Never force-push. The git history is meant to be a history. You don't attempt to erase parts. The human can do this. Not you.
