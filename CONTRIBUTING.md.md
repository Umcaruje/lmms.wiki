# Contributing to LMMS

Contents:
* [Posting Issues](#Posting_Issues)
* [Labels Information](#Labels_Information)
* [Prioritization](#Prioritization)

If you want to submit a pull request to LMMS, you should read the [Coding conventions](https://github.com/LMMS/lmms/wiki/Coding-conventions) and the [Submitting a patch](https://github.com/LMMS/lmms/wiki/Submitting-a-patch) article on our wiki.
## Posting Issues

### Finding the bug
In your daily endeavors through the mystical paths of music, if you encounter a bug in LMMS, you should first find a valuable way of reproducing it. If there is a non-reproducible glitch, it's going to be hard to fix. If it isn't an issue that affects your workflow in LMMS drastically, you might want to hold off on posting it, since small non-reproducible issues will just clutter up the issue tracker.

Before even looking to make an issue about a problem, __search the issue tracker__ for the problem you experienced. There is a big chance someone (maybe even you!) had the same problem and submitted it. 

### Issue title

After finding the problem you should make an issue for it. Issues should have a clear and readable title. No `/this/` or `Master bug please fix` or `--this--(asdfg)`. Punctuation and correct capitalization are nice things to do. The title should look like a sentence, because it is one.

 __Don't try to put labels in your title.__ If you are not in the developers group you can't assign labels, but when someone from the dev team reads your issue, they'll label it properly. If we don't do that in like a week or so, you can politely poke @Umcaruje or @tresf or someone else from the dev team to do it.

### Issue description

After a nice title, here's what you need to have in your issue:

Most importantly, your issue should be clean. /There/ ___is___ no _need_ to __have__ excessive -formatting-. 

Your issue should have steps to reproduce the issue. When writing the steps,

* You should use lists.
* Lists are much more readable.

1. There are also numbered lists.
1. You can use them too, if you fancy that kind of thing.

If the issue is a graphical bug, you should provide a screenshot or a screen recording of it (preferably as a GIF).

If the issue is a crash, you should go and take a backtrace of it. [We have a tutorial for that here.](https://github.com/LMMS/lmms/wiki/Debugging-LMMS) Note that this is not applicable for windows at the moment, but soon will be.

At the end you should provide your LMMS version, and your OS. If the issue is somehow hardware related (faulty MIDI controller or whatever) provide the name of the hardware that makes that problem.

Nobody needs to know your processor or your motherboard or your RAM. 99% of the time that is not needed, so don't put it there. If it is needed, someone will ask you to provide that info.

### A word or two about enhancement issues and feature requests

When filing enhancement issues, you should also follow the simple rules from above: always search before you make an issue, and have a clean title and description. Note that `Please fix these 146 things` or `Make LMMS work like FL Studio` or `Add this here cause I said so` kinds of issues aren't acceptable and they will be closed.

Your enhancement should be reasonable, and doable in some amount of time. If you just have a vague idea instead of a clear concept, it's better to post on the [forums](https://lmms.io/forum) first, to get feedback from users, and only then come back to the issue tracker when you reach some kind of concept for your idea to be implemented in LMMS.

## Labels Information

| Basic Labels: |  |
|--------------|:-------------------:|
|By issue type: | ![bug](http://i.imgur.com/Z5FvV1s.png) ![enhancement](http://i.imgur.com/J8IOlDl.png) |
|By issue domain: | ![core](http://i.imgur.com/dbDeSYk.png) ![gui](http://i.imgur.com/HfxxFTr.png) ![ux](http://i.imgur.com/mtdAhMZ.png) |

|Special Labels: | |
|:----------------------|:-----------:|
|![critical](http://i.imgur.com/gR3JsXW.png) |For bugs that need a fix ASAP and are blocking regular development.|
|![needs clarification](http://i.imgur.com/o4a55ha.png)|For poorly written issues that are not understandable / incomplete.|
|![support request](http://i.imgur.com/ZJIT3m9.png)|For issues that aren't really issues, but users reaching out for help.|
|![meta](http://i.imgur.com/mgFrOld.png)|For issues consisting of an amount of smaller issues.|
|![not our bug](http://i.imgur.com/9ZlKNUR.png)|For issues that aren't actually related to LMMS.|
|![duplicate](http://i.imgur.com/DQDJDKW.png)|For issues that already exist.|
|![invalid](http://i.imgur.com/n3UBq52.png)|For non-reproducible issues.|
|![won't fix](http://i.imgur.com/dEJTyvn.png)|Valid issues that won't be addressed, for whatever reason.|

If an issue is valid, confirmed, well written, and within the scope of LMMS, it should be labeled with `bug` or `enhancement`. If it does not match that criteria, that means its either a `support request`, `invalid`, a `duplicate` or it `needs clarification`.

## Prioritization

What is the order in which issues should be solved?

* Issues with the `critical` label are of the highest priority and should be solved as soon as possible.
* Issues that have a milestone have a higher priority than non-milestoned issues. The lower the milestone version number, the higher the priority.
* Bugs have a higher priority than enhancements.