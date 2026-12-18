# Contributing

Please feel free to submit pull requests or open issues to improve this resource.

If you're new to contributing to projects hosted on Github, or need a refresher, you may find [How to make your first pull request on GitHub](https://www.freecodecamp.org/news/how-to-make-your-first-pull-request-on-github-3/) a useful resource.

Check the [issues](https://github.com/EthicalSource/ethos-protocol/issues) for the latest discussions. If your question, concern, or suggestion is not already listed, please open a new issue using the **New Issue** button, and select either the **🪲Bug Report** or **💡Feature Request** template.

## Responsible AI use

We welcome AI-assisted contributions when the human behind them stays accountable for the result.
This section describes what responsible, ethical AI use looks like in this repository.
The [AGENTS.md](AGENTS.md) file gives harness-neutral guidance to AI coding agents working here; it must never contradict this section, and where the two disagree, this section wins.

### Human accountability

The contributor, not the tool, is responsible for every contribution.
Review AI-assisted work before submitting it, verify that it is correct, and make sure you could explain every part of it if asked.
Every submission must meet the project's standards for quality, licensing, and utility, no matter how it was produced.

### Scope of changes

Small, focused, human-reviewed changes are strongly encouraged, especially from new contributors.
Large, sweeping AI-assisted changes are reserved for maintainers.
Even maintainers should approach large changes with caution: discuss the approach and get agreement from other maintainers before undertaking one, because sweeping changes made without discussion are not a best practice in open source.
Broad, unsolicited changes are likely to be closed without much review.

### Editorial and governance boundaries

AI tools are discouraged for generating substantive site content; using them to proofread and edit for English spelling and grammar is appropriate.
Governance decisions are off-limits to AI.
Changes to `GOVERNANCE.md` must be written and edited by humans; AI may be used to brainstorm and suggest ideas, but never to write or edit governance text on a human's behalf.

### Disclosure

Disclose AI use whenever you use it.
If in doubt, disclose.
There is no penalty for over-disclosing.

In git commits, add an `Assisted-by:` trailer to the commit message:

```
Assisted-by: LLM-gen-AI and AI coding agents
```

Naming the specific model, version, and context window is welcome but not required.

The same rule extends to GitHub.
Any AI-generated text posted through the GitHub API, the GitHub MCP server, or an AI agent acting on your behalf — issues, pull requests, comments, and reviews — must disclose that it was AI-generated.
Append this line to the generated text, replacing `<MY_USERNAME>` with your GitHub username, after you have reviewed the content:

```
<sub>_Generated with LLM-gen-AI assistance, reviewed by @<MY_USERNAME>_.</sub>
```

Metadata-only actions that generate no text or comments (for example, adding a label to an issue) do not require disclosure.

### Data preservation

Published URLs, heading anchors, downloads, and other referenced material are load-bearing.
Do not remove or relocate content without a valid, documented reason.
Never delete or purge content implicitly — through a file move, a configuration change, or a template change that silently drops material from the site — without explicit consent from a maintainer.

## We respect and appreciate different kinds of contributions

Ways that you can contribute:

### Writers and copy editors

We welcome contributions to improve the language of our site.

### Designers

We welcome improvements to the design elements of our website or other ways that you can use your talents to improve [ethos-protocol.ai](https://ethos-protocol.ai).

### Developers

Code contributions to improve the development or operation of the web site are welcome. To do so, first check to make sure your issue is not already listed in the [issues](https://github.com/EthicalSource/ethos-protocol/issues).

#### Build the website locally

1. To build the website locally, first [fork](https://github.com/EthicalSource/ethos-protocol/fork) the repo and then clone it to your local machine.
2. [install Hugo](https://gohugo.io/getting-started/installing) using your package manager of choice.

For example, on Debian/Ubuntu:

```bash
apt-get install hugo
```

If you are using Arch Linux:

```bash
pacman -S hugo
```

If you are using [Homebrew](https://brew.sh) on macOS:

```bash
brew install hugo
```

3. From the repository's root directory, start the development server and then view it at http://localhost:1313/.

```bash
hugo server -D
```

4. Any changes you make will be reflected in the browser.

#### Code Style

- Use spaces for indentation
- Order properties alphabetically

##### HTML

- Include `alt` attribute for all images
- Include `title` attribute for all links
- Close all your tags properly

##### CSS

- Try to use classes instead of IDs unless things are absolutely unique
- One selector per line
- Support all modern browsers
- Use `rem` over `em` or `px`
- Capitalize hexadecimal
- Breaking lines should be `1px solid #CCC`
- Maintain [contrast](https://webaim.org/resources/contrastchecker/) to WCAG AA on normal text, WCAG AAA on large text
- Use colors from [this palette](https://color.adobe.com/Royal-Purples-color-theme-7468845/edit/?copy=true&base=2&rule=Custom&selected=4&name=Copy%20of%20Royal%20Purples&mode=rgb&rgbvalues=0.2980392156862745,0.06666666666666667,0.3803921568627451,0.8,0.14901960784313725,0.1411764705882353,0.403921568627451,0,0.6784313725490196,0.5372549019607843,0.12156862745098039,0.6784313725490196,1,0.7137254901960784,0.08627450980392157&swatchOrder=0,1,2,3,4)

##### Markdown

- Do not use fancy quotes, dashes, and such; the Markdown processor will handle that.

