<img alt="2" src="https://github.com/user-attachments/assets/11aa31b5-c388-418c-b8c2-a5c204ec3232" />

> Find the org repositories and choose the repository you want to work in
---

<img alt="2" src="https://github.com/user-attachments/assets/37f3ef3b-95db-46db-993e-adaf59c2c30a" />

> Navigate to the repo's code and visit the Issues tab and select "New Issue" if you're creating a new ticket
---

<img alt="3" src="https://github.com/user-attachments/assets/9adc5aea-8f24-4bbf-9621-3c7c6fd0e093" />

> Create the ticket
---

<img alt="4" src="https://github.com/user-attachments/assets/2ce9e67e-3482-48d7-aa3f-50e7d7fa6212" />

> The issue has been created and is now open
---

<img alt="5" src="https://github.com/user-attachments/assets/a75a4965-2baf-4f69-840e-f860077cd5c9" />

> Click the issue if you're going to work on it and it has not already been assigned to someone else
---

<img alt="6" src="https://github.com/user-attachments/assets/3df6c6ec-344d-4a4a-977c-a1fd5f058749" />

> Assign yourself to the ticket if you're not already assigned to it
  - Make a note of the issue number so you can reference it later in your COMMIT message
---

<img alt="7" src="https://github.com/user-attachments/assets/0aac3d86-769d-4550-ac41-d3ca98061c99" />

> Navigate to the 'Code' tab on the top nav bar
  - Click the 'Code' button and then the 'Codespaces' tab
  - Click 'Create codespace on main'
    > The reason we want to create the codespace on main is because often Github will prebuild containers for Codespaces.  This will give a performance boost to initializing your codespace so you don't have to wait for the container to be built from scratch when you click the button
---

<img alt="8" src="https://github.com/user-attachments/assets/cfe6254e-5408-423b-ba6f-3e6d5db25d9f" />

> You're now in the codespace.  Monitor the little blue progress bar in the top of the VS Code screen.  Once it's finished loading you can begin coding.
---

<img alt="9" src="https://github.com/user-attachments/assets/1165b494-d9d5-414f-8415-89ff277c46f8" />

> First you'll need to create your branch.  If the issue was tagged as a "feature" be sure to use that word at the beginning of your branch name followed by a slash and then a descriptive name for your branch based on what the ticket is meant to resolve. (e.g. "feature/add_rocket_emoji")
---

<img alt="10" src="https://github.com/user-attachments/assets/8079d64d-4344-48c5-af5f-ddd3c42058ac" />

> Click into the file you want to make changes to in the file tree in the left-hand bar.  If it's collapsed you'll click the top icon that looks like a piece of paper with a folded top-right corner.  The file will show up in the center of the VS Code interface.
  - Continue making changes to files until you're done and the issue (feature, bug, etc) is resolved.
  - Keep in mind that since you are in a branch that you created you do not need to worry about breaking anything.  All of your changes are currently isolated to your personal sandbox (ie. the branch)

---

<img alt="11" src="https://github.com/user-attachments/assets/f799b6f1-a453-4a6f-a08f-48496c612111" />

> Type "git status" in your TERMINAL window at the bottom of the application window after you've made changes to see a list of all of the files you have made changes to.
---

<img alt="12" src="https://github.com/user-attachments/assets/1986dd71-6a92-4ba8-bb3f-6b46ce0cdef0" />

> As a precaution, in case you made a lot of changes and need a quick refresher to see all of what you changed you can type "git diff"
---

<img alt="13" src="https://github.com/user-attachments/assets/7cc8087a-3b92-4145-9584-22eccf800e3d" />

> If you prefer interacting with a GUI instead of a TERMINAL you can accomplish most of the same things by clicking the icon on the left-hand side that looks kind of like a mini flow chart.
---

<img alt="14" src="https://github.com/user-attachments/assets/fa9698c5-81a8-4e06-82ff-cb0dab8f83b2" />

> In order to officially make changes to the branch you need to "stage" those changes.  You do that with "git add [space-separated list of files you changed].  You can add as many filenames as you want to the command and you can run this command multiple times until all of your changes are staged.
  - To view which files are staged / unstaged you can run "git status"
---

<img alt="15" src="https://github.com/user-attachments/assets/b6e693f5-3dd2-4fdc-a1f2-d83ecdf818ee" />

> To move your STAGED files into your branch you need to run "git commit"
  - IMPORTANT:  Here (in the commit message) you should reference your ISSUE number.  Make sure the commit message says something like "Fixes #1" somewhere in your commit message.  As long as it exists somewhere within a commit message within your branch, when your code gets merged into the "main" branch it will automatically close the issue.  Since people can often forget to return to the issue to manually close it I suggest you do this as a precaution to ensure others will be able to see that the issue is resolved when the code is merged.
---

<img alt="16" src="https://github.com/user-attachments/assets/d6419065-a713-4e69-b13c-2dc0c659a683" />

> Now that your changes were (a) staged, (b) committed, now you need to PUSH those changes using "git push" (eg. git push origin feature/add_rocket_emoji).  Be sure to push those changes to your branch.  What this does is it migrates your changes from within your codespace onto GitHub's server (where the repo is hosted).  The codespace is a separate "local" environment.  The "git commit" only ensured your changes were saved to your local version of the code.

  - IMPORTANT:  Since workspaces are ephemeral, if you close your workspace without pushing your changes they will be lost.  So it is always suggested to periodically push changes (and definitely always at the end of your session).  Since GitHub allocates a healthy but fixed number of workspace hours you should always make a habit of deleting your workspace at the end of your coding session.  By pushing your changes back to GitHub you avoid the problem of losing your changes if your workspace is deleted.
---

<img alt="17" src="https://github.com/user-attachments/assets/e2c0fd4b-64e4-4496-983a-dbae8eccf291" />

> Now that your changes have been PUSHED, return to the Code tab of the repo you were working in.  You may see a helpful message at the top of the page with a button "Compare & pull request".  Click this to create your PR.  Don't worry if that button doesn't show up.  There are other ways to create a PR but to keep this tutorial simple we're going to utilize this button.
---

<img alt="18" src="https://github.com/user-attachments/assets/515d2eac-c809-4d05-aad8-d457e7443f19" />

> When you click the button you will be taken to the page where you can now create your PR (pull request).  At the top of the screen there is a place for you to create a "title" and "description" so others reviewing your changes will understand what you were trying to accomplish and which GitHub Issue you resolved.
---

<img alt="19" src="https://github.com/user-attachments/assets/4d7fd361-35f0-4839-a123-556eef0e2dae" />

> At the bottom of that page (before creating the pull request) go ahead and review the files with the helpful DIFF syntax.
---

<img alt="20" src="https://github.com/user-attachments/assets/c5ee691b-78d9-4f07-b904-8bc4cf3ea3f2" />

> When you're done reviewing the changes that will be added to the PR, add your Title and Description and click "Create pull request"
---

<img alt="21" src="https://github.com/user-attachments/assets/6d4472c2-c455-4a70-af87-629b99146335" />

> If you need someone to review your changes, and you have been working with specific members of the community who are familiar with what you've changes (and are authorized to approve your PR) you can add them manually as a reviewer.  This will help expedite your PR approval because they will be notified that your changes are ready for review.
---

<img alt="22" src="https://github.com/user-attachments/assets/450cb10d-423c-4ff2-a7d6-2337cb339b21" />

> When someone reviews your PR they will likely look at the "Files changed" tab.  The interface allows reviewers to make line-by-line notes / comments to ensure you know exactly where they were looking when they wrote their suggestion / recommendation for a fix.  Depending on the severity of the infraction these recommendations may be obligatory according to those reviewers.  All this means is that these people have decide they will not approve your PR unless you fix them.  Often this is a good idea to find people with high standards and who will push you to write what they consider better code.  But sometimes reviewers can be a little too picky.  It's always good to find a comfortable middle ground but with the overarching goal to never break the branch that your code will be merged into.  When you're in your personal branch, breaking things is fine.  But as soon as your code is merged anyone else who wants to create a task will be stuck if your code breaks code in a shared branch.
---

<img alt="23" src="https://github.com/user-attachments/assets/bdb1ed37-1bcc-46c1-aef1-8f366356c1e2" />

> Once you've gotten a sufficient number of approvals you will see a "confirm merge" buton where you can officially merge your changes into the shared branch (whether that's "main" or "dev" or "staging", etc).  Right now the example is merging from the branch into "main" but "main" often represents the "root" branch that everything else is based on.  We will be adding a hierarchy of environments that the code changes will need to travel through.  This adds a bit of complexity that we will get into in a future tutorial.
  - Click 'Confirm merge'
---

<img alt="24" src="https://github.com/user-attachments/assets/64d0df95-ca1c-49b6-80c9-dc1af9127898" />

> That will change the status of your PR from "Open" to "Merged".
---

<img alt="25" src="https://github.com/user-attachments/assets/5bfa853d-3ba3-4c6e-8a32-9c51be45a108" />

> At this point, while not required, you can delete your branch and codespace.  To conserve your free codespace hours you should always stay on top of your codespace status and delete them when you're done with your work for the day. ** Don't forget to push changes before doing that **
---

<img alt="26" src="https://github.com/user-attachments/assets/835f41ff-d020-461e-8e98-8d400e8beb0d" />

> Now when you return to the "Issues" tab you'll see that your ticket was automatically moved to the list of "Closed" issues. (because of the commit message "Closes #[my issue number here]"
---

<img alt="27" src="https://github.com/user-attachments/assets/b7b29a6b-2af2-4d0f-aacd-be217e2d9e14" />

> Now you can return to the "Code" tab of the repo and see that your changes have been added to the shared branch.
