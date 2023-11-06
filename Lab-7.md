# Lab 7

## Due Date

Friday November 3 by Midnight.

## Overview

This week we are focused on managing project complexity through the use of **Static Analysis** tooling.  Static analysis tools operate on our source code (static) vs. running program (dynamic).  They help us maintain the quality of our source code by fixing formatting issues, spotting suspicious coding constructs, or alerting us to common errors.  Most of us wouldn't write a document in a word processor without spellcheck, and neither should programmers write code without linters and other static analysis tools.  Using these tools is critical in a collaborative project with lots of contributors.  Programming is hard, and the best programmers know that they can't do it without good tools to help them.

**NOTE: Please watch [this week's video lecture](https://www.youtube.com/watch?v=KXdm4eQdc5s) before you start this lab.**

This lab will help you learn to work with and set up the following:

- an automatic source code formatter
- a source code linter
- command-line or project build scripts to run your static analysis tooling
- editor/IDE integration of your static analysis tooling
- write contributor documentation to setup and use your tools

For this lab you will are asked to work on your own TIL project repo.  However, you are free to collaborate and help each other as you do these steps.  Make use of the course's community on Slack and GitHub. 

## Step 1: Create a Branch

Create a branch for your work.  All steps in this lab should be done on this branch, and you are encouraged to commit regularly (e.g., after you get each step working, commit).  When you are done, you'll be asked to squash all of your commits and merge to your default branch.

## Step 2: Create a CONTRIBUTING.md File

Create a new file, `CONTRIBUTING.md`, in the root of your project.  Move all sections of your `README.md` file that deal with setup and development to `CONTRIBUTING.md`.  When you are done the `README.md` file should discuss **what** your project is and how to **use* it, and `CONTRIBUTING.md` should discuss how to **develop** it.  There are various templates and [generators](https://generator.contributing.md/) for creating your own `CONTRIBUTING.md` if you need help.

We will be adding more details to `CONTRIBUTING.md` in the next steps.

Commit all the changes you've made to git.

## Step 3: Add a Source Code Formatter

Automatic source code formatters (also known as beautifiers or "pretty printers") take source code as input and produce properly formatted output.  Their goal is to establish a common format for all source code in the project.  

Pick a source code formatter for your language and add it to your repo.  Here are some suggestions, but you are free to use another that you want to try:

- JavaScript [Prettier](https://prettier.io/) or [Standard](https://standardjs.com/) 
- Java [Google Java Format](https://github.com/google/google-java-format) 
- Python [Black](https://pypi.org/project/black/) or [Ruff Formatter](https://docs.astral.sh/ruff/formatter/)
- C# [CodeFormatter](https://github.com/dotnet/codeformatter) or [Reshaper](https://www.jetbrains.com/resharper/) or [dotnet-format](https://github.com/dotnet/format)
- Go [gofmt](https://golang.org/cmd/gofmt/)
- Rust [rustfmt](https://rust-lang.github.io/rustfmt)
- C++ [clang-format](https://www.clangpowertools.com/blog/getting-started-with-clang-format-style-options.html)

After you've picked a formatter, do all of the following: 

- Read the docs for your formatter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Setup the formatter in your project.  This might mean adding files, packages, and settings.
- Often we configure settings for how the output should look (e.g., how to indent, where to put whitespace).  Choose any settings and add them to the formatter's configuration.  Ideally you shouldn't change the defaults if you can avoid it.  Automatic source code formatting means letting a tool decide instead of using personal preference, so *everyone* hates some parts of how the code looks, but generally we all agree it's better.
- Add any files or folders to be ignored.  You shouldn't format all the files in your project, only the ones you are developing.
- Create a simple "one-step" solution for running your formatter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language or package manager.  You must end up with a command you can run at the command line that calls your formatter.
- Run the formatter via the command line on your entire project's source code.  Look at everything it's changed and make sure things are OK, then commit the changes.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the formatter until everything works again.
- Document how to use the formatter and its command line "script" in `CONTRIBUTING.md`.

How much did the formatter change your code?  Were there are lot of indentation and formatting issues?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 4: Add a Linter

Linters help us spot common and subtle mistakes that all programmers make, or help us avoid certain code patterns that lead to bugs.  We want to make it easy for ourselves and new developers joining our project to not introduce bugs or bad code.

Pick a linter for your language and add it to your repo.  Here are some suggestions, but you are free to use another that you find:

- JavaScript [ESLint](https://eslint.org) or [TypeScript ESLint](https://typescript-eslint.io/) or [Standard](https://standardjs.com/)
- Java [SpotBugs](https://spotbugs.github.io/) 
- Python [Flake8](https://flake8.pycqa.org/en/latest/index.html) or [PyLint](https://www.pylint.org/) or [Ruff](https://docs.astral.sh/ruff/)
- C# [StyleCopAnalyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers) 
- Go [golint](https://github.com/golang/lint) or [golangci-lint](https://golangci-lint.run)
- Rust [rust-clippy](https://github.com/rust-lang/rust-clippy#usage)
- C++ [clang-tidy](https://clang.llvm.org/extra/clang-tidy/)

After you've picked a linter, do all of the following: 

- Read the docs for your linter.  There will be detailed instructions on setup and configuration.  Make sure you've read them before you proceed.
- Set up the linter in your project.  This might mean adding files, packages, and settings.
- Often we configure various linting rules (e.g., what to check for and what to ignore).  Choose any settings and add them to the linter's configuration.
- Add any files or folders to ignore.  Not everything in our project can or should be linted.
- Create a simple "one-step" solution for running your linter on the entire project **from the command line**.  This could be an `npm` script, a shell script, or some other method common to your language or package manager.
- Run the linter via the command line on your entire project's source code, fix the warnings and errors it finds, and repeat the process until there are no issues.  Once this is done, commit the changes.
- Learn how to add one-off lint ignore comments to your code.  Often there are specific lines of code where, for one reason or another, we can't fix a linting error.  Instead, we need to tell our linter to ignore this line, or ignore this whole function, or ignore this whole file.  Make sure you know how to do this, and use it if necessary.
- Make sure your project still works!  Did you break anything in your program by making these changes?  If so, fix them now and re-run the linter until everything works again.  It's usually possible to disable linters via special comments in your source code, but it's a better idea to fix the code so it doesn't have any issues.  Rewrite any code that the linter says is problematic.
- Document how to use the linter and "script" in `CONTRIBUTING.md`.

How many errors or warnings did the linter produce for your code?  How hard was it to fix them all?  Remember this for your blog post.

Commit all the changes you've made to git.

## Step 5: Editor/IDE Integration

Running static analysis tools at build time (i.e., using our scripts) is great because we can automate it.  However, it's also nice to provide a way to integrate them into our editor or IDE so that we get the benefits while we are writing code.  An automatic source code formatter can be run whenever we save a file.  Similarly, we can have a linter running continuously and underlining errors or warnings as we type.  This lets us fix issues as soon as make them, and helps us produce better code.

We could set up our own personal editor to work the way we like, but then new contributors wouldn't have the same development environment as we do.  Instead, it's common to create configuration files and folders in our project that get read by the user's editor and and applied automatically.  For example, Visual Studio Code settings can be placed in a `.vscode/` folder.

Research how to integrate your Source Code Formatter and Linter into your editor.  I highly recommend using VSCode, but you can use which ever editor is most common to your language.  Add any necessary configuration folders, extensions, and files to run your formatter when the user save's their code.  Also, integrate the linter so that warnings and errors are automatically shown.

Both steps will likely involve adding plugins or add-ons to your editor, and this may also be something that you can include in a configuration file.

Once you have this working on your own computer, document how to get it working on a contributor's machine in `CONTRIBUTING.md`.  NOTE: prefer using automatic configuration files over manual instructions that people have to do.  The more you can automate this, the more likely it is that people will use it.

Commit all the changes you've made to git.

## Step 6: (Optional) Add a Git Pre-Commit Hook

If you're still up for a challenge, try to setup a git **pre-commit** hook to run your source code formatter on any changes that are being committed.  This will help developers not forget to run the formatter before they submit any changes or make a pull request.  The process for creating a git hook will be slightly different for each language or platform, so do some research.

## Step 7: Squash, Commit, Merge, Push

When you are done making code changes, rebase and squash your commits to a single commit.  Merge this with your `main` branch and push it to your `origin`.

Make note of the git commit URL for the work you did on this lab.

## Step 8: Write a Blog Post

When you have completed the required steps above, please write a detailed blog post.  In your post, discuss the following:

- Which tools did you choose?  Why did you choose them?  Provide links to each tool and briefly introduce them.
- How did you set them up in your project?  Be detailed so that other developers could read your blog and get some idea how to do the same.
- What did the tools find in your code?  Did you have to fix a lot of issues?
- How did you get the tools to run from the command line?
- How did you integrate the tools with your editor/IDE?
- What did you learn from the process?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Git Commit URL                                                     |
|---------------|-------------------------|--------------------------------------------------------------------|
| Soham Thaker | [Adding code formatting, linting, pre commit hooks and beyond...](https://dev.to/sdthaker/adding-code-formatting-linting-pre-commit-hooks-and-beyond-4mkh) | [7bf78de7](https://github.com/sdthaker/Node-TILify/commit/7bf78de7d36fcad63987551ae3d7097035876955) |
| Hyunjeong Choi | https://dev.to/avelynhc/use-of-static-analysis-tooling-214f | [abb9bed](https://github.com/avelynhc/til_tracker/commit/abb9bed9f4eb97f559e7ef8fce480cb6b2db2c7a) |
| Shaily Shah | https://dev.to/sshah135/my-journey-with-prettier-eslint-and-vscode-4fk9 | [20cd647b](https://github.com/sshah135/Converter-txtToHtml/commit/20cd647b1f4d711525e734ce13f7da0e1ede7c60) |
| Marco Pasqua | https://dev.to/pasqua101/picking-out-a-formatter-and-linter-for-my-open-source-project-1gj2 | [93995ff](https://github.com/Pasqua101/txt-to-HTML-converter/commit/93995ffad02261d7a407e5141b8f646d5244a802) |
| Bhavikkumar Mistry | https://dev.to/bhmistry/streamlining-code-quality-with-linters-formatters-and-editor-integration-1i38 | [620c143](https://github.com/bhavik001/TxtToHTML/commit/620c1436599e33881c6328932ccc76d071e16a46) |
| Nicolas Amatuzio | https://dev.to/namatuzio/code-standards-and-consistency-with-ruff-linter-and-formatter-333m | [fe26e2a](https://github.com/Namatuzio/tiller/commit/fe26e2a659d41b2881cf6a871d9f8d28ccf4db54) |
|Ronald Roldan| [We need Cheese! Gromit!](https://dev.to/rabroldan/we-need-cheese-gromit-562m)| [Lab 7 squashed commit and merged #20](https://github.com/rabroldan/Waypoint/pull/20/commits/00ccda1bc4854d25c85a4d3d22f61ab35a7db4d7)|
| JILESH PATEL | https://dev.to/jilesh980/improving-code-through-linters-formatters-and-editor-integration-1a19 | [7683f58](https://github.com/Jilesh980/Text-To-HTML/commit/7683f5864e13b67456ded5654cdabf068def3c3d)
| Yumei Wang | https://dev.to/wanggithub0/adding-static-analysis-tools-3m7o | [f911c9b](https://github.com/WangGithub0/ConvertTxtToHtml/commit/f911c9b08cdc5c8651f5a86c58df6ac237d52fea)
| Yousef Majidi | [Enhancing Your Open-Source Project with Static Analysis Tools](https://dev.to/yousefmajidi/enhancing-your-open-source-project-with-static-analysis-tools-1hj2) | [6db4b28](https://github.com/Yousef-Majidi/Learn2Blog/commit/6db4b28c21df360171cc6d2e018450b25f725055)
| Pavel Belokon | [Blog Post](https://dev.to/pbelokon/static-analysis-tooling-53a2) | [7e3c12d](https://github.com/pbelokon/BukuRain/commit/7e3c12d42a0e1a11973730eb27368ecec0f43aa8)
| Katie Liu | https://dev.to/katiel/using-formatter-and-linter-on-my-open-source-project-22k9 | [c474ad1](https://github.com/kliu57/go-go-web/commit/c474ad12f027ee2116ac881672c70a1f7fa8d405) 
| Vishnu Das Puthukudi | https://dev.to/vishnudas2003/enhancing-code-quality-and-workflow-in-text2page-3cdd | [f57ec99](https://github.com/Vishnudas2003/Text2Page/commit/f57ec9935c2d11a442ffa8f1f05e65834a24bda0)     
| Rachit Chawla | https://dev.to/rachit1313/enhancing-code-quality-a-journey-with-black-and-pylint-2a85 | [bde673a](https://github.com/Rachit1313/txtToWeb/commit/bde673a1373f22a544fbf297e3b17f6df80fae50)                                            |
| Mingming Ma | https://dev.to/mingming-ma/python-black-and-flake8-configuration-in-vs-code-as-of-november-3-2023-13ag | [630a21c](https://github.com/mingming-ma/txt2html/commit/630a21c368fee911bc3e1685496d003b14039f04)
| Amnish Singh Arora | https://dev.to/amnish04/static-analysis-tooling-11e3 | [99dc50e50e72c122260de12f5b6b2a0832b93cbe](https://github.com/Amnish04/til-page-builder/commit/99dc50e50e72c122260de12f5b6b2a0832b93cbe)
| Amirreza Helaliesfahani | https://dev.to/ahelali/static-analysis-with-roslynator-and-dotnet-format-2a7c | [068a4bc](https://github.com/Amir-Helali/Txt2StaticHtml/commit/068a4bc24805ccce9405b3773906354fdffd680a)
| Omar Hussein | [Preparing Your TypeScript Project for Consistent Contribution](https://dev.to/omalk98/preparing-your-typescript-project-for-consistent-contribution-25g1) | [e24e144](https://github.com/omalk98/TILvert/commit/e24e144a585a3a9bafc5fb8a2ca2391b0f797c04) |
| Maryam Najibi | https://dev.to/mnajibi/making-coding-easier-my-story-with-cool-coding-tools-4foc | [47b638d](https://github.com/mnajibi/tml/commit/47b638ddded22bfd1503fe75ea8dcb9f86f3da86) |
| Seog-Jun Hong | https://dev.to/seogjun/add-prettier-and-linter-2cge | [6f97042](https://github.com/seog-jun/til-tool/commit/6f9704246d028d4a0b15bb2a19e6c70dc8bb9df0) |
| Paul Kim | https://dev.to/paulkim26/adding-static-analysis-tooling-5mg | [7343b26](https://github.com/paulkim26/til-to-html/commit/7343b26f0fb953da3edc30bbb70f28200f64697a) |
| Roy J. Wignarajah | [Static Analysis Tools and My Trouble Adding Them](https://dev.to/rjwignar/static-analysis-tools-and-my-trouble-adding-them-4j4d) | [6462120](https://github.com/rjwignar/ctil/commit/6462120b60a01089694db6342e3747a9b55b7403) |
| Bryce Seefieldt | https://dev.to/bseefieldt/format-and-lint-for-python-open-source-moo | [4541c14](https://github.com/bryce-seefieldt/ez-txt2html/commit/4541c14900653522325ee1fec5cbd0a00f32ebd3) |
