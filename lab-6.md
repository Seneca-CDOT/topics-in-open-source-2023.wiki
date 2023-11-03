# Lab 6

## Due Date

Monday Oct 30 by Midnight.

NOTE: you have an extra week to complete this lab, which is also longer than previous labs. Please don't leave it until the last minute.  Start it now and iterate on it over the next few weeks.

## Overview

Over the next two weeks, we are going to extend our 0.1 projects by exploring the features of another similar open source project, [Docusaurus](https://docusaurus.io/).  We'll also use this lab in order to learn how Docusaurus works. For the past few years, Seneca has been in the process of converting many of our courses' notes to use Docusaurus.  You might have used these as part of your C/C++ courses.

[Docusaurus](https://docusaurus.io/) is a React-based static site generator [built and maintained by Facebook](https://github.com/facebook/docusaurus).  It helps projects document their technology for users and developers, without having to put a lot of effort into creating a full website. Lots of projects use Docusaurus for their project documentation, for example [Jest](https://jestjs.io/), [Redis](https://developer.redis.com/), [creact-react-app](https://create-react-app.dev/), [Home Assistant](https://developers.home-assistant.io/), [React Native](https://reactnative.dev/), and [many more](https://docusaurus.io/showcase).

This lab will help you practice the following:

- setting up and learning the Docusaurus project for a documentation site
- evaluating existing open source projects for inspiration and ideas when building your own solutions
- reading the code for a large/mature open source project
- prototyping a new feature and implementing a working proof-of-concept
- planning future work via Issues

## Step 1: Learning Docusaurus

Please read the [Docusaurus Docs](https://docusaurus.io/docs) and [Installation instructions](https://docusaurus.io/docs/installation). Create a new Docusaurus website and repo and publish your sample site. NOTE: you don't need to write any documentation, just learn how the tool works, get it working and hosted on your site's GitHub Pages.

When you're done, you should have two URLs:

1. A new GitHub Repo: https://github.com/{your-username}/{your-docusaurus-sample-repo}
1. A new GitHub Pages hosted Site: https://{your-username}.github.io/{your-docusaurus-sample-repo}

# Step 2: Copy a Cool Feature from Docusaurus 

Docusaurus is full of cool and interesting features. In the open source world, it's fine to copy where licenses allow it. [Docusaurus' License](https://github.com/facebook/docusaurus/blob/main/LICENSE) allows you to "use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software," as long as you accept the license.

You are asked to pick a feature of Docusaurus that you think is interesting. You are free to pick whatever feature you like based on Docusaurus, but here are some suggestions:

- Search Engine Optimization (SEO), including `meta` tags in the HTML head
- Improved Accessibility of generated HTML
- [Themes](https://docusaurus.io/docs/using-themes)
- [Plugins](https://docusaurus.io/docs/using-plugins)
- Configurable [Sidebar](https://docusaurus.io/docs/sidebar) (i.e., table of contents)
- Syntax Highlighting for code blocks
- Search
- [Static Assets](https://docusaurus.io/docs/static-assets#referencing-your-static-asset) for images, stylesheets, etc.
- [Markdown Frontmatter](https://docusaurus.io/docs/api/plugins/@docusaurus/plugin-content-docs#markdown-frontmatter) support

These are just a few examples, you are free to pick something else that interests you.

# Step 4: Read the Code

Reading source code is a critical skill.  The best way to do it is to have a goal--it's hard to read source code like a book (i.e., you don't sit down and start reading at `main()`!).  You want to use tools to help you navigate around and find what you're looking for.  We'll practice reading-with-a-goal by using Docusaurus and your chosen Feature from the previous step.

You are asked to try and locate all of the code related to your feature.  This includes:

- implementation
- tests
- build or configuration settings
- docs

Here are some strategies we can use:

1. [git grep](https://git-scm.com/book/en/v2/Git-Tools-Searching).  Git has built-in search capabilities.  Whenever you `clone` a repo, you can use `git grep` to search within the tracked files and folders.  For example, you might look for a keyword like a function name, a string you see in the UI, etc.
2. [GitHub Code Search](https://github.com/features/code-search).  GitHub also has many advanced search features built into the UI.  Using it you can navigate files and folders, look at type information (e.g., click a function to see where it's defined or referenced).  There are lots of [powerful features to explore](https://www.youtube.com/watch?v=ujVY8xqkflQ).
3. [Using AI](https://chat.openai.com/).  Large Language Models (LLMs) like ChatGPT and others are excellent for helping us understand what existing code is doing.  If you are looking at a piece of code and struggling to make sense of it, try asking ChatGPT or another LLM for help.  You can paste in the code you're reading and ask for detailed explanation of how it was implemented or ask specific questions about certain syntax you don't understand.

# Step 5: Write Your Code Reading Results

Create a blog post explaining what you learned about how your feature is implemented.  Be detailed and technical!  Include links to files or lines of code you reference.  Give a summary of what the feature is and how it works.  Next, talk about how the code that makes it work is organized and written.  Give examples of things you learned while reading the code (e.g., styles of programming or ways of solving problems you've never thought about before), aspects that were hard to understand, and anything you're still trying to decipher.  Also talk about the strategies you used to read the code.  Were you able to learn everything you needed from GitHub?  Did you need to use AI to help?  What worked best?

Often code reading is something we do to get a sense vs. a perfect understanding of how software works.  Don't pressure yourself to be perfect, but also don't give up easily.  If you get stuck, take a break and come back to it again another day.

# Step 6: Plan your Feature and File Issues

Now it's your turn to implement something similar in your own project.  Plan how you'll implement a prototype of this feature using GitHub Issues.  File Issues in your repo to document what needs to be done and ideas on how you'll approach the work.  The smaller you can make each Issue, the easier it will be to fix them.

Next, prototype the feature in your project.  Prototyping means building just enough of a feature in order to understand how the finished version might work.  It doesn't need to be 100% complete or perfect.  With a prototype, going fast is more important than being meticulous and detail oriented.

Create a branch and start implementing your code, committing to git as you knock-off various bits of the work.

When you're done, you should have something that can be squashed and merged into your default branch.  It can be a simple proof-of-concept (missing key elements), as long as it works and proves your idea.

# Step 7: File Follow-Up Issues

The chances of you being able to write the entire feature in the time you have are slim.  By the end of the two weeks, for any aspects of the feature that you can't get done, file more Issues to be fixed later on.  Challenge yourself to stay on schedule, and convert unfinished work into Issues to be solved in subsequent releases.  Figure out what you need to cut in order to ship something on time.  Shipping on time is more important than being perfect and never shipping. Software is never done, so it's important to learn to embrace the chaos of rolling releases and ongoing bug fixes. 

# Step 8: Write a Blog Post about your Feature

After you're all done, write about your project's new feature.  Here are some ideas to touch on in your post:

- Describe your feature.  How does it work?  What problem(s) does it solve?  What does it do?
- What did you build it?
- How did Docusaurus inspire your feature?
- What did you do similarly to Docusaurus, and what did you do differently?
- What are your next steps for the feature and how can people get involved to help you move it forward (e.g., issues you've filed)

Remember, make sure you include URLs to everything you discuss.

## Submission

When you have completed all the requirements above, please add your details below, copying the template:

***

### Student Name

1. Docusaurus GitHub Repo: https://github.com/{your-username}/{your-docusaurus-sample-repo}
1. Docusaurus GitHub Pages hosted Site: https://{your-username}.github.io/{your-docusaurus-sample-repo}
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/{your-name}/reading-docusaurus-code
1. Blog Post about Prototype Feature in your Project: https://dev.to/{your-name}/announcing-my-new-feature
1. GitHub Commit https://github.com/{your-username}/{your-repo}/commit/ddeaf180bcde5ebed04b695453fa52cf6b410aca

***

### Soham Thaker

1. Docusaurus GitHub Repo: https://github.com/sdthaker/docusauce
1. Docusaurus GitHub Pages hosted Site: https://sdthaker.github.io/docusauce/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/sdthaker/diving-into-docusaurus-codebase-if1
1. Blog Post about Prototype Feature in your Project: https://dev.to/sdthaker/adding-new-feature-to-my-project-4dgc
1. GitHub Commit: [b96ef38](https://github.com/sdthaker/Node-TILify/commit/b96ef3891b8d356930259013007657b78075cc12)

***


### Maryam Najibi

1. Docusaurus GitHub Repo: https://github.com/mnajibi/Docusam
1. Docusaurus GitHub Pages hosted Site: https://mnajibi.github.io/Docusam/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/mnajibi/understanding-how-docusaurus-fixes-and-checks-your-links-a-simple-explanation-26d9
1. Blog Post about Prototype Feature in your Project: https://dev.to/mnajibi/introducing-link-management-inspired-by-docusaurus-4poa
1. GitHub Commit: [8dc6bcf](https://github.com/mnajibi/tml/commit/8dc6bcf4d1a93adcf4435a391c965ea12cb2d210)

***

### Hyunjeong Choi

1. Docusaurus GitHub Repo: https://github.com/avelynhc/docu-app
1. Docusaurus GitHub Pages hosted Site: https://avelynhc.github.io/docu-app/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/avelynhc/reading-docusaurus-code-ggm
1. Blog Post about Prototype Feature in your Project: https://dev.to/avelynhc/new-feature-full-file-conversion-support-for-md-files-using-showdown-3g25
1. GitHub Commit https://github.com/avelynhc/til_tracker/commit/ef61dda2ed7c3244da895d1628f9fabe17cf75b6

***

### Amnish Singh Arora
1. Docusaurus GitHub Repo: https://github.com/Amnish04/Docusaurus-Sample-Website
1. Docusaurus GitHub Pages hosted Site: https://amnish04.github.io/Docusaurus-Sample-Website/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/amnish04/docusaurus-rocks-30jk
1. Blog Post about Prototype Feature in your Project: https://dev.to/amnish04/docusaurus-takeaways-in-action-2m41
1. GitHub Commit: https://github.com/Amnish04/til-page-builder/commit/f07bffeec72c1db7220bf44a6e1f89485472a690
***

### Yumei Wang
1. Docusaurus GitHub Repo: https://github.com/WangGithub0/MyDocusaurusSample
1. Docusaurus GitHub Pages hosted Site:  https://wanggithub0.github.io/MyDocusaurusSample/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/wanggithub0/learn-about-docusaurus-2jdc
1. Blog Post about Prototype Feature in your Project: https://dev.to/wanggithub0/add-parsing-code-block-after-learning-docusaurus-5bhf
1. GitHub Commit https://github.com/WangGithub0/ConvertTxtToHtml/commit/3a75211db55b421240bc7df9e51524105d4ca20a
***

### Paul Kim

1. Docusaurus GitHub Repo: https://github.com/paulkim26/docusaurus-sample-repo
1. Docusaurus GitHub Pages hosted Site: https://paulkim26.github.io/docusaurus-sample-repo/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/paulkim26/performing-a-code-reading-of-docusaurus-o1j
1. Blog Post about Prototype Feature in your Project: https://dev.to/paulkim26/adding-a-search-feature-to-my-app-12g4
1. GitHub Commit https://github.com/paulkim26/til-to-html/commit/c4c8da5268380afd5133be2c6a392e35054abc79

***

### Katie Liu

1. Docusaurus GitHub Repo: https://github.com/kliu57/my-website/
1. Docusaurus GitHub Pages hosted Site: https://kliu57.github.io/my-website/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/katiel/exploring-the-code-behind-docusaurus-pbk
1. Blog Post about Prototype Feature in your Project: https://dev.to/katiel/go-go-web-new-front-matter-parsing-feature-2nf3
1. GitHub Commit https://github.com/kliu57/go-go-web/commit/7ffee0f0c989799b1722290a2554a44d761cfa63

***

### Yousef Majidi

1. [Docusaurus GitHub Repo](https://github.com/Yousef-Majidi/Docusaurus-Sample)
2. [Docusaurus GitHub Pages](https://yousef-majidi.github.io/Docusaurus-Sample/)
3. Will not submit
4. Will not submit
5. Will not submit

***

### Bhavikkumar Mistry

1. Docusaurus GitHub Repo: https://github.com/bhavik001/MyDocusaurus.git
1. Docusaurus GitHub Pages hosted Site: https://bhavik001.github.io/MyDocusaurus/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/bhmistry/exploring-docusaurus-seo-feature-implementation-4lg9
1. Blog Post about Prototype Feature in your Project: https://dev.to/bhmistry/enhancing-seo-in-txttohtml-57gp
1. GitHub Commit: https://github.com/bhavik001/TxtToHTML/commit/20e97d70eb1252d5f7f1602e212d808bcccd7fe3

***

### Marco Pasqua

1. Docusaurus GitHub Repo: https://github.com/Pasqua101/Docusaurus-Website
2. Docusaurus GitHub Pages hosted Site: https://pasqua101.github.io/Docusaurus-Website/
3. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/pasqua101/learning-about-docusaurus-2fmo
4. Blog Post about Prototype Feature in your Project: https://dev.to/pasqua101/adding-a-table-of-contents-feature-to-my-project-2973
5. GitHub Commit https://github.com/Pasqua101/txt-to-HTML-converter/commit/07718079a0daa49790d63aa9a79a739c74737a0c

***

### Sher Ali Khan

1. Docusaurus GitHub Rep: https://alikhan1998.github.io/my-website/
2. Docusaurus GitHub Pages hosted Site: https://github.com/alikhan1998/my-website/
3. Blog Post about Prototype Feature in your project: https://dev.to/alikhan1998/latest-addition-to-the-til-today-i-learned-tool-28f9
4. Issue Filed: https://github.com/alikhan1998/TIL-Markdown2/issues/5
5. GitHub Commit: https://github.com/alikhan1998/TIL-Markdown2/

***

### Pavel Belokon

1. Docusaurus GitHub Repo: https://github.com/pbelokon/docusaurus
1. Docusaurus GitHub Pages hosted Site: https://pbelokon.github.io/docusaurus/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/pbelokon/code-reading-docusaurus-2m8l
1. Blog Post about Prototype Feature in your Project: https://dev.to/pbelokon/new-feature-in-bukurain-1pc6
1. GitHub Commit: https://github.com/pbelokon/BukuRain/commit/62c95ead1c67d5399c522722f3d31b91da5d647f
***

### Mingming Ma

1. Docusaurus GitHub Repo: https://github.com/mingming-ma/docusaurus-sample
1. Docusaurus GitHub Pages hosted Site: https://mingming-ma.github.io/docusaurus-sample/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/mingming-ma/study-docusaurus-code-static-assets-1amg
1. Blog Post about Prototype Feature in your Project: https://dev.to/mingming-ma/attempting-to-add-static-assets-support-to-my-tool-txt2html-1b01
1. GitHub Commit: https://github.com/mingming-ma/txt2html/commit/b4ebaf96f7bb4457815333948b62e0a28d44403f
***

### Roy J. Wignarajah

1. Docusaurus GitHub Repo: https://github.com/rjwignar/docusaurus-test.github.io
1. Docusaurus GitHub Pages hosted Site: https://rjwignar.github.io/docusaurus-test.github.io/
1. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/rjwignar/code-reading-i7h
1. Blog Post about Prototype Feature in your Project: https://dev.to/rjwignar/are-you-stealing-from-other-projects-4f0n
1. GitHub Commit: https://github.com/rjwignar/ctil/commit/c597f05724b60731e129aead33f1c3017a99ec17
***

### Seog-Jun Hong

1. Docusaurus GitHub Repo: https://github.com/seog-jun/docusaurus
2. Docusaurus GitHub Pages hosted Site: https://seog-jun.github.io/docusaurus/
3. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/seogjun/code-reading-docusaurus-4h57
4. Blog Post about Prototype Feature in your Project: https://dev.to/seogjun/new-feature-syntax-highlighting-2539
5. GitHub Commit: https://github.com/seog-jun/til-tool/commit/1b29ffc81d6e86cdba8d7f7239a1bd69c8bc02d9
***

### Vishnu Das Puthukudi

1. Docusaurus GitHub Repo: https://github.com/Vishnudas2003/vishnudas2003-docusaurus-site
2. Docusaurus GitHub Pages hosted Site: https://vishnudas2003.github.io/vishnudas2003-docusaurus-site/
3. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/vishnudas2003/enlightening-syntax-highlighting-in-docusaurus-2cj7 
4. Blog Post about Prototype Feature in your Project: https://dev.to/vishnudas2003/syntax-highlighting-feature-in-text2page-project-3bd6
5. GitHub Commit: https://github.com/Vishnudas2003/Text2Page/commit/5cde1e3cd25f5e2d2686f5c69cef0bd9ce863f87
***

### Rachit Chawla

1. Docusaurus GitHub Repo: https://github.com/Rachit1313/docusaurus-website
2. Docusaurus GitHub Pages hosted Site: https://rachit1313.github.io/docusaurus-website/
3. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/rachit1313/an-in-depth-look-at-generating-a-sidebar-from-code-docusaurus-1iio
4. Blog Post about Prototype Feature in your Project: https://dev.to/rachit1313/introducing-search-highlighting-in-txttoweb-4bk
5. GitHub Commit: https://github.com/Rachit1313/txtToWeb/commit/46be0386e1c590a5d2fc41af66cd1e212e3397b4
***

### Shaily Shah

1. Docusaurus GitHub Repo: https://github.com/sshah135/my-docusaurus-site
2. Docusaurus GitHub Pages hosted Site: https://sshah135.github.io/my-docusaurus-site/
3. Blog Post about Code Reading Analysis of Docusaurus Feature: 
4. Blog Post about Prototype Feature in your Project: https://dev.to/sshah135/implementing-features-like-docusaurus-42c5
5. GitHub Commit: https://github.com/sshah135/Converter-txtToHtml/commit/b8b08004059815f533d44c0eb121e4dca05251f9
***

### Omar Hussein

1. Docusaurus GitHub Repo: https://github.com/omalk98/docusaurus-demo
2. Docusaurus GitHub Pages hosted Site: https://omalk98.github.io/docusaurus-demo/
3. Blog Post about Code Reading Analysis of Docusaurus Feature: https://dev.to/omalk98/docusaurus-understanding-the-sitemap-feature-2ige
4. Blog Post about Prototype Feature in your Project: https://dev.to/omalk98/docusaurus-copying-the-sitemap-feature-2hpg
5. GitHub Commit: https://github.com/omalk98/TILvert/commit/b555162544384941fc3d0fcb2b2473a11be7e181
***
