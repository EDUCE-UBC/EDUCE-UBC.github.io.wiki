# Welcome to EDUCE

Thank you for your contributions to EDUCE material!

Here are a few resources to get you started.

## Git, GitHub, and GitHub Flow

Here is a [short overview](https://guides.github.com/introduction/git-handbook/) if you are unfamiliar with Git/GitHub. Please complete the [lessons 1–9 and 14 of this software carpentry tutorial](http://swcarpentry.github.io/git-novice/). [Happy Git and GitHub for the useR](https://happygitwithr.com) also provides an excellent entry point to Git and GitHub, particularly from an R perspective.

RStudio also [provides Git/GitHub integration](https://support.rstudio.com/hc/en-us/articles/200532077?version=1.3.959&mode=desktop), and there are many other GUIs such as the official [GitHub Desktop](https://desktop.github.com/). They are an excellent point to start but often do not offer the more advanced operations of Git in the command-line tool. 

We follow these [conventions for committing message subject lines](https://chris.beams.io/posts/git-commit/). Good subject lines are essential for collaborations, so review them carefully as you write them yourself or see them during code review and provide feedback.

As you work on your code, you will often be assigned one or more [issues](https://guides.github.com/features/issues/). If your commit addresses a specific issue, link them by adding instructions in your commit footer as described [here](https://docs.github.com/en/free-pro-team@latest/github/managing-your-work-on-github/linking-a-pull-request-to-an-issue). 

As a TA, you will clone our remotes to your computer (do NOT fork it) and push your commits directly to them:

    git clone <remote address>

We develop new content by following the [GitHub Flow](https://guides.github.com/introduction/flow/) model. In this workflow, there is a branch called `main` that will at all times represent a working version of our content. When you start on new content in your local repo, you will be given a branch name to work on or create and switch to a new branch named `<feature-name>`. Use a dash `-` for spaces in the branch name:

    git checkout -b <feature-name>

After you have finished working on a branch and the content is ready to be merged to `main`, you will issue a [pull request](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request), i.e. other members of EDUCE will do a [code review](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/reviewing-changes-in-pull-requests), give feedback, or approve your request to merge. You can also use the pull request to ask for help with a problem, i.e. in the end, the branch won't be merged, but someone can look at your code and provide input.

When processing your code review changes, make use of [applying multiple suggestions in a single commit](https://docs.github.com/en/github/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/incorporating-feedback-in-your-pull-request).

## Style guide

General:

- In-text blocks, wrap code examples in backticks `` ` `` if no other formatting is available.
- Indicate placeholder text that needs to be provided by the user with angular brackets `<placeholder>`, e.g. `function(argument = <value>)`.

For R, we follow the [tidyverse style guide](https://style.tidyverse.org/) with the following adjustment:

- Use underscores `_` instead of spaces in file, directory, variable or column names
- In R Markdown:
  - Use dashes `-` for bullet points.
  - Use asterisks `*` for \**italicized*\* or \*\***bold**\*\*.
  - In code chunk options:
    - Always use spaces around `=`, i.e. ` = `.
    - Use dashes instead of spaces for code chunk names (if any).
    - The first option after the language option is not separated by a comma `,`, e.g. ` ```{r code-chunk-name, eval = TRUE}`

## Markdown, R Markdown and bookdown

Most of our teaching material is written in R Markdown using primarily the expanded [Markdown syntax](https://bookdown.org/yihui/rmarkdown/markdown-syntax.html) (see style guide above for additional conventions) and [R code chunks](https://bookdown.org/yihui/rmarkdown/r-code.html). A great place to start is to follow the introductions to [R Markdown](https://rmarkdown.rstudio.com/lesson-1.html) and [bookdown](https://bookdown.org/yihui/bookdown/introduction.html).

## The *educer* package

The main product you will work on is the *educer* package for R. [Package development](https://r-pkgs.org/) has many tools and covers many different aspects. The most crucial part to get started is [setting up your system](https://r-pkgs.org/setup.html).

The educer package contains tutorials that use the [*learnr* package](https://rstudio.github.io/learnr/).

## Resources for teaching and designing exercises

[Teaching tech together](https://teachtogether.tech/en/index.html)

[Design for How People Learn, Second Edition](https://www.oreilly.com/library/view/design-for-how/9780134211510/) (available on O'Reilly for free via UBC library)

General ideas for exercises:
- **Parsons Problem**: Users have to put scrambled lines of code in the correct order. 
- **Complete code**: Provide some or most code, and users need to fill in `<placeholder(s)>`.
- **Fix the error**: Provide a few code lines that do not run and contain one or more errors that users need to correct.
- **Provide the output**: Provide the final product of code (e.g. a graph) and ask users to write the code to create it.
- **Write code from scratch**: users need to write all of the code based on a text description.

## Additional resources

- [R for Data Science](https://r4ds.had.co.nz/)
- [Advanced R](https://adv-r.hadley.nz/)
- [Happy Git and GitHub for the useR](https://happygitwithr.com)
- [R Packages](https://r-pkgs.org/)
- [R Markdown: The Definitive Guide](https://bookdown.org/yihui/rmarkdown/)
- [bookdown: Authoring Books and Technical Documents with R Markdown](https://bookdown.org/yihui/bookdown/)
