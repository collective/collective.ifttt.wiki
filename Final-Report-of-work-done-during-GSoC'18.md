I spent this summer developing [collective.ifttt](https://github.com/collective/collective.ifttt) add-on For Plone Organisation, under Google Summer of Code 2018 programme.
Below is the summary of the project and the work done.

# About collective.ifttt

### Abstract
[IFTTT.com](http://ifttt.com) lets you specify a trigger. And if once triggered, a specific action would then take place. A trigger can be of type - checks or conditions, for example:
 - Condition: A news item got published on Plone site
 - Action:  send email to all subscribers or post it to Slack or make a tweet about it

**collective.ifttt** is a Plone add-on which enables any Plone site to play in the IFTTT (pronounced /ɪft/) ecosystem by allowing you to create IFTTT applets at [ifttt.com](http://ifttt.com/).

Below are a few examples of using IFTTT with Plone sites:
 - If a news item is published, then tweet about it or post it on Facebook.
 - If an event is published, then add it to my calendar.
 - If new users sign up for an event, then add them to a Slack channel.
 - If content changes, then record who edited it in a Google spreadsheet.


### Motivation

At present, Plone has content rules to accomplish such use-cases but with additionally written scripts, that is they are not easily extensible in terms of the conditions they check for and the actions they can take. So the underlying concept is to build a generalized mechanism which lets people integrate Plone with plugins/platforms outside of Plone environment with a little programming and easy UX.

Integrating it with IFTTT.com in this project is used as an illustration which can be further used to integrate with other generic webhooks as well such as [Zapier](https://zapier.com/).

# Code Overview

### Pull requests

There were total 30 closed Pull requests to accomplish this work. Below is the list of all PRs along with their related description.

 - [Story 14 delete existing](https://github.com/collective/collective.ifttt/pull/63) - This contains documentation and tests for #49 
This PR also contains documentation update w.r.t #48 
 - [PR]() - desc

### Open Issues and Missing Work

### Documentation

### Tests

# Miscellaneous

### Challenges Faced

### Learnings and Discussions within Plone Environment

This idea was first proposed by T. Kim Nguyen on [community forum](https://community.plone.org/t/gsoc-2018-ideas-ifttt-plugin/5299).

### Organizational Details

*** 

## Acknowledgement
At last, I would like to thank my mentors Sally Kleinfeldt, Asko Soukka, T. Kim Nguyen and Nejc; plone GSoC admin Cris Ewing and the plone community for guiding me through the project helping me rectify my mistakes and most importantly maintaining a friendly and positive atmosphere within the community.

## What Now?
I plan to contribute to Plone in my free time even after GSoC. Plone is already considered as one of the best CMS. If more time and work is put into its development, it can achieve much greater heights.