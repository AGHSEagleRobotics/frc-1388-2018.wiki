# FRC Robot Code Testing

Testing your code is an extremely important part of the code development process.  Without testing, you can't know whether your code will work.  It can be said that untested coded is not complete code.  Untested code often (usually?) contains bugs which can either cause your feature to not work reliably, not work at all, break other features, crash the robot code, or even fail to build.  As such, a code update should _never_ be provided to anyone other than the developer (and/or code tester, if applicable) before being tested.

## Levels of testing

There are numerous aspects of code testing.  For example:

* Developer code review - proofread your own code
* Peer review - review of changes by your peers
* Build - check for syntax errors, etc.
* Run in a test environment.  This can be a simulator or test bench setup.  (This step could be skipped if the target system is available.)
* Run on the target system - the robot
* Test in a local branch before merging to the master branch
* Test after merging to the master branch
* Test that your changes work
* Test that your changes didn't break any other functionality

In an ideal world, you would test your code using all of the above steps.  In reality, some of them may be skipped due to resource or time restraints.  However, you should never skip steps just because you think they're not important.  Performing multiple levels of testing provides a safety net to help minimize the possibility of bugs slipping through.  If you perform only one level of testing, there's a good chance that a bug will slip through once in a while.  Professional software developers are well aware that even with multiple levels of testing, bugs can slip through.  A good rule of thumb when it comes to testing is:  Don't be lazy, and don't take shortcuts.

## Work flow

Here's an example workflow:

* Create a development branch from the latest master branch
* Add your feature or bug fix to the code
* Make sure your code updates will build
* Test your changes on the test bench system.  View the console output, to look for anything unexpected:  error or warning messages, code crashes, etc.
* Repeat the above until you're happy with your code, and ready to release it
* Merge any master branch updates into your branch
* Run through all the above test steps again
* Test your code on the robot.  Do this _before_ merging back into the master branch.
* Now you can merge your changes back to the master branch.
* To be thorough, test the latest master branch changes on the robot.  In any case, you should _always_ leave the robot with tested master branch code.
