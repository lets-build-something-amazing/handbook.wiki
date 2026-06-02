<img alt="1" src="https://github.com/user-attachments/assets/ad54b2b1-58b0-4560-af86-378b105e7ba4" />

> Find the org repositories and choose the repository you want to work in
---

<img alt="2" src="https://github.com/user-attachments/assets/148c7ca1-c995-423a-8483-27a637e824e0" />

> Navigate to the repo's code and visit the Issues tab and select "New Issue" if you're creating a new ticket
---

<img alt="3" src="https://github.com/user-attachments/assets/4d48fda6-b1e0-4952-a5f9-90141e8e86ab" />

> Create the ticket
---

<img alt="4" src="https://github.com/user-attachments/assets/8ccd13f3-e274-4256-98d1-81df90743564" />

> The issue has been created and is now open
---

<img alt="5" src="https://github.com/user-attachments/assets/5597e63f-a602-410f-ad2e-ed6ffdc7d51e" />

> Click the issue if you're going to work on it and it has not already been assigned to someone else
---

<img alt="6" src="https://github.com/user-attachments/assets/9007f1b3-e7e0-4064-a5b7-fca9d3d12be4" />

> Assign yourself to the ticket if you're not already assigned to it
  - Make a note of the issue number so you can reference it later in your COMMIT message
---

<img alt="7" src="https://github.com/user-attachments/assets/75eb0929-f6cf-4faa-b1c8-9d191f133e28" />

> Navigate to the 'Code' tab on the top nav bar
  - Click the 'Code' button and then the 'Codespaces' tab
  - Click 'Create codespace on main'
    > The reason we want to create the codespace on main is because often Github will prebuild containers for Codespaces.  This will give a performance boost to initializing your codespace so you don't have to wait for the container to be built from scratch when you click the button
---

<img alt="8" src="https://github.com/user-attachments/assets/6f9add8a-8f9a-41fd-89b7-55fe69b25c11" />

> You're now in the codespace.  Monitor the little blue progress bar in the top of the VS Code screen.  Once it's finished loading you can begin coding.
---

<img alt="9" src="https://github.com/user-attachments/assets/9d4e587f-fb5a-465a-9ef0-98afd5a00d6f" />

> First you'll need to create your branch.  If the issue was tagged as a "feature" be sure to use that word at the beginning of your branch name followed by a slash and then a descriptive name for your branch based on what the ticket is meant to resolve. (e.g. `feature/add_rocket_emoji`)
---

<img alt="10" src="https://github.com/user-attachments/assets/2007d387-d19e-4cce-8a77-539c4f9186a3" />

> Click into the file you want to make changes to in the file tree in the left-hand bar.  If it's collapsed you'll click the top icon that looks like a piece of paper with a folded top-right corner.  The file will show up in the center of the VS Code interface.
  - Continue making changes to files until you're done and the issue (feature, bug, etc) is resolved.
  - Keep in mind that since you are in a branch that you created you do not need to worry about breaking anything.  All of your changes are currently isolated to your personal sandbox (ie. the branch)

---

<img alt="11" src="https://github.com/user-attachments/assets/57eb4aaa-446c-4fce-bec3-a3080a1be8f3" />

> Type `git status` in your TERMINAL window at the bottom of the application window after you've made changes to see a list of all of the files you have made changes to.
---

<img alt="12" src="https://github.com/user-attachments/assets/4ede38bc-5bde-485a-ae18-05782bf92ee2" />

> As a precaution, in case you made a lot of changes and need a quick refresher to see all of what you changed you can type `git diff`
---

<img alt="13" src="https://github.com/user-attachments/assets/53d534a8-fc84-47d3-8242-a833a67f1b86" />

> If you prefer interacting with a GUI instead of a TERMINAL you can accomplish most of the same things by clicking the icon on the left-hand side that looks kind of like a mini flow chart.
---

<img alt="14" src="https://github.com/user-attachments/assets/32ce0c84-4e10-4c68-870a-48c92352bb50" />

> In order to officially make changes to the branch you need to "stage" those changes.  You do that with `git add [space-separated list of files you changed]`.  You can add as many filenames as you want to the command and you can run this command multiple times until all of your changes are staged.
  - To view which files are staged / unstaged you can run `git status`
---

<img alt="15" src="https://github.com/user-attachments/assets/63f71eb2-3196-4a89-8271-88886db3da54" />

> To move your STAGED files into your branch you need to run `git commit`
  - IMPORTANT:  Here (in the commit message) you should reference your ISSUE number.  Make sure the commit message says something like `Fixes #1` somewhere in your commit message.  As long as it exists somewhere within a commit message within your branch, when your code gets merged into the "main" branch it will automatically close the issue.  Since people can often forget to return to the issue to manually close it I suggest you do this as a precaution to ensure others will be able to see that the issue is resolved when the code is merged.
---

<img alt="16" src="https://github.com/user-attachments/assets/6c5d8866-d0a2-46bc-8431-2218f39363be" />

> Now that your changes were (a) staged, (b) committed, now you need to PUSH those changes using "git push" (eg. `git push origin feature/add_rocket_emoji`).  Be sure to push those changes to your branch.  What this does is it migrates your changes from within your codespace onto GitHub's server (where the repo is hosted).  The codespace is a separate "local" environment.  The `git commit` only ensured your changes were saved to your local version of the code.

  - IMPORTANT:  Since codespaces are ephemeral, if you close your codespace without pushing your changes they will be lost.  So it is always suggested to periodically push changes (and definitely always at the end of your session).  Since GitHub allocates a healthy but fixed number of codespace hours you should always make a habit of deleting your codespace at the end of your coding session.  By pushing your changes back to GitHub you avoid the problem of losing your changes if your codespace is deleted.
---

<img alt="17" src="https://github.com/user-attachments/assets/3b9f63e5-3140-4b38-b0ae-24ea1f2a10d2" />

> Now that your changes have been PUSHED, return to the Code tab of the repo you were working in.  You may see a helpful message at the top of the page with a button "Compare & pull request".  Click this to create your PR.  Don't worry if that button doesn't show up.  There are other ways to create a PR but to keep this tutorial simple we're going to utilize this button.
---

<img alt="18" src="https://github.com/user-attachments/assets/42740db1-7fd8-4c8c-bd48-75c6cfe799c5" />

> When you click the button you will be taken to the page where you can now create your PR (pull request).  At the top of the screen there is a place for you to create a "title" and "description" so others reviewing your changes will understand what you were trying to accomplish and which GitHub Issue you resolved.
---

<img alt="19" src="https://github.com/user-attachments/assets/a49ea3fa-9901-4f7a-9e4d-2cb7d1f7d6b8" />

> At the bottom of that page (before creating the pull request) go ahead and review the files with the helpful DIFF syntax.
---

<img alt="20" src="https://github.com/user-attachments/assets/ceb265d9-2c9b-4b8b-9d53-96b5fdcc1421" />

> When you're done reviewing the changes that will be added to the PR, add your Title and Description and click "Create pull request"
---

<img alt="21" src="https://github.com/user-attachments/assets/0c4cf73c-5eb8-4203-8530-de4b118ca14b" />

> If you need someone to review your changes, and you have been working with specific members of the community who are familiar with what you've changes (and are authorized to approve your PR) you can add them manually as a reviewer.  This will help expedite your PR approval because they will be notified that your changes are ready for review.
---

<img alt="22" src="https://github.com/user-attachments/assets/26cb7117-de19-4e41-aaff-b5ed255a0734" />

> When someone reviews your PR they will likely look at the "Files changed" tab.  The interface allows reviewers to make line-by-line notes / comments to ensure you know exactly where they were looking when they wrote their suggestion / recommendation for a fix.  Depending on the severity of the infraction these recommendations may be obligatory according to those reviewers.  All this means is that these people have decide they will not approve your PR unless you fix them.  Often this is a good idea to find people with high standards and who will push you to write what they consider better code.  But sometimes reviewers can be a little too picky.  It's always good to find a comfortable middle ground but with the overarching goal to never break the branch that your code will be merged into.  When you're in your personal branch, breaking things is fine.  But as soon as your code is merged anyone else who wants to create a task will be stuck if your code breaks code in a shared branch.
---

<img alt="23" src="https://github.com/user-attachments/assets/b343b280-621e-4d5f-8131-80d652800819" />

> Once you've gotten a sufficient number of approvals you will see a "confirm merge" button where you can officially merge your changes into the shared branch (whether that's `main` or `dev` or `staging`, etc).  Right now the example is merging from the branch into "main" but "main" often represents the "root" branch that everything else is based on.  We will be adding a hierarchy of environments that the code changes will need to travel through.  This adds a bit of complexity that we will get into in a future tutorial.
  - Click 'Confirm merge'
---

<img alt="24" src="https://github.com/user-attachments/assets/0a7d6588-2bad-4a97-a751-3b598b3be505" />

> That will change the status of your PR from `Open` to `Merged`.
---

<img alt="25" src="https://github.com/user-attachments/assets/a4049d85-9993-436f-82af-6d52976aca81" />

> At this point, while not required, you can delete your branch and codespace.  To conserve your free codespace hours you should always stay on top of your codespace status and delete them when you're done with your work for the day. ** Don't forget to push changes before doing that **
---

<img alt="26" src="https://github.com/user-attachments/assets/d0339dda-365a-4378-8c05-c53726720669" />

> Now when you return to the "Issues" tab you'll see that your ticket was automatically moved to the list of "Closed" issues. (because of the commit message `Closes #[my issue number here]`
---

<img alt="27" src="https://github.com/user-attachments/assets/51db54ff-0dec-431b-aee3-054c6963b790" />

> Now you can return to the "Code" tab of the repo and see that your changes have been added to the shared branch.
---

<img alt="28" src="https://github.com/user-attachments/assets/bfce2bbd-a822-46fb-a8a9-02b23458fc58" />

> Be sure to return to your codespaces on the repo to make sure it was successfully deleted