>_This page is copied from BaxterTictactoe project as a draft._

# Policy

Welcome to the policy page of this project. Good project policy improves integrity, robustness and maintainability of a project. That's why any one contribute to this project should read this page before starting off. 

[Setup](#setup)

[Repository](#repository)

[Comments](#comments)

[Documentation](#documentation)

[Test](#test)

[Debug](#debug)


## Setup

### Development Environment
Contributor are free to use their favorite editor and IDE, but we recommend Eclipse CDT for C++ part of the project and PyCharm for the Python code. There is no preference for the version of the software and it's up to the contributor to set up their IDE of choice. 

IDE related files would be removed from the repository and kept in local workspace. 

>_Add link to guideline page for IDE setup_

### Workspace
This project stores all ROS packages needed in a single repository. There is no need to pull in all packages from separate locations. 

>_Add link to guideline page for building Catkin workspace_

## Repository 
This project stores its source code and documents in GIT repository. Contributors are expected to follow **Featured Branch Workflow** while working with this repository. This ideas behind this work flow are: 
>    1. Keeping an unbroken 'master' branch. 
>    2. Only the owner of the master branch can make change to it. 
>    3. Any one can raise a issue and any team member can be assigned with an issue. A feature branch has to be associated with an issue when being created. 
>    5. Developer doesn't contribute to local 'master', instead developer owns a dedicated feature branch and changes should be committed to the feature branch. 
>    6. It's up to developer's decision to 'rebase' his branch to any newer commit in the 'master' during his development, but the developer is required to 'rebase' the branch on the HEAD of 'master' before issuing an pull request. 
>    7. It's the 'master' owner's responsibility to review the pull request and merge it to the 'master'.

The following gives a brief guide line of this workflow, you may find more in details at [here](https://www.atlassian.com/git/tutorials/comparing-workflows#feature-branch-workflow)
### The typical work-flow
>    1. Create a directory for your local workspace and clone the repository to your local hard drive

```
   $mkdir -p phm_ws/src
   $cd phm_ws/src
   $git clone https://UCRoboticsLab/tictacteo phm
```
>    2. Create a new feature branch or checkout a existing feature branch in your local working space. The name of the branch should be associated with a specific issue number. e.g. iss123

>   To create and check out a checkout a branch
```   
   $git checkout -b branch_name
   $git push -u origin branch_name
```
>   Or to switch to an existing branch 
```
   $git fetch 
   $git checkout branch_name
   $git push -u origin branch_name
```
>    3. Update the issue note to indicate the name of the associated branch. 
>    4. Make your change and push what ever you like to the remote branch. 
>    5. Test your change on the branch. 
>    6. If you are happy with it, 'rebase' to the HEAD of 'master' and then send a pull request to the owner of 'master'. Solve the conflicts if any and push back to remote branch before you send out the request. 
>    7. The owner of 'master' should review the pull request and perform a fast-forward-merge to the 'master' from your branch. In case of conflict, the responsibility comes back to you to go back to step 6.
>    8. You should leave your branch unchanged after being merging back to 'master' until are requested to delete the branch. 
>    9. The owner of the 'master' should mark the associated issue closed.  
 
### Catch up with updates on 'master'
>    1. If you feel necessary, 'Rebase' your branch to a commit on 'master' later than the original base to bring in update in the 'master'. Never 'rebase' to a commit earlier than the origin of the branch. 
   
### Release 
>    1. A 'tag' should be made on the 'master' branch for each release by owner of 'master'. Usually a tag is associated with a milestone in the project. 

### Merge from another branch
>    1. Developer should not merge from another feature branch other than 'master'
>    2. Developer are not recommended to merge from 'master' as this would complicate branch history. 


## Test
Currently this project doesn't require any unit testing or integrate testing. However, tests are strongly recommended for the future work. ROS has native support for 'gtest' through its 'roslaunch' tool package 'rostest'. 

Here is a short explain for the ROS [testing](http://wiki.ros.org/UnitTesting).

Check the links for ['writing a unit test for rostest'](http://wiki.ros.org/rostest/Writing) and ['gtest' macros](http://wiki.ros.org/gtest). 

## Debug
Currently this project doesn't require debugging information to be printed. However, we recommend to use 'rosconsole' package to print the debug information. We also recommend to use configuration file to set the appropriate verbosity levels. 

The guidelines for 'rosconsole' logging facility can be find [here](http://wiki.ros.org/roscpp/Overview/Logging). 

## Comments
### Python comments
Python comments should be made to Module, Module members, Class, and Class members. 

To comment a module, put the comment block at the beginning of .py file. 
```python
########################################################
# @package baxterbase
#
# More details about this module
#
# @copyright  2015-2017 UCRoboticsLab, All rights reserved.         
########################################################
```
To comment a function in Python docstring style.
```python
def foo(self, arg1, arg2):
    '''!
    Perform open, close and calibrate with gripper. 
    @param arg1: describe the parameter
    @param arg2: describe the parameter
    @return : describe the returned value (Optional)
    '''
```
To comment a class in Python docstring style. 
```python
class SomeClass:
    '''!
    @brief Details about this class. 
    '''
```

Note: PyDev could auto-fill the docstring comments for you by place the cursor on the object and press Ctrl+1.

## Documentation
This project adapts Doxygen as the automatic documentation tool. The reason to not using Sphinx is that this project would be an mix of Python and C++. If the comments convention above is followed in the source code, Doxygen would take care of rest and generate html documents for the project. Currently the html files has to be generated locally and push to 'gh-pages' branch in the project repository.  To update the documents, do this in your working space: 

`git fetch` Get the latest updates

`git checkout master` Make sure we working on the master branch

`mkdir -p src/phm/html` create a subdirectory called 'html' 

`cd src/phm/html` change to the newly created directory

`git clone https://github.com/UCRoboticsLab/tictacteo .` Clone the project repo to current directory

`git checkout gh-pages` Switch to the documents branch in the html directory

remove anything except .git and .gitignore. 

`cd ..` change to parent directory

`doxygen ../doxygen.cfg` Generate new documents according to the dxygen.cfg file in parent directory. 

`cd html` changed to html directory

`git commit -am "Updated html documents."` commit to 'gh-pages' branch. NOTE: this has to be done in html 
directory. If you do it in src/phm directory, you commit to 'master' branch. Using `git status` to check the current branch if you are not sure. 

`git push origin gh-pages` Publish the new documents on 'gh-pages' branch. 

Check the result on https://ucroboticslab.github.io/tictacteo/index.html

TODO: Add Travis CI to the Github repo to implement Continuous Integration. Thus removes the need to re-generate html files locally. Travis CI would be invoked by GitHub to update the htmls whenever a push to 'master' branch.  

TODO: Add Python filters like doxypy or doxypypy to make doxygen smarter to python code. 