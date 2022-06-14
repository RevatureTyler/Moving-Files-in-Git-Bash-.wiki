parentFolder
     |
     |_____ test
     |        |___ test2.txt
     |
     |_____ new
And you're in parentFolder, then try this:

mv test/test2.txt new/
But if you're in test directory, you can use the level-up operator ../, something like:

mv test2.txt ../new/