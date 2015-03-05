Home Page: [dynamide.org/RestReplay](http://dynamide.org/RestReplay/)

Read the latest [documentation](http://dynamide.org/RestReplay/doc/RestReplay.html)

News
---------------
( Commit messages are now all logged to [CHANGES.md](https://github.com/dynamide/RestReplay/blob/master/CHANGES.md) )

**2015-02-27**   RestReplay now handles imports, so that a testGroup can import ServiceResult objects from another testGroup.  The imported test must have been run, otherwise the importing testGroup will receive an error and be skipped.  Thus, the imports are guaranteed to be available if you import them in your testGroup.  This means you can have one group to create some resources on a remote server via REST, another to test those resources, and a third group to tear down the resources.  The imports can reference any control file, testGroup, and testID.  In the master, ensure that all the testGroups are called in the correct order.

**2015-02-28**  RestReplay now outputs a database of all the ServiceResult objects serialized to JSON, if you set the RunOption outputServiceResultDB to "true".  The database is a directory of directories of flat JSON files, one per test.  The directory structure matches the controlFile/testGroup/test structure of your test directory.  For now, these JSON objects can be used to archive the results and do any Javascript-based manipulation, analytics, or reporting against these raw and calculated data.  In a future version, Handlebars.js templates will convert the database into jQuery-enabled HTML.   (These currently live in the tests/_self_test/_includes/ folder.)

