I spent this summer developing [collective.ifttt](https://github.com/collective/collective.ifttt) add-on For Plone Organisation, under Google Summer of Code 2018 programme.

[Link](https://pypi.org/project/collective.ifttt/) to Pypi release V1.0 of the add-on

[Link](https://github.com/collective/collective.ifttt/pulls?q=is%3Apr+author%3AShriyanshagro+is%3Aclosed+sort%3Acreated-asc) to Pull Requests authored by me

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

### Features Added

Below is a brief of added features. To view in-depth discussions and implementation progress of individal features, one can go though the provided link of feature story as issues on github. There were total 27 closed Prs to accmomplish the work. 

|Feature | Description | Implementation Detail | Code Links |
| ---- | ---  | --- | --- |
| [Package](https://github.com/collective/collective.ifttt/issues/16) | As a developer, one can access the IFTTT Plone add-on package on Github | Created projects's skeleton using [plonecli](https://pypi.org/project/plonecli/) | [Repository](https://github.com/collective/collective.ifttt) |
| [Documentation](https://github.com/collective/collective.ifttt/issues/17) | One can access the IFTTT Plone add-on package documentation online | Built in-depth Sphinx-documentation continuously deployed at Read The Docs | [Docs](http://collectiveifttt.readthedocs.io/en/latest/)
| [Automated testing](https://github.com/collective/collective.ifttt/issues/18) | One can see Travis-CI and Coveralls badges, so that package quality can be estimated before installation | Enabled Travis-CI hook | [Project's Build](https://travis-ci.org/collective/collective.ifttt)
| [Automated Quality Analysis](https://github.com/collective/collective.ifttt/issues/19) | To ensure code is always PEP8 formatted, so that it looks familiar and is easier to read | Configure buildout.cfg with plone.recipe.codeanalysis, yapf and isort | -- |
|[IFTTT RSS Feed](https://github.com/collective/collective.ifttt/issues/21) | Admins can enable an RSS feed for any collection on their site, so that  IFTTT can use it as a trigger  | Added cookbook documentation for enabling RSS feeds on the site, and explained what the RSS URL are | [Pr27](https://github.com/collective/collective.ifttt/pull/27) [Pr30](https://github.com/collective/collective.ifttt/pull/30) [Pr33](https://github.com/collective/collective.ifttt/pull/33) [Pr38](https://github.com/collective/collective.ifttt/pull/38) 
| [Example IFTTT Applet](https://github.com/collective/collective.ifttt/issues/22) | This is a proof of concept which will also help people to keep up with features while testing| Created an IFTTT RSS Feed applet for Mountaineers.org (our guinea pigs). Added cookbook for same in the docs | [Pr46](https://github.com/collective/collective.ifttt/pull/46) |
| [IFTTT Secret](https://github.com/collective/collective.ifttt/issues/23) |  Admins can configure IFTTT's secret key in Site Setup control panel, which will be later used to trigger IFTTT event | Implemented interface for IFTTT add-on configuration settings | [Pr28](https://github.com/collective/collective.ifttt/pull/28) [Pr31](https://github.com/collective/collective.ifttt/pull/31) [Pr32](https://github.com/collective/collective.ifttt/pull/32)|
| [Content Rule Action](https://github.com/collective/collective.ifttt/issues/24) |  Admins can create a content rule and use "Trigger IFTTT" as an action, so that they can integrate content rules with IFTTT.  | Implemented interface for new content rule action. Implemented IFTTTActionexecutor() which will be solely resposible to handle all IFTTT execution events  | [Pr34](https://github.com/collective/collective.ifttt/pull/34) [Pr42](https://github.com/collective/collective.ifttt/pull/42) [Pr44](https://github.com/collective/collective.ifttt/pull/44) [Pr45](https://github.com/collective/collective.ifttt/pull/45) |
| [Content Trigger](https://github.com/collective/collective.ifttt/issues/25) | Admins can add an IFTTT "Content Trigger" to any folder on their site that will send a trigger to IFTTT when content at or below the current path is published | Created a simple form to create an IFTTT trigger. Under the hood of form, the code will create a content rule to do the work | [Pr47](https://github.com/collective/collective.ifttt/pull/47) [Pr50](https://github.com/collective/collective.ifttt/pull/50) [Pr54](https://github.com/collective/collective.ifttt/pull/54) [Pr55](https://github.com/collective/collective.ifttt/pull/55) |
| [Content and User Trigger](https://github.com/collective/collective.ifttt/issues/40) | Admins can add an IFTTT "Content and User Trigger" that will send a trigger to IFTTT, including the information of who changed it. | Implemented a form interface which under the hood will create the required content rule with configured IFTTT Trigger as action | [Pr51](https://github.com/collective/collective.ifttt/pull/51) [Pr54](https://github.com/collective/collective.ifttt/pull/54) [Pr55](https://github.com/collective/collective.ifttt/pull/55) |
| [Event Trigger](https://github.com/collective/collective.ifttt/issues/41) | Admins can add an IFTTT "Event Trigger" to their site that will send a trigger to IFTTT when an event at or below the current path is published. | Added a form interface to collect required configuration detail which under the hood will create new content rules with IFTTT Trigger as actions | [Pr52](https://github.com/collective/collective.ifttt/pull/52) [Pr54](https://github.com/collective/collective.ifttt/pull/54) [Pr55](https://github.com/collective/collective.ifttt/pull/55) |
| [IFTTT Menu](https://github.com/collective/collective.ifttt/issues/48) | Admins can find an entry called "IFTTT" on the edit toolbar that contains all the IFTTT actions | Registered two new adapters (ActionsSubMenuItems and ActionsMenu) to do the work following the best practices from Plone environment | [Pr56](https://github.com/collective/collective.ifttt/pull/56) [Pr63](https://github.com/collective/collective.ifttt/pull/63) |
| [Manage IFTTT Triggers](https://github.com/collective/collective.ifttt/issues/49) | Admins can manage or delete existing IFTTT Triggers when required | Added a form interface to do so. Defined marker interface for all IFTTT content rules at the time of creation to distinguish them from other content rules.  | [Pr56](https://github.com/collective/collective.ifttt/pull/56) [60](https://github.com/collective/collective.ifttt/pull/60) [63](https://github.com/collective/collective.ifttt/pull/63) |
| [IFTTT Easyform Adapter](https://github.com/collective/collective.ifttt/issues/59) | Ability for admins to  add an IFTTT Adapter to a collective.easyform Form Folder. On form submit it should send a trigger to IFTTT. | Registered IFTTT action to Easyforms and added new form interface for same. Implemented new IFTTTActionExecutor() to handle the events on successfull easyform submission. | [Pr62](https://github.com/collective/collective.ifttt/pull/62) |
| [Release to Pypi](https://github.com/collective/collective.ifttt/issues/61) | A Plone integrator should be able to add collective.ifttt easily to buildout. | Used zest.releaser to release V1.0 on pypi and shared maintenance permission with user `collective` |  [V1.0](https://pypi.org/project/collective.ifttt/) |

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