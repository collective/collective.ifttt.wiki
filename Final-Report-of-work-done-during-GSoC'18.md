I spent this summer developing [collective.ifttt](https://github.com/collective/collective.ifttt) add-on For Plone Organisation, under Google Summer of Code 2018 programme.
Below is the summary of the project and the work done.

This project has been voted the [#1 Plone add-on](https://community.plone.org/t/plone-and-ifttt-com-if-this-then-that/) of 2018 at the Tokyo conference!

# Get Code

[Link](https://pypi.org/project/collective.ifttt/) to Pypi project. We have released V1.0 of the add-on this summer.

[Link](https://github.com/collective/collective.ifttt/pulls?q=is%3Apr+author%3AShriyanshagro+is%3Aclosed+sort%3Acreated-asc) to the Pull Requests authored by me during the GSoC'18 period.

# About collective.ifttt

### Abstract
[IFTTT.com](http://ifttt.com) lets you specify a trigger. And if once triggered, a specific action would then take place, for example:
 - Trigger: A news item got published on Plone site
 - Action:  send email to all subscribers or post it to Slack or make a tweet about it

**collective.ifttt** is a Plone add-on which enables any Plone site to play in the IFTTT (pronounced /ɪft/) ecosystem by allowing you to create IFTTT applets at [ifttt.com](http://ifttt.com/).

Below are a few examples of using IFTTT with Plone sites:
 - If a news item is published, then tweet about it or post it on Facebook.
 - If an event is published, then add it to my calendar.
 - If new users sign up for an event, then add them to a Slack channel.
 - If content changes, then record who edited it in a Google spreadsheet.


### Motivation

At present, Plone has content rules to accomplish such use-cases but with additionally written scripts which are not easy for non-programmers. So the underlying concept was to build a mechanism which lets people integrate Plone with all or specific plugins/platforms outside of Plone environment with a little programming and easy UX.

Integrating it with IFTTT.com in this project is used as an illustration of the underlying problem which makes it really easy for users to create IFTTT triggers in Plone without having any understanding of `content rules`. 
This solution can be further used as a template to connect with other specific webhooks such as [Zapier](https://zapier.com/).

### Team

Shriyansh (@shriyanshagro)  - IST (UTC +5:30).

Asko (@datakurre) - UTC+3 (EEST, East European Summer Time).

Kim (@tkimnguyen) - US Central Time

Nejc (@zupo) - Canary Islands in the WEST timezone (UTC +1),

Sally (@skleinfeldt)  - US Eastern, UTC -4

# Code Overview

### Features Added

Below is a brief of the implemented features. To view in-depth discussions and implementation progress of individal features, one can go through the provided link of feature story as issues on github. There were total [30 merged Prs](https://github.com/collective/collective.ifttt/pulls?q=is%3Apr+author%3AShriyanshagro+is%3Aclosed+sort%3Acreated-asc) to accomplish the work.

|Feature | Description | Implementation Detail | Code Links |
| ---- | ---  | --- | --- |
| [Package](https://github.com/collective/collective.ifttt/issues/16) | As a developer, one can access the IFTTT Plone add-on package on Github | Created projects's skeleton using [plonecli](https://pypi.org/project/plonecli/) | [Repository](https://github.com/collective/collective.ifttt) |
| [Documentation](https://github.com/collective/collective.ifttt/issues/17) | One can access the IFTTT Plone add-on package documentation online | Built in-depth Sphinx-documentation continuously deployed at Read The Docs | [Docs](http://collectiveifttt.readthedocs.io/en/latest/)
| [Automated testing](https://github.com/collective/collective.ifttt/issues/18) | One can see Travis-CI and Coveralls badges, so that package quality can be estimated before installation | Enabled Travis-CI hook | [Build](https://travis-ci.org/collective/collective.ifttt) [Code](https://github.com/collective/collective.ifttt/blob/master/.travis.yml)
| [Automated Quality Analysis](https://github.com/collective/collective.ifttt/issues/19) | To ensure code is always PEP8 formatted, so that it looks familiar and is easier to read | Configure buildout.cfg with plone.recipe.codeanalysis, yapf and isort. Later configures my PyCharm with File watchers | [Code](https://github.com/collective/collective.ifttt/blob/master/buildout.cfg#L54) |
|[IFTTT RSS Feed](https://github.com/collective/collective.ifttt/issues/21) | Admins can enable an RSS feed for any collection on their site, so that  IFTTT can use it as a trigger  | Added cookbook documentation for enabling RSS feeds on the site, and explained what the RSS URL is | [Pr27](https://github.com/collective/collective.ifttt/pull/27) [Pr30](https://github.com/collective/collective.ifttt/pull/30) [Pr33](https://github.com/collective/collective.ifttt/pull/33) [Pr38](https://github.com/collective/collective.ifttt/pull/38) 
| [Example IFTTT Applet](https://github.com/collective/collective.ifttt/issues/22) | This is a proof of concept which will also help people to keep up with features while testing| Created an IFTTT RSS Feed applet for *Times of India public feed* (our guinea pigs). Added cookbook for same in the docs | [Pr46](https://github.com/collective/collective.ifttt/pull/46) |
| [IFTTT Secret](https://github.com/collective/collective.ifttt/issues/23) |  Admins can configure IFTTT's secret key in Site Setup control panel, which will be later used to trigger IFTTT event | Implemented interface for IFTTT add-on configuration settings | [Pr28](https://github.com/collective/collective.ifttt/pull/28) [Pr31](https://github.com/collective/collective.ifttt/pull/31) [Pr32](https://github.com/collective/collective.ifttt/pull/32)|
| [Content Rule Action](https://github.com/collective/collective.ifttt/issues/24) |  Admins can create a content rule and use "Trigger IFTTT" as an action, so that they can integrate content rules with IFTTT.  | Implemented interface for new content rule action. Implemented IFTTTActionexecutor() which will be solely resposible to handle all IFTTT execution events  | [Pr34](https://github.com/collective/collective.ifttt/pull/34) [Pr42](https://github.com/collective/collective.ifttt/pull/42) [Pr44](https://github.com/collective/collective.ifttt/pull/44) [Pr45](https://github.com/collective/collective.ifttt/pull/45) |
| [Content Trigger](https://github.com/collective/collective.ifttt/issues/25) | Admins can add an IFTTT "Content Trigger" to any folder on their site that will send a trigger to IFTTT when content at or below the current path is published | Created a simple form to create an IFTTT trigger. Under the hood of form, the code will create a content rule to do the work | [Pr47](https://github.com/collective/collective.ifttt/pull/47) [Pr50](https://github.com/collective/collective.ifttt/pull/50) [Pr54](https://github.com/collective/collective.ifttt/pull/54) [Pr55](https://github.com/collective/collective.ifttt/pull/55) |
| [Content and User Trigger](https://github.com/collective/collective.ifttt/issues/40) | Admins can add an IFTTT "Content and User Trigger" that will send a trigger to IFTTT, including the information of who changed it. | Implemented a form interface which under the hood will create the required content rule with configured IFTTT Trigger as action | [Pr51](https://github.com/collective/collective.ifttt/pull/51) [Pr54](https://github.com/collective/collective.ifttt/pull/54) [Pr55](https://github.com/collective/collective.ifttt/pull/55) |
| [Event Trigger](https://github.com/collective/collective.ifttt/issues/41) | Admins can add an IFTTT "Event Trigger" to their site that will send a trigger to IFTTT when an event at or below the current path is published. | Added a form interface to collect required configuration detail which under the hood will create new content rule with IFTTT Trigger as actions | [Pr52](https://github.com/collective/collective.ifttt/pull/52) [Pr54](https://github.com/collective/collective.ifttt/pull/54) [Pr55](https://github.com/collective/collective.ifttt/pull/55) |
| [IFTTT Menu](https://github.com/collective/collective.ifttt/issues/48) | Admins can find an entry called "IFTTT" on the edit toolbar that contains all the IFTTT actions | Registered two new adapters (ActionsSubMenuItems and ActionsMenu) to do the work following the best practices from Plone environment | [Pr56](https://github.com/collective/collective.ifttt/pull/56) [Pr63](https://github.com/collective/collective.ifttt/pull/63) |
| [Manage IFTTT Triggers](https://github.com/collective/collective.ifttt/issues/49) | Admins can manage or delete existing IFTTT Triggers when required | Added a form interface to do so. Defined marker interface for all IFTTT content rules at the time of creation to distinguish them from other content rules.  | [Pr56](https://github.com/collective/collective.ifttt/pull/56) [Pr60](https://github.com/collective/collective.ifttt/pull/60) [Pr63](https://github.com/collective/collective.ifttt/pull/63) |
| [IFTTT Easyform Adapter](https://github.com/collective/collective.ifttt/issues/59) | Ability for admins to  add an IFTTT Adapter to a collective.easyform Form Folder. On form submit it should send a trigger to IFTTT. | Registered IFTTT action to Easyforms and added new form interface for same. Implemented new IFTTTActionExecutor() to handle the events on successfull easyform submission. | [Pr62](https://github.com/collective/collective.ifttt/pull/62) |
| [Release to Pypi](https://github.com/collective/collective.ifttt/issues/61) | A Plone integrator should be able to add collective.ifttt easily to buildout. | Used zest.releaser to release V1.0 on pypi and shared maintenance permission with user `collective` |  [V1.0](https://pypi.org/project/collective.ifttt/) |
| [Working Example](https://github.com/collective/collective.ifttt/issues/73) | A working example of add-on to make it understandable for users | Added a documentation on working example of this addon | [Pr78](https://github.com/collective/collective.ifttt/pull/78) 
| Code cleanup and Bug Fixes | This was the final touch to V1.0 based on the feedback from mentors | Fixed few bugs which enhance end-to-end User experience.  | [Pr74](https://github.com/collective/collective.ifttt/pull/74) [Pr72](https://github.com/collective/collective.ifttt/pull/72) | 

### Documentation

Usage and theoretical details of each feature have been documented using `sphinx generator` and deployed [here](http://collectiveifttt.readthedocs.io/en/latest/) under the hood of `Read the Docs`.
With the motivation to even help non-IT folks we have added screenshots to wherever possible in the docs.

### Builds

We have enabled [Travis-Ci](https://travis-ci.org/collective/collective.ifttt) and [Coveralls](https://coveralls.io/github/collective/collective.ifttt) for this project to ensure continuous development.

All the added features of this project have been covered with `unit and acceptance` tests to ensure end to end integrity.
At the end of the coding period, the project have  **89% code coverage**  as ensured by coveralls.

### Missing Work

As of now this project only covers Plone acting as an IFTTT trigger, not an IFTTT action. To support incoming requests from IFTTT to Plone we would need to implement OAuth2 and an IFTTT specific HTTP API, we (I and mentors) decided this was out of scope. But this could be an idea for next year's GSoC.

# Miscellaneous

### My Learnings

It's been my second year with OSS and being part of the Plone community. So besides getting much more comfortable with Plone environment, there were few other learnings which advance me in Open Source World, few of them I would like to list below:

- Best coding practices under Python environment
- Learning of development alongside CI
- Benefits from planning poker mechanism
- Workflow of sphinx documentation and buildup at readthedocs.org
- Writing acceptance tests using Selenium Library
- Creation of IFTTT applets
- Besting practices with PyCharm especially for Python projects
- Version maintenance at Pypi
- Achieving high test and document coverage

### Discussions with community

This idea was first proposed by T. Kim Nguyen on [community forum](https://community.plone.org/t/gsoc-2018-ideas-ifttt-plugin/5299) where we had some interesting discussion along with other community members. That thread layed the foundation of this idea.the 

Later, I initiated a few more threads at forum to discuss project's blockers with community and seeking their help, they are:
- Locating entry point to a certain implementation using registered views on .zcml, [link](https://community.plone.org/t/dynamic-creation-of-content-rules/6705/3) to forum topic
- Help with Pycharm, [link](https://community.plone.org/t/need-help-to-find-declarations-on-pycharm/6726) to forum topic

### Organizational Details

Every alternate week, Monday to Friday we (I and mentors) did a standup meeting at UTC 5:30 on Hangouts for the entire coding period with the following agenda:

 - What I did the previous day?
 - What I plan for next day?
 - Are there any blockers? If yes, mentors will help to resolve them.

All of our Standup meeting notes have been logged into [Google Sheet](https://docs.google.com/spreadsheets/d/1fiSdPJ0Iw7LCXNWUbzoGP7nEwE_tQy_v6wj3n538z7c/edit?usp=sharing).

At the start of every week, I share a summary from last week with the Plone community which contains *progress report*, *learnings* and *plans for next week*. This helps me to keep my work visible within the community.
They are available at [wiki](https://github.com/collective/collective.ifttt/wiki), if someone likes to review them anytime.

*** 

## Acknowledgement

I would like to thank my mentors - Sally Kleinfeldt, Asko Soukka, T. Kim Nguyen and Nejc Zupan. This project would not have been successful without their guidance and constant support. I would also like to extend my gratitude to Plone GSoC admin Cris Ewing and to the entire Plone community for making it a cherishable experience.

Lastly, I thank Jeff Bowman from Mountaineers.org for helping me review the documentation on Plone RSS feeds.

## What Now?
I plan to continue contributing to Plone even after completing the GSoC. I would love to take on more responsibilities and initiatives in the Plone community and help us achieve greater heights.