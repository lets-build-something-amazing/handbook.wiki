# Issue-Driven Development Workflow

Welcome to the project! We use GitHub Issues to track our work and GitHub Codespaces for our development environments.

To ensure fast workspace startup times (by leveraging pre-built containers) and maintain strict traceability between our code and our tickets, please follow this A-to-Z workflow for every new feature or bug fix.

## Step 1: Identify Your Ticket & Check Dependencies

Before writing any code, you need an issue to work on. This is our version of a Jira ticket.

1. Navigate to the **Issues** tab at the top of the repository.

2. Find the issue you want to work on and click on it.

3. **Check for Dependencies:** Read the issue description and recent comments carefully. Look for unchecked task lists or mentions of other tickets (e.g., "Depends on #84"). If the issue relies on another ticket that is still open, do not start working on it yet.

4. Note the **Issue Number** located right next to the title (e.g., `#123`).

*\[Screenshot: The GitHub Issues page, with a red box highlighting an issue's task list/dependency mentions, and another box highlighting the issue number.\]*

## Step 2: Assign the Ticket to Yourself

Once you have verified the ticket is ready to be worked on, you need to claim it so no one else accidentally duplicates your effort.

1. Look at the right-hand sidebar of the issue page.

2. Find the **Assignees** section.

3. Click the **assign yourself** link (or click the gear icon and select your username).

*\[Screenshot: The right-hand sidebar of a GitHub Issue, highlighting the "assign yourself" link under the Assignees section.\]*

## Step 3: Boot Your Codespace (Always from `main`!)

To ensure your Codespace boots up in seconds using our `.devcontainer` prebuilds, **always start your Codespace from the `main` branch.**

1. Navigate to the `<> Code` tab (the main repository page).

2. Ensure the branch dropdown says **`main`**.

3. Click the green **`<> Code`** button, select the **Codespaces** tab, and click **Create codespace on main** (or resume an existing one on `main`).

*\[Screenshot: The repository main page showing the branch dropdown set to "main" and the Codespaces creation menu open.\]*

## Step 4: Create Your Branch

Once your Codespace has loaded, you will create a new branch directly tied to your issue. GitHub Codespaces comes with the GitHub CLI (`gh`) pre-installed and authenticated.

1. Open the integrated terminal in your Codespace (usually `` Ctrl + `  `` or via the top menu: `Terminal -> New Terminal`).

2. Run the following command, replacing `<issue-number>` with the number you found in Step 1:

```bash
gh issue develop <issue-number> -c
```

*This command automatically tells GitHub you are working on the issue, generates a clean branch name (like `123-fix-login`), and switches you to that branch (`-c`).*

*\[Screenshot: The VS Code integrated terminal showing the `gh issue develop` command being executed and the success output.\]*

## Step 5: Write Code and Push

Do your development work as usual. When you are ready to save your work to GitHub:

1. Stage and commit your changes:

   ```bash
   git add .
   git commit -m "Brief description of the work done"
   ```

2. Push your new branch to the remote repository:

   ```bash
   git push -u origin HEAD
   ```

## Step 6: Create the Pull Request (PR)

Now that your code is pushed, you need to create a Pull Request to merge it back into `main`.

1. Go back to the repository page on GitHub. You should see a prompt to **Compare & pull request** for your newly pushed branch. Click it.

2. Because you used the `gh issue develop` command, GitHub will often auto-link the issue.

3. **Safety Check:** In the description box of your PR, ensure you include the magic keyword `Resolves #<issue-number>` (e.g., `Resolves #123`). This guarantees the ticket will automatically close when the PR is merged.

*\[Screenshot: The "Open a pull request" page on GitHub, highlighting the "Resolves #123" text in the description box and the linked issue in the right-hand sidebar.\]*

## Step 7: Clean Up (Delete the Workspace)

Once your PR is submitted (or after it is reviewed and merged), you no longer need the Codespace. Codespaces consume compute hours and storage quotas, so it is best practice to delete them when you are done.

1. Go to your GitHub Codespaces dashboard: [https://github.com/codespaces](https://github.com/codespaces)

2. Find the Codespace you just used for this ticket.

3. Click the three dots (`...`) on the right side of that Codespace.

4. Select **Delete**.

*\[Screenshot: The GitHub Codespaces dashboard showing the three-dot menu open with the "Delete" option highlighted.\]*

*If you have any questions about this workflow, please reach out to the team!*
