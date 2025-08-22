# # Exercise 1 :

_Question :_
- On your Github repo enable Github pages
- Check if the link is publicly visible to anyone

_Git Process :_


1. Let's go to the GitHub repository in your web browser.
Open the repository where you want to enable GitHub Pages.

2. Click on the "Settings" tab.
Opens the repository settings.

3. In the left sidebar, scroll down and click "Pages" (under "Code and automation" or “Pages”).
Navigates to the GitHub Pages configuration.

4. Under "Source", select the branch (e.g. `main`) and folder (`/root` if your files are in the main folder).
This sets the source for GitHub Pages deployment.

5. Click "Save".
Applies your GitHub Pages configuration.

6. After saving, GitHub will provide you with a public URL — something like:
   `https://your-username.github.io/your-repo-name/`

This is your live GitHub Pages site link.

7. Open the link in an incognito/private browser window or log out of GitHub and try the link.
This ensures that the page is publicly visible and not restricted to your GitHub account.


If the page loads successfully without requiring a login, then your GitHub Pages site is publicly visible.


# # Exercise 2 :

_Question :_
- Fork this project https://github.com/TheGymRwanda/git-cafe-exercise
- Clone your fork on your machine
- Edit the `index.html` file
- Change the text `Welcome to our place` to `Welcome to our restaurant`
- Commit and push the changes
- Raise a PR to the original Repo

_Git Process :_


1. For example go to [https://github.com/TheGymRwanda/git-cafe-exercise](https://github.com/TheGymRwanda/git-cafe-exercise) and click “Fork" (top-right corner).
This creates a copy of the repository under your GitHub account.

2. Copy the clone URL from your fork (e.g. `https://github.com/your-username/git-cafe-exercise.git`).
 This is used to clone your forked repo to your machine.

3. Run this in your terminal:
   `git clone https://github.com/your-username/git-cafe-exercise.git`
Clones your forked repository locally (replace with your actual fork URL).

4. `cd git-cafe-exercise`
 Navigates into the project folder.

5. Open the file `index.html` in your code editor.
 Prepares to make your required text change.

6. Find the text `Welcome to our place` and change it to `Welcome to our restaurant`.
 Updates the greeting message as instructed.

7. Save the file and return to your terminal:
   `git add index.html`
 Stages the updated file.

8. `git commit -m "Update welcome text to 'Welcome to our restaurant'"`
Commits the change with a descriptive message.

9. `git push origin main`
Pushes your change to your forked GitHub repository.

10. Go to your forked repo on GitHub, and click “Contribute” > “Open pull request”.
Starts the process to raise a PR to the original repo.

11. Review the PR, then click “Create pull request”.
 Submits your pull request to the original repository for review.





__END OF THE FIFTH BUNDLE__