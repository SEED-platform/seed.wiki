This is a proposed workflow for fixing issues and adding features to SEED.

1. Use Github Issue Tracker to report the bug or request a new feature. Include as much detail as possible and screencaps, if it helps. 
1. Assign Issues to Developers
1. Make a branch off of the **"master"** from the main code base or fork the SEED code to a new repository.   
[Difference betwen branches and forks](https://confluence.atlassian.com/display/BITBUCKET/Branch+or+fork+your+repository)
 2. Make a branch in individual dev environment 
 2. Change code and push changes to branch
 2. Test on individual development environment
 2. For large or long-running changes, periodically merge master down to branch and re-test.
1. Issue pull request to test repository
 2. Develop acceptance tests
 2. Start review process to accept the branch into the main code
      3. Unit tests (included in code) if possible (some issues will be easier to do than others)
      3. UI testing
          + Manual testing, walk through the GUI
          + Selenium (screen capture feature) - Firefox only - 
          + Jasmine
      3. Visual code review
          + Minimum of one person, can bring in another person if needed
      3. Documentation
      3. Make sure changes are well documented
          + In code
          + PyDocs for Readthedocs
 2. Comments on pull request 
 2. Review process concludes
1. Accept pull-request 
1. Merge code into **"master"** branch in seed repository
 

*************************************************
**Pull-requests** are confirmed by the repository owner and should be tested first in the developer version of SEED before being merged with the official public version.  
<https://guides.github.com/activities/forking/#making-a-pull-request>