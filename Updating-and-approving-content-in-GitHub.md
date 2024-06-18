## Table of Contents

***

[What to know about updating plain text content](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#what-to-know-about-updating-plain-text-content)

[Finding content](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#finding-content)
- [The cheat](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#the-cheat-)
- [Content structure](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#content-structure)
- [The `src` folder](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#the-src-folder)
- [The `content` folder](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#the-content-folder)

[The anatomy of a content file](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub-%E2%80%90-IN-PROGRESS#the-anatomy-of-a-content-file)
- [Front matter](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#front-matter)
- [Updating page copy](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#updating-page-copy)
- [Updating images](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#adding-and-updating-images)
- [Updating documents](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#adding-and-updating-documents)


[A step-by-step guide to updating and approving content](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#a-step-by-step-guide-to-updating-and-approving-content)
- [Summary](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#summary)
- [Making a change, getting it approved, and merging it to production](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#making-a-change-getting-it-approved-and-merging-it-to-production)
- [Recorded training](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#recorded-training)



[Conclusion](https://github.com/GSA/oasis-plus/wiki/Updating-and-approving-content-in-GitHub#conclusion)


## What to know about updating plain text content
Unlike many websites, this site doesn't have a conventional content management system; instead, it's built with a [static-site generator](https://en.wikipedia.org/wiki/Static_site_generator). There are advantages and disadvantages to this approach. On the one hand, static-site generation is simpler and more secure, with fewer moving parts (for one, it doesn't have a database). It's rather difficult to break anything on the website itself; the workflow via GitHub is set up to allow you to make changes without unintentionally breaking something on the production website. On the other hand, content is in plain-text files (usually in [markdown](https://en.wikipedia.org/wiki/Markdown) format), and can be difficult to find if you're not used to this type of codebase. 

## Finding content
It's important to know where content lives in the file system, but if you just need to make a quick page edit, there's a cheat! Note: you should always create a [`branch`](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches) to capture your changes before making an update. Do not push directly to [`staging`](https://docs.github.com/en/get-started/learning-about-github/github-glossary#staging-instance). Creating a branch allows changes to go through the proper review processes and ensures your site remains functional.

### The cheat 😏
Let's say you want to make a change on an existing page, for example _About OASIS+_. You can select a line of text from that page (try to use text unique to that page).

![A screenshot of GSA OASIS+ page, with the text About OASIS+ and the highlighted line This suite of contracts](https://github.com/GSA/oasis-plus/assets/147205892/b79f96c5-251a-4d45-bba8-70383437ba8c)

In this example, I copied the text `This suite of contracts combines'. I can then use the GitHub search with that text (wrapped in quotes) to find the file that contains it.

> ❗ When you search, make sure to wrap the text in quotes and select `Search in this repository`.


![Screenshot with the words This suite of contracts in quotes in the search field](https://github.com/GSA/oasis-plus/assets/147205892/a9b39d46-5ea3-46c2-b7e2-6cf959f04534)

If you selected `Search in this repository`, you should get a result with the content file you're looking for, which you can then click on to go directly to that content file.


![Screenshot with search results for the words searched](https://github.com/GSA/oasis-plus/assets/147205892/ae0f1f3a-7fe7-4f05-9d3d-708aed3c3486)

So you have that option! But if you need to make more significant changes, you'll want to know how the content is organized and structured.

### Content structure
When you go to the main [GitHub repository](https://github.com/GSA/oasis-plus), you'll see a series of files and directories (folders).

Most of these files and folders are used for the code and configuration of the website, but one folder houses just about everything you'll need to edit and add content on the website.

### The `src` folder
The `src` folder contains all of the content on the site (with the exception of `public`, which we'll come back to later).

When you select the `src` folder, you'll see yet more folders! One of those folders is the helpfully titled `content` folder. You can probably guess where this is going!

![Files and folders in a GitHub repository, with the src directory highlighted](https://github.com/GSA/oasis-plus/assets/147205892/db674cb4-a292-4747-9d79-3982a10bdae9)

![Files and folders in a GitHub repository, with assets, components, config, content, data, layouts, pages, and plugins directories, with the content directory highlighted](https://github.com/GSA/oasis-plus/assets/147205892/8e6ca663-cab8-4d75-90ba-27d9bbe1878b)

### The `content` folder
Almost everything you need to edit is in this folder, and almost everything is in markdown format.

> ❗️You'll notice two types of markdown files in the content subdirectories: `.md` and `.mdx`. These are _both_ markdown file formats, and are identical in most ways. The only difference is that `.mdx` can use [astro components](https://docs.astro.build/en/core-concepts/astro-components/) _in the markdown_. If a content file is in `.mdx` format, it probably uses a component. We'll cover components later on.

As of the time of writing, the `content` directory has eight subfolders:

📁 `content`
- 📁 `about`
- 📁 `buyers-guide`
- 📁 `contact`
- 📁 `data`
- 📁 `events-training`
- 📁 `nav`
- 📁 `resources`
- 📁 `sellers-guide`

This content structure mostly resembles the navigation structure presented to users on the website. Consequently, if you open the `about` folder, you'll see the content files in that section of the website.

📁 `content`
- 📁 `about`
  - 📄 `domains-labor-categories`
  - 📄 `contract-families.mdx`
  - 📄 `index.md`
  - 📄 `oasis-plus-comparison.mdx`

So if you want to edit a line of text on the How OASIS+ compares to OASIS Legacy page, you found the right place! Click on the filename (oasis-plus-comparison.mdx) to get to the page content!

> ❗ Any file called `index.md` is ✨special✨. Basically a file with the name `index` is the _landing page_ for that section. So in the `about` section, the page will be at `gsa.gov/oasis-plus/about`, while How OASIS+ compares to OASIS will be at `gsa.gov/oasis-plus/about/oasis-plus-comparison`.

### The other folders...
You may have noticed there are more folders here than sections of the website. That's because some folders have content that supports other content e.g.,`nav` contains a file that drives the website's navigation.

> ❗ We won't cover this here in detail, but markdown files aren't sufficient by themselves to create pages on the website. The markdown files need an astro `page` to go into. The [`pages` folder](https://github.com/GSA/oasis-plus/tree/staging/src/pages) is located in the `src` directory, and each `page` basically pulls in the markdown content and presents it as a webpage. You'll only need to worry about `pages` if you create an entirely new section of the website. If you create a new page in an existing section (e.g. `about`), the markdown page will automatically become a page on the site. Note: New pages are more complicated than markdown files. We advise consulting an engineer if you want to build a new page.

## The anatomy of a content file

As mentioned, most of the content on the site is in markdown format. Markdown is a simplified version of HTML. If you need a markdown refresher, you can always check out the [GitHub markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)!

Markdown files are pretty straight-forward, but because some pages are built differently than others, the format might change slightly from file to file.

### Front matter
Markdown files begin with "front matter". Front matter is essentially content metadata. It can also contain elements that might need specific styling or formatting, or content that is used in other places (such as the `meta` description, which is used by search engines).

Front matter looks like this:

```
---
title: How OASIS+ compares to OASIS legacy
description: "OASIS+ builds on the success of OASIS, while expanding and streamlining its features. Learn more about how OASIS+ compares to its predecessor."
order: 4
  
---
```
This format is called [YAML](https://en.wikipedia.org/wiki/YAML), and you'll see it elsewhere in the codebase. It uses `key:value` pairs to define variables that can be used in various ways.

Here's what they do:

| Key     | Description |
| ----------- | ----------- |
| `title`         | used to create the `heading 1` on the webpage (and the `title` tag in the page's metadata)     |
| `description`   | used to populate the page's `meta` tag for search engine optimization      |
| `order`         | controls the order of the page in the side navigation     |


> ❗ Technically, you _can_ publish a page without front matter, but it would be a mess. Without a title, it won't show up in navigation, and it won't have an page title (`h1`), which will result in accessibility errors. If you want to publish a new page, it needs to have front matter for the site to work properly!

All current pages have the front matter described above. In the future, you may have pages with different types of front matter.

### Updating page copy 

You can update page copy by editing the markdown in the file. Here's an example of what a page looks like on the front and back end. 

<img width="1286" alt="View of the Buyers' Guide page landing page focused on the Alerts section" src="https://github.com/GSA/oasis-plus/assets/147205892/3b629147-7ab2-41a8-8a74-f2a7b490c55f">

<img width="1185" alt="View of the Buyers' Guide landing page code in GitHub, focused on the Alerts section" src="https://github.com/GSA/oasis-plus/assets/147205892/55a68d39-6f51-4fa4-8787-c8bccead2256">



**Content management outliers** 

There are a few areas where updating content means an additional or different step beyond just updating text in markdown. We've highlighted these areas below.

**Homepage, Contact, and Events & training** 

The Homepage, Contact, and Events & training files are located in the src > pages folder (not in the content sub-folder) like other pages. The file names are contact.astro, events-training.astro, and index.astro.

<img width="1186" alt="View of the GitHub folder structure" src="https://github.com/GSA/oasis-plus/assets/147205892/16085a49-4a5b-41cd-96a2-318187db23e4">

**Research contract features — in-page navigation** 

The Research contract features page has in-page navigation. Adding text with an h2 treatment ("##" in markdown) means that text is automatically added as an item in the navigation.  

**Front end view of in-page navigation**

<img width="1279" alt="View of the Research the OASIS+ contract features page" src="https://github.com/GSA/oasis-plus/assets/147205892/e6feebae-814d-4e50-bba7-30ee9ad52353">


**Back end view of in-page navigation**

<img width="1163" alt="View of the Research the OASIS+ contract features page lines of code on the edit screen in GitHub. " src="https://github.com/GSA/oasis-plus/assets/147205892/87f0cb63-34c0-4c1a-840b-4c021daf6b8b">

**NAICS codes by domain**

On the [NAICS codes by domain](https://www.gsa.gov/oasis-plus/about/domains-labor-categories/naics-codes/) page, there is a table displaying the NAICS codes by domain. Those are pulled dynamically from a file called > naics_codes_by_domain.yaml. If you want to update the table, you must update it through that file. 

**Front end view of NAICS codes table**

<img width="1155" alt="View of the OASIS+ NAICS Codes webpage" src="https://github.com/GSA/oasis-plus/assets/147205892/468280e7-6b16-4e54-9b9a-041f3fd3c326">

**Back end view of NAICS codes table - naics_codes_by_domain.yaml**

<img width="1191" alt="View of the NAICS Codes code in GitHub" src="https://github.com/GSA/oasis-plus/assets/147205892/5241a2ba-47c3-4440-882a-54e0bb1bc2f5">


### Adding and updating images

Most of the images you add will be placed in the `public` folder. That folder is at the `root` level, which just means you don't need to open another folder to get to it. If you want to add or change an image on the site, this will (almost always) be your go-to place. 

Under `public`, you'll find a folder called `images`. 

- 📁 `public`
  - 📁 `images`

> ❗ The 📁 `public` folder is basically a "pass-through", which just means there's no special processing that needs to happen to the contents. For example, content in markdown format in the `src` folder needs to be processed and turned into HTML (among other things) before it can be a viable webpage, but images and files in the `public` folder don't need any special processing to work in the browser.

Once you add an image to the `images` folder, look at the existing code to figure out how to place that image in the relevant page. Depending on the page, it will look something like:

**HTML page**
`<img src="/images/buyers/acq-planning-image.svg" alt="Two people examining a diagram." />`

![Two people examining a diagram.](https://github.com/GSA/oasis-plus/assets/147205892/731c654b-e057-4f07-8ef6-84b36b858f4c)

or

**Markdown page**

`<ContentListItem header="Market research (content coming soon)" img_src="images/buyers/market-research-image.svg" img_alt="Person drawing a chart showing data.">`

![Person drawing a chart showing data.](https://github.com/GSA/oasis-plus/assets/147205892/ded0c82c-b255-4252-854e-c7c350394925)

Some images require processing, either because they're part of a component or for other programmatic reasons. Those images need to be imported into the page or component, and the syntax for that looks like this:

`import gsa_logo from '@assets/images/gsa-logo.svg'`

Because those images need to be processed, imported, or otherwise programmatically influenced, they are stored in a different location:

- 📁 `src`
  - 📁 `assets`
    - 📁 `images`

You probably won't need to add many photos in this location (and they'll be more complicated to use if you do), but you might need to replace an image in this location. So there it is!

### Adding and updating documents

Right now, there are no documents hosted on the OASIS+ website. If you did, the organization would likely follow some version of this structure:

- 📁 `public`
  - 📁 `files`
    - 📁 `[name of document grouping]`

If you were to link to a document in the markdown, it would follow this format:

`[Name of document [PDF, 2 pages]](/files/name of document grouping/name of document.pdf)`

Try to keep your files and folders organized! It will help you find, update, and remove files down the road!

> ❗ Try to use a consistent format for file names. Starting with a year, for example, helps organize the files in the repository, making them easier to find and more intuitive for users. Avoid spaces in your file names, and try to only keep the most recent and relevant version of the document (replace and old version with a new version instead of keeping both, if you can). Come up with a simple naming format for the team that works for you and for users, or adopt the filename format we've used so far.

## A step-by-step guide to updating and approving content

### Summary 

1. Create a branch to capture your changes.
2. Find the content you need to update in the code repository.
3. Make your copy, image, or document changes. For more complex updates, reach out to the engineering team. 
4. Commit your changes to a staging branch preview, create a pull request to merge your branch changes to the staging branch, then and assign a reviewer to review your changes,
5. If everything looks good, the reviewer will approve your changes and merge them to staging. 
6. Create a pull request to merge your branch into main (the production website) and assign a reviewer. Create a pull request to merge staging into main (the production website) and assign a reviewer. Ensure final QA is completed on staging before merging to production. All changes require a product owner's approval before merging to production.
7. If everything looks good, the reviewer will approve your changes and merge them to production.
5. Changes will appear on the public-facing website.

### Making a change, getting it approved, and merging it to production

We're going to make a real change: some requested updates to the Announcements and upcoming dates area on the Buyers' Guide landing page, Sellers' Guide landing page, and homepage. In this scenario, we'll walk through how to make a single change as well as multiple changes. You should always commit your changes to a branch, never directly to staging. This allows changes to go through the proper review processes and ensures your site remains functional.

![A screenshot of the OASIS+ Buyers' Guide landing page.](https://github.com/GSA/oasis-plus/assets/147205892/c5a65af2-b70f-422f-a6f9-af96d42fae36)


### Make the change (author)

**1. Create a feature branch in staging for your changes.** Name it something that will let everyone know what updates it contains, such as [yourname]-[briefdescriptionofupdates]. If your change is related to an issue on the GitHub board, add the number of that issue to the branch. You don't have to make an issue in the GitHub board for every code change, but we recommend it if it's something that's going to require back and forth discussion, so you can have an archive of your conversation.

![The branch list view in he GitHub interface](https://github.com/GSA/oasis-plus/assets/147205892/962fa480-aaab-4baa-b9c9-35f26291364e)

**2. Access the file you need to update.** In this case, it is src > content > buyers-guide > index.mdx. 

![Files and folders in a GitHub repository](https://github.com/GSA/oasis-plus/assets/147205892/f20663b4-238a-48f8-8f16-932ddec32751)

![Files and folders in a GitHub repository, with the buyers' guide folder highlighted](https://github.com/GSA/oasis-plus/assets/147205892/cb4eb7d5-3e63-4269-be64-df140b8dcd13)

![Files and folders in a GitHub repository, with the index file highlighted](https://github.com/GSA/oasis-plus/assets/147205892/b86ff04d-6075-4540-8419-b896b711914d)

**3. Make your updates and commit them to your branch.**


![The  buyers' guide code in the GitHub view interface, with the edit symbol highlighted](https://github.com/GSA/oasis-plus/assets/147205892/3202a85e-bf73-4e15-aef7-281fca52f163)

* Make your copy edits. In this case, we're changing:

         - Awards issued: OASIS+ contracts are planned to be released on a rolling basis throughout Q3 and Q4 FY 2024. Until we award contracts, it is not possible to buy services.
         - Notice to proceed (ability to buy services): Estimated Q3 FY24.
         - Solicitations open for on-ramping: FY25. They will be continuously open from that point forward. 

to

         - Estimated awards: Throughout Q3 and Q4 FY 2024
         - Notice to Proceed (ability to buy services): Estimated Q3 and Q4 FY 2024
         - Solicitations re-open for on-ramping: FY 2025


* Commit your changes. After you make a change, you should see the "Commit changes" button become active. By committing your changes, you're recording them to a file so they can be merged into staging. 

![The buyers' guide landing page code in the GitHub edit interface](https://github.com/GSA/oasis-plus/assets/147205892/89c48cd7-b11e-411d-9337-4cf0a56a4971)

* When the Commit changes modal appears, the branch you're working in should be pre-selected. Update the Commit message to indicate what you've changed; again, this is for you or anyone else looking at the change to know what was changed right away. If your change requires more details, fill out the Extended description area (you generally do not need to fill this out for simple content changes). 

![The Commit changes modal in the GitHub edit interface](https://github.com/GSA/oasis-plus/assets/147205892/e6b0ac4d-b434-44bb-a0e4-ebcd3f0146e1)

**4. Create your pull request.** A pull request is a proposal to merge a set of changes from one branch into another; you're asking someone to review your changes and make them part of the staging branch. Before you click the pull request button:

* Note that you can scroll down to see exactly what you changed

![View of code changes in GitHub](https://github.com/GSA/oasis-plus/assets/147205892/7b15d043-5ee9-414f-b07a-6a2085cca933)

* Add a description making it clear why you changed something
* Assign reviewers; this is who will look at your changes and approve them

![A detailed view of the pull request screen in GitHub](https://github.com/GSA/oasis-plus/assets/147205892/8b4b7986-2735-4e12-8f73-1014fec1cdda)

* When you've done all that, click Create pull request and wait for the checks to complete. When pages/build is complete, you can click the Details link and confirm your changes went through; you will have to navigate to the page you changed. 

![A list view of the pull request screen in GitHub](https://github.com/GSA/oasis-plus/assets/147205892/9d13bb9c-9939-4703-ad7f-aee4c9b7b171)


![A detailed view of the pull request review screen in GitHub](https://github.com/GSA/oasis-plus/assets/147205892/b24ee537-9f07-4a33-910e-0ae7822a70e1)


> ❗ These tests can fail. If you see an x, reach out to the Service Delivery team and we'll help you troubleshoot the issue.


### Approve the change (reviewer)

The reviewer must be different than the person who makes the change.  

**1. Access the review screen.** You can get there by clicking the link you receive in your email or find it in the Pull request tab. 

![View of the email notifying the approver that there is a pull request waiting for their approval.](https://github.com/GSA/oasis-plus/assets/147205892/dfa2034f-f894-4490-bfc1-e8f585f3dd3e)


**2. Review the changes to ensure they are correct.**

![View of the pull request review screen in GitHub focusing on the code comparison.](https://github.com/GSA/oasis-plus/assets/147205892/ab7fdc38-1417-4e64-ace7-4b4acb635252)

**3. Approve the changes.** Leave a comment indicating the changes are correct — this can be as simple as a thumbs-up or "approved" — then approve the changes. 

![View of the pull request review screen in GitHub focusing on the review text box.](https://github.com/GSA/oasis-plus/assets/147205892/4533575d-0664-4feb-9d77-c81dfa429b4f)

**4. Merge the changes to staging.** Delete the branch, since we don't need it anymore.

<img width="785" alt="View of the merge pull request screen in GitHub." src="https://github.com/GSA/oasis-plus/assets/147205892/80d7263c-8a2a-434e-8e20-2ddbb921f224">

<img width="781" alt="View of the merge pull request screen in GitHub, focusing on the pull request success message." src="https://github.com/GSA/oasis-plus/assets/147205892/34a57b56-b389-4c38-8d00-a5c8f94804e2">

### Making multiple changes 

You do not need to create a new branch for every change. If you have multiple changes, especially if they are small or uncomplicated, it is more efficient to commit them to a single branch. 

* When you create a new branch for multiple updates, name it so that it encompasses all the changes you are making. This can be a very high-level or simple description; you can go into more description in the pull request.

![View of the create branch modal in GitHub.](https://github.com/GSA/oasis-plus/assets/147205892/bc19b19c-9b00-4e1b-8f0d-c22f4b85f002)

* The content updating process is the same as it is for a single change. When you are done committing a change to one page, go back into your branch on the Code page, make a change on another page, and commit it to the same branch. Then, follow the process above for merging your branch to staging. 

![View of the Commit changes modal in GitHub.](https://github.com/GSA/oasis-plus/assets/147205892/9ba409fa-b3fb-4e99-8b57-cd9ccfcf1e38)

### Merging to production (author, reviewer)

Now that the change has been made, it's time for the author to merge the branch from staging to production; they will do this by creating a new pull request, which the reviewer will then approve.

**[Author]**

**1. Create a new pull request.** Navigate to the Pull requests tab and click New pull request. 

![View of the Pull requests screen in GitHub.](https://github.com/GSA/oasis-plus/assets/147205892/84f8e4ba-6e4a-45e2-b1bc-047dbbecda13)

**2. Ensure you're pushing from staging to main.** On the Compare changes screen, ensure that base is set to main and compare is set to staging. Click Create pull request.

![View of the Compare changes screen in GitHub.](https://github.com/GSA/oasis-plus/assets/147205892/e529a3f7-6a17-4cc0-9c08-3d7de7813c78)

**3. Name describe, and assign a reviewer for your pull request.** it can be as simple as "Merging from staging to main", since you've already indicated in your staging pull request what your changes are about. Provide a description — we recommend the following format:

 Production release - [today's date and time]
 - [brief description of changes]

Assign a reviewer; this person must approve it before it will be merged into main. Click Create pull request.

![View of the Open a pull request screen in GitHub.](https://github.com/GSA/oasis-plus/assets/147205892/58a03378-507a-4817-9291-e9df721d196c)

**[Reviewer]**

**3. Navigate to the approval page.**

![View of the branch approval page in GitHub indicating a review is required.](https://github.com/GSA/oasis-plus/assets/147205892/ad8164d6-9e0c-4891-b64f-6b98883e7bdb)


**4. Review what has changed, indicate approval, and submit your review.**

![View of the branch approval page in GitHub showing the review changes modal.](https://github.com/GSA/oasis-plus/assets/147205892/7764a00c-7782-4820-9d88-18a6c893980f)

## Recorded training:
* [OASIS+ Content Management Training (GitHub) - Part 1](https://drive.google.com/file/d/1_mJIOPDIAokh6DCxR0n4tnMEKhg62jnw/view?usp=sharing)
* [OASIS+ Content Management Training (GitHub) - Part 2](https://drive.google.com/file/d/1yooxSD-Hkdpm9whofz0xq7OaK52uXZyh/view?usp=sharing)


## Conclusion

You're doing a great job! Congratulations for making it this far! 🎉 🍾 

We understand that there's _a lot_ going on here, but it's not as complicated as it might seem. As mentioned, this codebase is actually _less_ complex than what many teams are used to working with, but you're exposed to more of the underlying code than when using a conventional content management system. Again: it's rather difficult to break anything on the website itself! The workflow via GitHub is set up to allow you to make changes without unintentionally breaking something on the production website. 

One of the benefits of working this close to the code is that you're encouraged to think about your content structure, organization, metadata, and other aspects of your content that are often overlooked when working with a WYSIWYG ("What you see is what you get") editor in a content management system. Working with your content in markdown encourages editors to think about heading structure, descriptive link text, `alt` text, and other important considerations for accessibility, among other things.

Because GitHub keeps a record of every change to the website, you don't need to worry as much about keeping track of the changes you made (for the purposes of FOIA, etc.). GitHub will track all of your changes, making it relatively easy to revert back to a previous version. Your repository is open to the public, so interested people can track the changes you're making, and even add issues or pull requests to help improve the website! And because most of your content is in markdown now, you can more easily migrate it to a different codebase in the future, if you choose to.

Well done on building a more accessible, streamlined, and user-friendly website! 👏 And remember, the GSA Service Delivery team is here to help you if you ever get stuck!

**Additional resources**

* [Markdown Cheatsheet (GitHub)](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet)
* [Pull requests (GitHub)](https://docs.github.com/en/pull-requests)

_Adapted from "[Finding, editing, and adding content](https://github.com/GSA/smartpay-website/wiki/Finding,-editing,-and-adding-content)"._