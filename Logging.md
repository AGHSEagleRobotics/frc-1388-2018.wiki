## Introduction

Logging is a very useful addition to almost any embedded system, and an FRC robot is no exception.

You may be wondering, what is logging and what does it do?  If you've ever used the console output from your robot code, for example to view print statements you've added to your code, you know how useful it can be.  The problem is, you don't always have that console output when you need it.  For example, let's say you're on the practice field or competition field when something goes wrong, but you didn't have the console open to see the print statements you so carefully added to your code.

A log file is an alternative to the console.  Rather than (or in addition to) printing to the system console, you can write to a file on a USB drive, for example.  Any time you want to review the logs, you just pop the drive into a computer, and _voila!_ your output is there for you to view.

### How does it work?

It's really very simple.  In C++ or Java, you open a file for writing, then write to that file instead of the default console.  Consult your programming language of choice for how to write to a file instead of standard output (stdout).  The only trick is that you need to know _where_ to locate that file on the RoboRIO.  If you've ever used linux, the answer is pretty simple, since the RoboRIO is running linux.  The path to the USB drive is `/u/`.  (Usually.  The RoboRIO will automatically choose a path, which is usually /u/ - but if /u/ is already in use, it might be /v/, or ???)  So if you want to create a file in the root directory of the USB drive called RobotLog.txt, the file name would be `/u/RobotLog.txt`.

## Implementation

The above description covers it at a high level, but here are a few more detailed suggestions.

* You will probably want to create a logging class, such as UsbLogging.  This class will contain a minimum of two methods, for example: openLog and printLog.  You'll need to open the log file when your robot code starts up, and you'll want a print function that's coordinated with it.  You may also want to add other functions later, but this is a good start.

* The printLog method will print to the log file, but it can also still print to the console.  You get the best of both worlds, and the only change in your code (other than creating the logging class) is to use printLog instead of printf or println.

* It's generally a good idea to print the date/time for each log entry.  For example:  
`2018/01/29 12:34:56  Your text goes here.`  
If you don't add a timestamp, you won't know when the message was logged, which really takes away from the value of the log.  Adding the timestamp would be done by the printLog function, so users of printLog don't have to worry about it.

* Managing logs is certainly a consideration.  Each time your robot code starts, you'll call openLog.  But what does it do?  If it creates a new file with the same name, your old log will be overwritten.  If it appends to the same file, that file can become very long, and confusing if the system clock isn't set correctly.  Another option is to create a new file with a different name each time.  That's great, but you need to manage your files that way.  You could get a lot of them, and you need to be able to find the one you want - at least the latest one.  A simple solution could be to just try a file name, such as RobotLog_0001.txt; and if it already exists, increment the number and try again.  If you use separate files, you probably want them in their own directory, such as `/u/RobotLogs`.

## What to log

This is the fun part.  There is no magic answer to this question, but you can log whatever you want!  Just remember that if you have a continuous printLog in a periodic execute loop, you'll be writing many log entries per second.  That can add up.

Here are a few ideas:

* At robot startup time (robotInit), log the robot code version.  This is a version number which you would generate in your robot code.  Ideally this is derived from your version control system, and may include the build date/time.  (This was standard practice with some of our robots in past years, even without logging.)  For example, if you're using git, you would want to log the SHA-1 hash.  You probably also want to indicate whether there are any local (non-committed) modifications to your code, so you know whether the robot code was built with the indicated version number, or something modified from it.

* Log any important events.  For example, you would probably want to put a printLog in autonomousInit, teleopInit, disabledInit to indicate which mode the code is now in.  If your robot has a one-time actuator (for example, a climber that only moves in one direction), you might want to indicate when that actuator was triggered.  If your robot has a shooting mechanism, you might want to log each time it was fired.

* Your code should check for error conditions, and log an error message.  For example, if your code expects a sensor value in some reasonable range, but the value was way outside the range, that's an error that you probably want to know about.  Or if you reach a default case or end of an if-else-if chain when you don't expect that to ever happen, log an error message.  These kind of log messages are invaluable for debugging robot behavior problems.

* You can add log messages for driver station info, such as that provided by FMS - team color, match number (nice!), or any other match-specific information that you might find useful later.

* Robot performance data.  This is a pretty wide-open area, and will depend a lot on your robot and the game.  As a simple example, consider that if your robot has encoders on the left and right wheels, you could log the left/right speed.  Then you could track the max speed of your robot, time spent moving/stopped, etc.  Data size is a consideration whenever logging performance data.  Logging in a periodic loop (50 times per second) will add up to a lot of data, but logging less frequently may not give you the resolution you want.

* Use your imagination!  But don't log a bunch of stuff just to be silly.  At some point, you'd be looking through your logs and not be able to find important info in the mess of silliness.

## Advanced concepts

### High speed data logging

As mentioned, writing lines of text at full speed can create a very large log file.  This can make it hard to find the occasional event and error messages that are interspersed among lines of data.  One approach is to create separate log files for text and data.  For example, in addition to a printLog method, you might have a dataLog method which takes some set of data values, and writes them to a separate file.  That way, your high speed logging is in one file, and your text is in another file.  Assuming you timestamp all the data, you can correlate the two log files.

To take it a step further, the data log doesn't necessarily need to be a text file.  If you want to invest the effort, you can write binary data to a log file.  This is often fixed-length records which include a timestamp and a list of data values, in raw binary format (e.g. 4-byte floats) instead of converting to text (human readable).  The data can be just a set of numbers, or it can include identifiers to tell you which number is which.  If the file is in a binary format, it will be significantly smaller.  However, you'll then need to create a PC program to decode the binary data into something you can read.  This is a common approach for embedded systems to save log memory size.  It's maybe not worth the hassle for FRC robots, though, given the amount of time spent logging and the size of common USB drives.

## Things that need to be verified

If you have answers to these questions, please update this wiki!

* When is the system time set on the RoboRIO?  If it's not set, timestamps will be less useful (although certainly not useless!).  Some info on Chief Delphi suggests that RoboRIO system time is set by the driver station, which means the time should be reasonably accurate any time _after_ you connect your robot to the driver station, but probably not before.  RoboRIO doesn't have an [RTC](https://en.wikipedia.org/wiki/Real-time_clock).

* What file system format(s) are supported by the RoboRIO?  Probably at least FAT32, probably not NTFS.  Others?  In any case, you'll want to use a format supported by Windows, so FAT32 is probably your best bet.