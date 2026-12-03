+++
draft = true
title = 'My paltry GitHub'

[params]
id = 'tag:max@maxkapur.com,2026-05-27:posts/2026-12-09-paltry-github'
+++

Sometimes I look at my [GitHub profile](https://github.com/maxkapur) and think:
There should be more than this. Nothing I've uploaded there is what I would
consider a major. By time and commit count, this blog is  #1, but it's mostly
text, not code.

Part of me wishes that the stuff on my GitHub looked more like the code I write
at work: medium-to-large, interdisciplinary codebases with releases and bug
tracking and CI/CD beyond `ruff format --check`.

But I have decided to stop caring about this.

My approach to hobby coding is different, on purpose, from my approach to coding
professionally. If I'm throwing something on GitHub, it's because I'm playing
with an idea or practicing a new skill, and that means I avoid or [randomize
away](https://github.com/maxkapur/AreYouTheOne.jl/blob/b9f9c85bbe8949007706cfe1fd4a899f76afa151/src/AreYouTheOne.jl#L45)
the hard parts that don't relate directly to that idea.

At work, by contrast, I'm trying to maximize shareholder value.™ I wouldn't just
write a [linear programming
algorithm](https://github.com/maxkapur/portfolio_rebalancing) and hand it over.
I would also figure out the data ingest, build a visualization, set up some kind
of automation. Partly that's driven by the market: The customer wants and
deserves an end-to-end solution. Even more importantly, work gives me two great
luxuries—colleagues and time—that afford a wider project scope. When I'm on
company time, I also am more willing to lean on LLM assistance, especially for
things like "parse this CSV" where I can picture the end result in my head.

Perhaps my favorite piece of code that's appeared on my GitHub is the
`migrate.py` script I wrote to transition this site from Jekyll to Hugo. That
script is the opposite of production: It has zero reusability value for anyone
other than me, and it isn't even part of the site repo
[anymore](https://github.com/maxkapur/maxkapur.github.io/commit/400ae2271684ff9df29ad0109f4b8614641b51d1).
It did its job; migration over! But it was tidy, functional code that handled a
bunch of edge cases and deepened my understanding of such topics as:

- The Hugo and Jekyll data models
- What's in a URL?
- Regex folly

So, I am OK with having a GitHub that's less than abundant, with a lot of loose
ends hanging around (and even more in private repos).
