Home Page
---------------
Visit [dynamide.org/RestReplay](http://dynamide.org/RestReplay/)

Documentation
---------------
Read the latest [documentation](http://dynamide.org/RestReplay/doc/RestReplay.html)

News
---------------
( Commit messages are now all logged to [CHANGES.txt](https://github.com/dynamide/RestReplay/blob/master/CHANGES.txt) )

2015-02-27   RestReplay now handles imports, so that a testGroup can import ServiceResult objects from another testGroup.  The imported test must have been run, otherwise the importing testGroup will receive an error and be skipped.  Thus, the imports are guaranteed to be available if you import them in your testGroup.  This means you can have one group to create some resources on a remote server via REST, another to test those resources, and a third group to tear down the resources.  The imports can reference any control file, testGroup, and testID.  In the master, ensure that all the testGroups are called in the correct order.
