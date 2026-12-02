+++
draft = true
title = 'My paltry GitHub'

[params]
id = 'tag:max@maxkapur.com,2026-05-27:posts/2026-12-09-paltry-github'
+++

Sometimes I look at my [GitHub profile](https://github.com/maxkapur) and think,
is that really it? I don't have anything up there that I'd consider a big
project. By commit history and size, this blog is easily #1. Lots of folks use
GitHub to develop multi-component, full-stack apps, and it strikes me that this
is just not my use case for platform—and not the kind of work I do in my free
time.

I have decided to be OK with that.

At work, I sometimes contribute to big, interconnected systems. That's because
it's our job.

The code I write for fun, on GitHub, isn't nearly as complete as my professional
work, and it isn't trying to be. If I'm throwing something on GitHub, it's
because I'm playing with an idea or practicing a new skill, and that means I
avoid or [randomize
away](https://github.com/maxkapur/AreYouTheOne.jl/blob/b9f9c85bbe8949007706cfe1fd4a899f76afa151/src/AreYouTheOne.jl#L45)
the hard parts that don't relate directly to that idea.

At work, by contrast, 
I wouldn't just write a [linear programming
algorithm](https://github.com/maxkapur/portfolio_rebalancing) and hand it over.
I would also figure out the data ingest, build a visualization, and set up automation. Partly that's driven by necessity (clients want an end-to-end solution), and partly that's because work gives me two great luxuries—colleagues and time—that permit a bigger scope. When I'm on company time, I also am more willing to lean on LLM assistance, especially for things like "parse this CSV"
where I can picture the end result in my head.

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
