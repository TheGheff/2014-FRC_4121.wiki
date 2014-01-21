## Philosophy
Our intention is to build the simplest code base for the robot possible.   This means that all basic functionality (i.e. movement, baseline scoring, troubleshooting hooks, feedback, ect) should be written before any automation or fancy tasks (i.e. one button macros to automate full tasks in tele op, automated vision systems, ect)should be started.   This means that before a task is automated, you need to be able to reliably execute it manually using the controller interface.

## Branching/Merging
### - Why?
When working on a specific issue you should branch the code so that the main branch will never have untested or incomplete code committed to it.   Once the issue the branch was created to resolve is finished it can then be merged back into the main branch.
### - Are we going to do this
Maybe.  We should talk about it.

##  Rules for Committing Code
### - When to Commit
You should commit when a new feature has been fully tested and reviewed ensuring that it is ready for prime time.
  
### - Commenting Commits
Every commit should include a title that indicates what was worked on during that programming session.
### - Broken or Incomplete Commits
Broken or Incomplete commits should have either !!Broken!! or !!Incomplete!!  n the tile of the commit.   The Description should include a description of the broken behavior, what we wanted it to do, and a link to the relevant issue entry.    The the issue entry should have details such as what we expected the code to do, what it is actually doing, and anything we have attempted to do to remedy the issue.

##  Rules for writing code
### - Code Style - K&R 

##  Code Reviews
### - When To Hold Them
Code reviews should be held anytime a milestone is completed, when you want input from the whole team, or when you are stumped during trouble shooting an issue
### - Reviwee Responsibilities
As the author of the code being reviewed it is your responsibility to provide accurate context for the code being reviewed, an explanation of the desired functionality of the code, and if applicable an explanation of the undesirable behavior of the code.   You should be willing to listen to criticism of your code and to seriously consider any suggestions.   pay attention to things that may not be obvious the reviewer and consider adding comments to clarify your intention.

### - Reviewer Responsibilities
As a reviewer of the code it is your obligation to be respectful of the author and to provide constructive criticism of the code, not the author or their coding style.   If something is difficult to understand, ask questions.    If a section of code is difficult to understand or the intent is not obvious, suggest a comment be added clarify intent.   


# 