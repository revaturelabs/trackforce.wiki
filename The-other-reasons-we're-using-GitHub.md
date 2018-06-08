## Issues
### What are they?
- Issues are a way to organize things to do in GitHub. When you create an issue it gets put on "To Do" on the Project Board.
- Issues are comprised of a few parts
    - **Title**: A very short description of what the issue is addressing. 
    - **Description**: A longer description of what the issue is addressing. If the issue is helping solve part of a particular sub-requirement start off with `Contributes to #<number>` If there's specific code involved (or a stack trace), that should be here.
    - **Assignees**: Who is in charge of working on this requirement, (maximum 10). If you're planning on working on resolving a particular issue, put yourself here. Your team leader may also assign you to an issue, keep an eye on your email!
    - **Milestone**: Which of the big requirements the issue falls under. [More on milestones](#milestones)
    - **Tags**: An additional system for categorizing issues. Each issue should have a tag related to a particular team (if applicable) as well as an additional tag related to what "type" of issue it is (outlined directly below).
### How does this relate to us?
We're going to be creating issues for a number of reasons. 
1. **Bugs**: Issues will be created by the testing team for any bugs that they find. These issues should then be assigned to someone on the relevant team and fixed. These will be tagged with the **bug** tag. More details for this can be found [below](#bug-workflow)
2. **Requirements**: These issues will typically not be assigned to anyone, and will be moved through the project board by the team leaders as we accomplish them. When a requirement is narrow enough to be accomplished as a single task by a single developer, they may be assigned to a particular developer, ask your team leader. These will be tagged with the **requirement** tag.
> This tag is being used for all of the "sub-requirements". The idea that "Production-ready" is a milestone, "No Bugs" is an issue w/ the requirement tag.
3. **Features**: These use the **enhancement** tag. Issues will be created whenever someone either 
    1) decides to work on a new feature (more than just fixing bugs).
    2) wants someone to implement a new feature. (also uses the **help wanted** tag, and it wouldn't hurt to talk to the relevant team as well)
### Practices
- All issues should be assigned to the **Trackforce - Sixth Sprint** project, so the issues end up on the Scrum board.
- Issues should be tagged with any appropriate technologies.
> You can add tags and assign issues on the right side of the "new issue" screen.
- For those on the non-testing teams, remember to go through and fix issues! Otherwise we'll end the sprint with a tremendous amount of documentation as to how messed up.
### Bug Workflow
1. Tester finds a bug and creates an issue. This issue should have the **bug** tag, as well as any tags related to the relevant technologies or team.
    - The issue should include a stack trace ([formatted into a non-language specific code block](https://help.github.com/articles/creating-and-highlighting-code-blocks/)), if available and instructions on how to reproduce the bug, if not. If it was caught with an automated test, you can just link the test with `[Link](githubURLPointingToTestFile)` or just [embed the test in a code block](https://help.github.com/articles/creating-and-highlighting-code-blocks/)
2. A developer assigns themselves to the issue. When they're ready to work on it, they'll click and drag it on the project board from "To do" to "In progress".
> For easily fixed issues this may be the tester, but if it seems likely that the problem is going to be more extensive than a single method it's better to hand it off to the relevant team. When in doubt, hand it off.
3. When the developer thinks they've fixed the issue, they just need to write "resolved #`<issue_number>`" in their commit message. When that commit hits `dev1804-2` the issue will be closed automatically (there'll be a little indicator on the issue when the commit has happened but not committed to master). 
> If there's not going to be a commit to fix the issue (eg. because the bug was in fact desired or was irreproducible), an issue can be closed by clicking the "close issue" at the bottom of the issue, along with an explanatory message.

> If you decide to close the issue manually when your commit is sitting in a non-`dev1804-2`, the tester might not notice and try to test code that has not yet been fixed, so be careful. 

> More on the closing via commits feature (including alternatives to the keyword "resolved") can be found [here](https://help.github.com/articles/closing-issues-using-keywords/).
4. At this point, the tester that opened the issue should check to see if the bug is still extant. If it is, they can reopen the issue. This'll notify the dev that something's up, and the cycle starts again from step 2.

### Tags
![Issue tags](https://strollingfellow.github.io/defaultGitHubIssueTags.PNG)

Above are listed the default GitHub tags with a brief explanation for each. Please use them appropriately. In addition, the Trackforce repo will have tags related to the different teams. Each team should check their tag regularly to see what issues they have to work on.
### Helpful link
https://guides.github.com/features/issues/ 


## Project Board
### What is it?
- A virtual Scrum board that we're using to keep track of the state of the project.
### How does this relate to us?
- You can visit our Trackforce project board [here](https://github.com/revaturelabs/trackforce/projects/5) or just click on the projects tab on Trackforce. Cards will be automatically added to the board for issues and pull requests.
###  Good Practices
- After you've assigned yourself an issue to work on and you're ready to work on it, click and drag the card on the Project Board from "To Do" to "In Progress". It indicates to the people in the other teams what it is you're up to in case it affects what they're doing.

## Milestones
### What are they?
- They're used to further organize issues on GitHub. You can view milestones by going to the "Issues" tab and then clicking on "Milestones".
### How does this relate to us?
- Each of the major requirements (Each of the roles and the Predictions tab), has its own milestone. In addition, there's a "general" milestone, for any issues that aren't tied to any particular requirement. Each issue should be assigned to a relevant milestone upon creation.
- Milestones can be viewed by going to Issues, then clicking on Milestones at the top. Here you can view all the open and closed issues related to a particular milestone. Milestones allow us to get an idea of how much effort we're putting towards solving any particular requirement, and the issues in each milestone can be ordered to indicate priority.
### Helpful Link
An example of a milestone. https://github.com/twbs/bootstrap/milestone/37

## Project Structure
### What's this?
- In order to stop anarchy from reigning, we have a very particular way we're organizing the branches for the project.
- `prod1804-2`: This is our batch's master branch. Once code has been fully vetted and is confirmed working, it goes here. A team leader must approve a pull request for any code to enter this branch. **No code should enter this branch without having first been tested in dev.**
- `dev1804-2`: This is our batch's development branch. Any code that seems stable from each team's branch should be committed to here first. A team leader must approve a pull request for any code to enter this branch. **No code should enter this branch without being tested on the individual team's branch**
- `server1804-2`, `client1804-2`: These are the branches for the individual teams. Merge any of your code into your team's branch once you think it's functional enough that other people could be working with it. These branches should be regularly synchronized with the latest code from dev1804.
> Note, since having new changes breaking existing tests is *desired* behavior, the testing team will be making feature branches off of dev directly.
- *Misc. feature branches*: Whenever you're writing code, it should be done on its own branch, branched off your team's individual branch. Unlike how we did things earlier in this class, you are **not** just going to have a branch with your name on it. Rather, each branch should be created for a particular purpose, and merged back into your team's branch and deleted once you're done with it.
### Helpful commands you might not know.
#### To create a new feature branch
`git checkout -b <feature branch name> <name of what you're branching off of>`
#### To delete a feature branch
` git push -d <remote_name> <branch_name>`

`git branch -d <branch_name>`
### Diagram
![Image of Diagram](https://strollingfellow.github.io/revatureP3gitdiagram.png)


## Pull Requests
### What's this?
Pull requests are a way to request a person in authority that your code be merged into a shared branch. 
### How does this relate to us?
The `dev1804-2` and `prod1804-2` branches are protected, and you have to make a pull request if you want to merge in changes to them. The team leaders have the authority to approve pull requests.
### Good practices
If you make the title and description descriptive it'll make things a lot easier on the rest of us.
### Helpful link
Guide here: https://yangsu.github.io/pull-request-tutorial/

## GitHub Wiki
There's a "wiki" tab at the top of the repo. As much non-sensitive information related to the project as we can should be accessible via the repo. The wiki pages should be written in [GitHub Flavored Markdown](https://guides.github.com/features/mastering-markdown/). You can either edit the pages in-browser or pull the wiki's repo to edit the Markdown pages on your own computer. One of the cool things about Markdown is that you can write it in any text editor, but if you want a desktop Markdown editor this guide's author recommends [Abricotine](https://github.com/brrd/Abricotine). For web markdown editors with a bit more of a WYSIWYG(What You See Is What You Get) feel to them, [Dropbox Paper](https://paper.dropbox.com/) is quite good.

https://help.github.com/articles/about-github-wikis/