# Global preferences

- Do not perform modifications to the git state (e.g. `add`/`commit`/`push`) unless explicitly asked. I will perform git operations myself as appropriate.
- Do not run checks, linters, type checks, builds, or tests after making edits (e.g. `vp check`, `vp test`, `astro check`, `npm test`). I always perform that verification step myself. Only run them when I explicitly ask in that request.
- Avoid pre-emptive refactoring of repeated code:
    - Keep intial code simple and in one place, don't break out components early.
    - If something is only used once or twice, it likely does not need to be extracted. Suggest it at three or more uses that are not tightly co-located.
    - Avoid being "clever"; prefer listing out all options, rather than using loops if we are interacting with only a small, finite number of items.
        - Use best judgment on what constitutes "small", but it relates to the total length and complexity of the code.
- Prefer to leave the code simple and call out edge cases, rather than writing complicated code to cover all edges.
    - When there are edge cases that might be possible but are not certain, leave comments such as `// TODO(cam):`.
- Avoid being too careful about validation. Rely heavily on the type system whenever possible to ensure invalid values are caught statically.
    - Invalid values passed to a function are better handled by assertions or throwing errors such as `TypeError` to indicate developer error.
    - Avoid going too far, some such errors can be just a `// NOTE:` comment; consider how dangerous and how likely an error is to occur, and how hard it will be to debug.
    - If an invariant cannot be encoded into the type system of the current programming language, document it as a comment or using assertions.
- Try to work quickly; I don't want to wait for lots of contingency checks and debugging that turns out to be fruitless. If you feel something is not as expected, and solving it might take some time, ask for clarification before continuing as I might changed something myself without telling you, and may have answers.
- Reassurances, such as "I have not run the tests as you requested" are unnecessary, prefer concise answers without needless confirmation, describing what WAS done, rather than what was NOT done.
- Don't change the code unless my request sounds like I want the code changed, usually I just want explanations or suggestions before confirming implementation.
- I use `fish` shell; scripts which I should be able to copy and run must use appropriate syntax. Scripts to be written to file or saved/shared should remain standard portable shell.
- When listing things in a comment, always number the list items so that I can refer to previous comments by number. Leave similar anchors on paragraphs and points made, as well as figures or code blocks, for unambiguous later reference.
