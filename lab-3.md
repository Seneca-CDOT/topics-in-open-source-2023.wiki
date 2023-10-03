# Lab 3

## Due Date

Friday Sept 29 by Midnight.

## Overview

This week we are going to practice using git to manage multiple simultaneous changes in a single project, and use git merges.  To do this we'll continue to add some features to our TIL repos. This lab will help you practice the following:

- creating multiple branches to work on new features and fix bugs
- working on multiple code changes in parallel on separate topic branches
- adding features to existing code
- using `git merge` to do `fast-forward` and `three-way-recursive` merges
- fixing merge conflicts
- how to find and identify commits on GitHub

## Step 1. Pick your Features

You are going to make changes to your own repo (i.e., you can work on your own code this week).  Pick 2 of the following features to add to your project:

1. Add an optional `-l`, `--lang`, and/or `\l` flag, which indicates the language to use when generating the [lang](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/lang) attribute on the root `<html>` element.  For example, `--lang fr` would mean that the HTML documents are in French, and would include `<html lang="fr">`, while `-l pt-BR` would mean the text is using Brazilian Portuguese: `<html lang="pt-BR">`.  By default, use `en-CA` for Canadian English.
1. Make sure that the program exits with appropriate error codes in all cases.  If there are no errors, exit with `0`.  Otherwise, exit with a non-zero exit code (e.g., `-1`).
1. Add support for inline `<code>` blocks.  In Markdown, enclosing text in a single backtick causes the text to HTML to get rendered as `<code>...text...</code>`, and using [3-backticks creates fenced code block](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-and-highlighting-code-blocks).
1. Add support for a [horizontal rule](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/hr) in Markdown.  The Markdown `---` should get converted to an `<hr>` tag.
1. Pick another feature to implement of your own choosing.  Confirm that it's OK with your professor (it probably is).

In your project's GitHub repo, file Issues for each of the two features you want to add, and discuss the changes you will make in the Issue's descriptions.  Make sure the Issues are complete and detailed.

## Step 2. Create Topic Branches

For each of your chosen features, create a new topic branch.  For example, if you filed Issue #10 and Issue #11 you need to create 2 new topic branches off of `main`:

```sh
$ git checkout main
$ git checkout -b issue-10
$ git checkout -b issue-11
```

All work for Issue #10 should happen on the `issue-10` branch.  All work for Issue #11 should happen on the `issue-11 branch`.  None of your work should happen on `main` (we'll only merge there).  All work should be done on one of the **topic branches** you just made.

NOTE: you switch between your branches using `git checkout issue-10` or `git checkout issue-11` (use your branch names).  You can only switch branches if your working directory is **clean** (i.e., you committed any changes).

## Step 3. Implement Your Features

Throughout the week work on your two features.  You are free to discuss strategies and ideas with your classmates, but you must do your own work in the respective branches you created above (no pull requests this time, sorry!).

Your two features will likely involve modifying the same files and/or functions.  This is fine and to be expected.  Resist the desire to share any code between branches!  Keep all work for each feature in its own topic branch, and touch as little code as possible in each branch.  The less code you change, the easier it will be to merge everything later.

You can work on the features one after the other, or in parallel.  With software, it's common and often helpful to do more than one thing at a time: if you get stuck on one, you can switch to the other.

One of git's powers is to allow you to have many different versions of the same code all in existence at the same time.  This lets you quickly move back and forth between different projects on the same repository, without having to worry about losing your work.

Remember to `git add` and `git commit` as you go, and put all your commits on the correct branch.  Every change for Issue #10 goes on the issue-10 branch, etc.

## Step 4. Merge You First Feature Branch

When you have completed both features, and each branch contains the necessary code, it's time to **merge**.

We merge **into** a branch, so start by switching to your default branch (i.e., `main`) and merge the first feature branch (e.g., issue-10):

```sh
$ git checkout main
$ git merge issue-10
```

This merge should go smoothly, and assuming you haven't changed anything on `main` since you created your topic branches, git will do a `fast-forward` merge.  Confirm that it did, using `git log`.  If it didn't, determine why not.

## Step 5. Merge You Second Feature Branch

After you've merged your first branch, it's time to merge the second (e.g., `issue-11`):

```sh
$ git checkout main
$ git merge issue-11
```

This merge will likely require a `three-way recursive` merge, since git can't `fast-forward` your `main` branch.  You may also need to deal with merge conflicts.

Make sure you fix any/all merge conflicts before you complete the merge.  If you need help, ask on Slack.

When you're done, the `main` branch should contain the code for both feature branches, and both features should be working. Make sure your merges didn't break anything! 

Test, test, test, and test again.  Is the `main` branch still working?  Do you need to fix anything before going to the next step?  If so, commit to `main` to correct the problem(s).  Keep track of this, and discuss in your blog below.

## Step 6. Push your Main Branch to GitHub

Push your fully merged and tested `main` branch to GitHub:

```sh
$ git push origin main
```

## Step 7. Close your Issues

Close your original issues, and provide a link in the comments to the merge commit on GitHub that closes the feature.  On GitHub the URL for a commit follows this format:

https://github.com/username/project-name/commit/commit-sha

For example, the `11a9e21d73df8cbd67db7163b42b30e052fbcca0` commit (which we can shorten to `11a9e21`) for this repo is at:

https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

When you close your issue, add a comment like this:

> Closed by https://github.com/Seneca-CDOT/topics-in-open-source-2021/commit/11a9e21d73df8cbd67db7163b42b30e052fbcca0

## Step 8. Write a Blog Post

Write a blog post about the process of working in parallel branches in your project.  In your post, include links to everything you discuss (e.g., the project repo, your issues, your merge commits).

Discuss what you did, the changes you made for your features, and the process of doing your merges.  What problems did you have?  What did you learn?  What would you do differently next time?

## Submission

When you have completed all the requirements above, please add your details to the table below.

| Name          | Blog Post (URL)         | Issues URLs | Merge Commit URLs |
|---------------|-------------------------|---------------|-------------------------------|
|Example Name   | https://example.com/blog/1 | [10](https://github.com/example/tool-name/issues/10), [11](https://github.com/example/tool-name/issues/11) | [ddeaf180](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca), [10b146ff](https://github.com/Seneca-CDOT/topics-in-open-source-2020/commit/10b146ff54a196bfbd120322d0a7fa56b8070892)|
| Hyunjeong Choi | https://dev.to/avelynhc/process-of-working-in-parallel-branches-in-github-14em | [6](https://github.com/avelynhc/til_tracker/issues/6), [7](https://github.com/avelynhc/til_tracker/issues/7) | [0f155cf8](https://github.com/avelynhc/til_tracker/commit/0f155cf887ffc53d9b41300f4f0b73f69fe67c70), [072cc8c4](https://github.com/avelynhc/til_tracker/commit/072cc8c446f3a93c7e3f4e2ca7a12d5ffaba2e57)|
| Soham Thaker | https://dev.to/soham-thaker/adding-features-to-my-open-source-project-4m8f | [8](https://github.com/sdthaker/Node-TILify/issues/8), [11](https://github.com/sdthaker/Node-TILify/issues/11) | [80ccd5b](https://github.com/sdthaker/Node-TILify/commit/80ccd5b447b6ebd9aac2f99a6a13b63000fe6c84), [cd87b5c](https://github.com/sdthaker/Node-TILify/commit/cd87b5ce557cca7d2fe2fbae00699cc422dfc04b) |
| Omar Hussein | https://dev.to/omalk98/resolving-parallel-branches-2g87 | [9](https://github.com/omalk98/TILvert/issues/9), [10](https://github.com/omalk98/TILvert/issues/10) | [ef0bb68](https://github.com/omalk98/TILvert/commit/ef0bb68d40bd257020ab4f292e6240758277b5d5), [9005b6a](https://github.com/omalk98/TILvert/commit/9005b6abc9bb83b92cd7bee0edccaa9c8f170820) |
| Ronald Roldan | [Syncing the maps.. ](https://dev.to/rabroldan/syncing-the-maps-3knn)| [Issue 9](https://github.com/rabroldan/Waypoint/tree/issue-9) , [Issue 15](https://github.com/rabroldan/Waypoint/tree/issue-15)| [Merge 9](https://github.com/rabroldan/Waypoint/pull/11) , [Merge 15](https://github.com/rabroldan/Waypoint/pull/15) |
| Yousef Majidi | https://dev.to/yousefmajidi/merge-conflicts-1g8m | [9](https://github.com/Yousef-Majidi/Learn2Blog/issues/9), [10](https://github.com/Yousef-Majidi/Learn2Blog/issues/10) | [9b83415](https://github.com/Yousef-Majidi/Learn2Blog/commit/9b834155e6c7c8dfbf188933948a25f4f7e84330), [8b24da6](https://github.com/Yousef-Majidi/Learn2Blog/commit/8b24da6d396385665be9a8aed589dc476435afcd) | 
|Pavel Belokon | https://dev.to/pbelokon/merging-branches-m9p | [6](https://github.com/pbelokon/BukuRain/issues/6), [7](https://github.com/pbelokon/BukuRain/issues/7) | [73d87b8](https://github.com/pbelokon/BukuRain/commit/73d87b80a8c19df967e9df65375eead93f782da2), [69bcdf6](https://github.com/pbelokon/BukuRain/commit/69bcdf6849bcc6703f5c8953b21f5ee334d6d3cc)|
| Maryam Najibi | https://dev.to/mnajibi/branching-out-introducing-new-features-and-smarter-error-handling-12d | [11](https://github.com/mnajibi/tml/issues/11), [12](https://github.com/mnajibi/tml/issues/12) | [af8f581](https://github.com/mnajibi/tml/commit/af8f581868748e76b9e33ddc48dae11e5880ce9f), [5d53451](https://github.com/mnajibi/tml/commit/5d53451059194a0214f3f9017bdf460667c1a2ac) | 
| Katie Liu | https://dev.to/katiel/working-in-parallel-branches-in-git-129n | [8](https://github.com/kliu57/go-go-web/issues/8), [9](https://github.com/kliu57/go-go-web/issues/9) | [121a461](https://github.com/kliu57/go-go-web/commit/121a46142250562bb368b4d552d1ceeda0567bf8), [239031d](https://github.com/kliu57/go-go-web/commit/239031dba3848d562e1903e7b1e930d9c5bca645) |
| Yumei Wang | https://dev.to/wanggithub0/working-on-parallel-branches-and-merging-with-git-14mb | [9](https://github.com/WangGithub0/ConvertTxtToHtml/issues/9), [10](https://github.com/WangGithub0/ConvertTxtToHtml/issues/10) | [1b0ed3b](https://github.com/WangGithub0/ConvertTxtToHtml/commit/1b0ed3b3b0d4b725c51f924af4440eede0b1e87c), [b5b970d](https://github.com/WangGithub0/ConvertTxtToHtml/commit/b5b970d109574aa11bb72088c5e5c5c3af0f7166) |
| Seog-Jun Hong | https://dev.to/seogjun/merge-my-branches-into-main-1cjd | [9](https://github.com/seog-jun/til-tool/issues/9), [10](https://github.com/seog-jun/til-tool/issues/10) | [5edc2be](https://github.com/seog-jun/til-tool/commit/5edc2bef6815cce7d705075387e5336dc2ec8793), [6615fa1](https://github.com/seog-jun/til-tool/commit/6615fa13eead494542c648b8048e58fba81190b7) |
| Nicolas Amatuzio | https://dev.to/namatuzio/developing-two-functionalities-in-parallel-branches-using-github-355m | [17](https://github.com/Namatuzio/tiller/issues/17), [18](https://github.com/Namatuzio/tiller/issues/18) | [358d1e4](https://github.com/Namatuzio/tiller/commit/358d1e45d4710ad55aab1effa4c9f890c261450e), [f6e9262](https://github.com/Namatuzio/tiller/commit/f6e9262f86b5d6749795cddb9b0188d3bf9a5368) |
| Marco Pasqua | https://dev.to/pasqua101/til-merging-in-git-457b | [10](https://github.com/Pasqua101/txt-to-HTML-converter/issues/10), [12](https://github.com/Pasqua101/txt-to-HTML-converter/issues/12), [14](https://github.com/Pasqua101/txt-to-HTML-converter/issues/14), [16](https://github.com/Pasqua101/txt-to-HTML-converter/issues/16) | [b756920](https://github.com/Pasqua101/txt-to-HTML-converter/pull/11/commits/b756920d1b93f9889b25ca39f5b58f05b66e1852), [e3828ee](https://github.com/Pasqua101/txt-to-HTML-converter/pull/13/commits/e3828eee3d23be88089714800cb3a8db48fee4f8), [5ed1aa1](https://github.com/Pasqua101/txt-to-HTML-converter/pull/15/commits/5ed1aa10119b47b8c1c94922892f9f2004ee9e8c), [24d60e5](https://github.com/Pasqua101/txt-to-HTML-converter/pull/17/commits/24d60e516d65f29ed75698cc84295c5721ae1918)
| Amnish Singh Arora | https://dev.to/amnish04/another-day-another-merge-536d | [Issue 8](https://github.com/Amnish04/til-page-builder/issues/8), [Issue 9](https://github.com/Amnish04/til-page-builder/issues/9) | [6974f99](https://github.com/Amnish04/til-page-builder/commit/6974f9921e90236d970c75dad202a5633818224f), [bba7832](https://github.com/Amnish04/til-page-builder/commit/bba7832d9129eac67f3b0ea818adf54fef269e05) |
Ian Buenconsejo | [Merging branches](https://dev.to/rook4715/merging-branches-1mid) | [8](https://github.com/rook4715/tiller/issues/8), [9](https://github.com/rook4715/tiller/issues/9) | [d903179](https://github.com/rook4715/tiller/commit/d903179b0a60dca72b7a8a5a4c8064f871ad602c), [b64a7e3](https://github.com/rook4715/tiller/commit/b64a7e3386bf740a59d16fdfb8f4394b64f536af), [fb64369](https://github.com/rook4715/tiller/commit/fb64369a62be05b9ef0b0a1f7c91cda464b9c0fe) |
| Rachit Chawla | [Navigating Git Merge](https://dev.to/rachit1313/navigating-git-merge-542h)|[9](https://github.com/Rachit1313/txtToWeb/issues/9), [10](https://github.com/Rachit1313/txtToWeb/issues/10)|[16bef50](https://github.com/Rachit1313/txtToWeb/commit/16bef507bf8de69d28b6ecdf69eeaa586101677b), [dedcee3](https://github.com/Rachit1313/txtToWeb/commit/dedcee3d143b69424a3cfedee0e0657d384ec5ad), [2abce65](https://github.com/Rachit1313/txtToWeb/commit/2abce6530a9d16e90b5e2c85ad5fefcb7cd56b33) |
| Bhavikkumar Mistry | https://dev.to/bhmistry/enhancing-txttohtml-adding-inline-code-blocks-fenced-code-blocks-and-horizontal-rules-n2m |[11](https://github.com/bhavik001/TxtToHTML/issues/11), [12](https://github.com/bhavik001/TxtToHTML/issues/12)|[525e313](https://github.com/bhavik001/TxtToHTML/commit/525e313f61526ceca81e43eb7a52c6f3438d2bb6), [fb0a837](https://github.com/bhavik001/TxtToHTML/commit/fb0a83710a01e926fd4feb59887cee8ff97e7603)|
| Ian Jacobs | https://dev.to/ijacobscpa/an-example-of-merging-parallel-branches-in-github-1ii4 | [10](https://github.com/ijacobs-cpa/textml/issues/10), [11](https://github.com/ijacobs-cpa/textml/issues/11) | [ed50a9](https://github.com/ijacobs-cpa/textml/commit/ed50a9dd372576254b56967892bac1511af24c7b), [c1e4bff](https://github.com/ijacobs-cpa/textml/commit/c1e4bff3aa7c9be4f370bd1ef5c2ea5991bb8a86) |
| Shaily Shah | https://dev.to/sshah135/lab-3-adding-new-features-to-the-tool-c4d | [4](https://github.com/sshah135/Converter-txtToHtml/issues/4),[6](https://github.com/sshah135/Converter-txtToHtml/issues/6) | [267d003](https://github.com/sshah135/Converter-txtToHtml/commit/267d003513193c3365909919b91a1d215e663536), [7470df3](https://github.com/sshah135/Converter-txtToHtml/commit/7470df385568d701368973bdaac4823070cfdc07) |
| Muzzammil Ismathhimam | https://dev.to/mismathh/working-with-parallel-branches-45k7 | [10](https://github.com/mismathh/TILerator/issues/10), [11](https://github.com/mismathh/TILerator/issues/11) | [0a30c9d](https://github.com/mismathh/TILerator/commit/0a30c9db4bd1e388f1c74d92cc1de3f04db73935), [3d7ac7d](https://github.com/mismathh/TILerator/commit/3d7ac7d6d8252a9b0324e495134b4a462088c2fa) |
| Jilesh Patel | https://dev.to/jilesh980/implementing-new-features-to-till-tool-1b7 | [7](https://github.com/Jilesh980/Text-To-HTML/tree/issue-7), [8](https://github.com/Jilesh980/Text-To-HTML/tree/issue-8) | [8f8296a](https://github.com/Jilesh980/Text-To-HTML/pull/9/commits/8f8296ab3f79acea5349bfbdd5d6c7dea2f0e3a4), [f000f90](https://github.com/Jilesh980/Text-To-HTML/pull/10/commits/f000f90626222cf62466fd64ec6b653ff7d8aeba) 
| Sher Ali Khan | https://dev.to/alikhan1001/working-on-my-github-repository-to-practice-multiple-changes-in-a-single-project-43in | [1](https://github.com/alikhan1998/fragments/blob/main/issue1.js), [2](https://github.com/alikhan1998/fragments/blob/main/issue2.js) | https://github.com/alikhan1998/fragments |
| Amirreza Helaliesfahani | https://dev.to/ahelali/parallel-branches-1477 | [5](https://github.com/Amir-Helali/Txt2StaticHtml/issues/5), [6](https://github.com/Amir-Helali/Txt2StaticHtml/issues/6) | [82db6e6](https://github.com/Amir-Helali/Txt2StaticHtml/commit/82db6e6e6828851499e8994edc0ac541714a7a9e), [4537b13](https://github.com/Amir-Helali/Txt2StaticHtml/commit/4537b13b4ed3198551a2cf1dafeb2a0c8d613747)
| Bryce Seefieldt | https://dev.to/bseefieldt/working-with-parallel-branches-and-merges-5cd7 | [15](https://github.com/bryce-seefieldt/ez-txt2html/issues/15), [16](https://github.com/bryce-seefieldt/ez-txt2html/issues/16) | [cdcf8b5](https://github.com/bryce-seefieldt/ez-txt2html/commit/cdcf8b5f3f6c7d413fb072e7233a66249cc31843), [a599961](https://github.com/bryce-seefieldt/ez-txt2html/commit/a599961e9f00f7b07092a988fc21c31024d802ea) |
| Mingming Ma | https://dev.to/mingming-ma/managing-github-branches-3l91 | [9](https://github.com/mingming-ma/txt2html/issues/9) [10](https://github.com/mingming-ma/txt2html/issues/10) | [627a890](https://github.com/mingming-ma/txt2html/commit/627a89046a578d49d1cff45dfde12d20ef5d37b5), [3fab6c9](https://github.com/mingming-ma/txt2html/commit/3fab6c9619e8876f7da7183522db445ac82cfb53) |
| Paul Kim | https://dev.to/paulkim26/working-with-parallel-branches-11ba | [15](https://github.com/paulkim26/til-to-html/issues/15), [16](https://github.com/paulkim26/til-to-html/issues/16) | [70046c1](https://github.com/paulkim26/til-to-html/commit/70046c1fd809e0ba1f3e171cebbf204b6ab7b461), [6e3ab4d](https://github.com/paulkim26/til-to-html/commit/6e3ab4d375d8b9fa031e71e6a6781ff90d287442) |
| Vishnu Das Puthukudi | https://dev.to/vishnudas2003/enhancing-text2page-adding-markdown-and-code-block-supportlab-3-2mi2 | [10](https://github.com/Vishnudas2003/Text2Page/issues/1), [11](https://github.com/Vishnudas2003/Text2Page/issues/2) | [bdf22c4](https://github.com/Vishnudas2003/Text2Page/commit/bdf22c4b50f94f8dd7be38872d0da7e9b2c0e2e5), [e1790d1](https://github.com/Vishnudas2003/Text2Page/commit/e1790d1144008206c1b2cc06314c13ff1f475f8b) |
| Roy J. Wignarajah | https://dev.to/rjwignar/first-merge-2e36 | [5](https://github.com/rjwignar/ctil/issues/5), [7](https://github.com/rjwignar/ctil/issues/7) | [ea73b83](https://github.com/rjwignar/ctil/commit/ea73b838723d45872be2c66563e6758cae709e3d), [2db15e1](https://github.com/rjwignar/ctil/commit/2db15e16ac9acbab5866c4f7816a46f4d534af53) |