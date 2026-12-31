---
title: "My projects page asks GitHub for its dates"
description: "How I got a static site to keep its project dates current, without any JavaScript."
date: 2026-12-31
tags: [hugo, github, web]
draft: true
---

My projects tab used to be a bulleted list in a single Markdown file, with no dates at all:

![The projects tab before](projects-before.png)
{alt="A bulleted list of seven projects and one open source contribution, each with a linked name and a short description"}

My posts tab had a date on the left, a title on the right, and the newest at the top:

![The posts tab](posts.png)
{alt="A list of three posts, each with a date on the left and a linked title on the right"}

I wanted the first to look like the second. This is how it looks now:

![The projects tab now](projects-after.png)
{alt="The same projects as a list, each with a start and end date on the left, then a linked name and a short description on one line"}

This was supposed to be a quick styling job, but I ended up getting into the weeds with the dates.

(Built using Claude Opus 5.6)

## Projects as posts

A post on this site is a file with a title and a date at the top, and Hugo builds the list out of those files. Wanting my projects to look the same, I naturally made projects work the same way, using one small file each:

```yaml
---
title: "stupid-inference-router"
description: "Shares one GPU between several LLMs"
date: 2026-08-13
link: https://github.com/ida314/stupid-inference-router
---
```

The list template is a copy of the one for posts with two additions: an end date, and a description next to the name. If a project has a `link`, its name goes to GitHub. If it doesn't, it can have a page of its own here.

## Where the end date comes from

A post has one date, but a project has a start and an end. The start date is the first commit, so that never changes and I just type it in once. The end is the latest commit, which changes every time I work on something. I didn't want to keep those updated by hand.

I realized that GitHub already knew the answer, and one request gets it:

```text
GET https://api.github.com/repos/ida314/mark/commits?per_page=1
```

The question now became when to ask. Asking from the visitor's browser would mean adding a script to a site that has no scripts, and every visitor would have to wait on GitHub's API. Instead, I built it so Hugo asks while it builds the site. The core of it is two lines in a template:

```go-html-template
{{ with try (resources.GetRemote $url (dict "headers" $headers)) }}
  {{ $date = time (index (.Value | transform.Unmarshal) 0).commit.author.date }}
```

The real version also handles errors. By the time anyone opens the page, the date is just text in the HTML.

## Polling once a day

There was one catch though. The site only builds when I push to the blog, so if I commit to another project, the blog doesn't update. The solution I landed on was to schedule the GitHub Actions workflow to deploy on a timer:

```yaml
on:
  push:
    branches:
      - main
  schedule:
    - cron: "17 9 * * *"
```

This is essentially polling, just really slowly. With this in place, a date can be about a day out of date, which is fine for my projects page. I could have had each repo notify the blog on every push, but then I'd have seven more workflows to look after and maintain.

And the cost of this polling is small. The build went from under 0.1 seconds to about 1.5, and it makes seven requests. GitHub allows 60 an hour without a token, but Actions runners share IP addresses with other people's jobs, so the workflow passes its built-in token to get a higher limit.

## Failing on purpose

If GitHub doesn't answer, the build fails. That sounds bad, but on my static site the build failing just means that my old version stays up. I would rather have yesterday's page than one with dates missing.

I used the same idea for the layout. I want every project to fit on one line, and I wanted to enforce it in code. So each build counts the characters and stops if there are too many:

```text
ERROR projects/own.md: the title and description total 70 characters, and the limit is 60
```

The old version of this length rule was a comment in the Markdown file asking to keep it short. On phones one line can't fit anyway, so on phones the dates, name and description stack.

## A bug

When I first built the new page, it succeeded, with no errors or warnings, but it showed the wrong thing. It had one date per project, no descriptions, and no headings. It was the posts template.

The theme for posts, and now projects, only shows a title and date on pages whose type is `blog`, so I had set that type for the whole projects folder, the same way the posts folder does it. But what I failed to realize was that the setting also applied to the list page itself, and a page of type `blog` doesn't look for its template under `projects`. It quietly fell back to the default list. What I did to fix it was to apply it to the entries only:

```yaml
cascade:
  target:
    kind: page
  type: blog
```

Something I took away from this small bug was to remember that a build that passes only tells you that something was built, and to make sure it built correctly, you need to check the thing that was built, in this case the rendered webpage.

## Conclusion

I wanted to make my projects tab look consistent with my posts tab, but in the process realized how I didn't want the dates of the projects to grow stale, so I needed to build in polling to GitHub. So every time the site builds, it polls GitHub for the latest commit of each of my projects and uses that as the end date. This worked, but it only runs when the site builds, not when I make a commit on my projects. So, I set up a GitHub Action that builds the site once a day, refreshing the end dates of my projects to their latest dates. I then touched on a bug I encountered with a silent fallback to the default list template, and I fixed it by applying the blog type to the entries only.

