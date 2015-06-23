###Labels Proposal v0.3
by [@Umcaruje](http://github.com/Umcaruje)

***
| Basic Labels: |  |
|--------------|:-------------------:|
|By issue type: | ![bug](http://i.imgur.com/Z5FvV1s.png) ![enhancement](http://i.imgur.com/J8IOlDl.png) |
|By issue domain: | ![core](http://i.imgur.com/dbDeSYk.png) ![gui](http://i.imgur.com/HfxxFTr.png) ![ux](http://i.imgur.com/mtdAhMZ.png) |

|Special Labels: | |
|:----------------------|:-----------:|
|![critical](http://i.imgur.com/gR3JsXW.png) |For bugs that need a fix asap and are blocking regular development.|
|![needs clarification](http://i.imgur.com/o4a55ha.png)|For poorly written issues that are not understandable / incomplete.|
|![support request](http://i.imgur.com/ZJIT3m9.png)|For issues that aren't really issues, but users reaching out for help.|
|![meta](http://i.imgur.com/mgFrOld.png)|For issues consisting of an amount of smaller issues.|
|![not our bug](http://i.imgur.com/9ZlKNUR.png)|For issues that aren't actually related to LMMS.|
|![duplicate](http://i.imgur.com/DQDJDKW.png)|For issues that already exist.|
|![invalid](http://i.imgur.com/n3UBq52.png)|For non-reproducible issues.|
|![won't fix](http://i.imgur.com/dEJTyvn.png)|Valid issues that won't be addressed, for whatever reason|
***
If an issue is valid, confirmed and is well written, and is inside the scope, it should be labeled `bug` or `enhancement`, if it does not match that criteria, that means its either a `support request`, `invalid`, a `duplicate` or it `needs clarification`.
***
## Guidelines for writing proper issues:

*Before posting your issue on the LMMS issue tracker, always use the search function to check out if someone has reported the same thing you wanted to post, so we avoid duplicate issues on the tracker.*

A well written issue 
* Has correct spelling and grammar, and is as clear and concise as possible
* Is not very broad and should be focusing on only one problem (exceptions are the meta issues which bind several issues together)
* Does not have excessive formatting, as it greatly reduces readability
* When entered to google translate it shouldn't leave a single word untranslated.

A proper bug report
* Should be clear and concise, with as much good grammar as possible
* Should have exact steps to reproduce the reported problem 
* If applicable, a backtrace of a crash should be included
 * Backtraces must be wrapped up in code brackets  ( ``` ) to avoid linking to non-related issues
 * Longer backtraces (>40 lines) must be [gisted](https://gist.github.com/) rather than pasted in the report, to improve readability.

## What is the order in which issues should be solved?

* Issues with the `critical` label are of the highest priority and should be solved as soon as possible.
* Issues that have a milestone have a higher priority than non-milestoned issues. The lower the milestone version number, the higher the priority.
* Bugs have a higher priority than enhancements

