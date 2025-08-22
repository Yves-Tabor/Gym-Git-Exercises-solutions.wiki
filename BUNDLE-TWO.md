# # Exercise 1 :

  _Question :_
- Create a new branch named `ft/bundle-2`
- Add new changes to your project. create a new page named `services.html` and add some changes
- Commit your changes and create a Pull Request against the `main` branch in your github repository
- Request a review and make sure your Pull request gets merged (Look for someone to merge your PR)

 _Git Process :_

.
git checkout -b ft/bundle-2 : Creates and switches to a new branch named `ft/bundle-2`.
echo "<!DOCTYPE html>
      <html>
       <head>
         <title>Document</title></head>
       <body>
         <h1>This is the Second bundle</h1>
       </body></html>" > services.html
All this echo command has to be at the same line, and we are creating a new file named `services.html` with some basic HTML content.

.
git add .
git commit -m "Add services.html page" : Stages and commits the new file with a message.
git push -u origin ft/bundle-2 : Pushes the new branch and sets it to track the remote branch.

Now we can go to GitHub and create a Pull Request (PR) from `ft/bundle-2` to `main`.
In the PR, use the “Request review” feature to ask someone to review your code.
Once someone reviews and approves, ask them to merge the Pull Request.



# # Exercise 2 :

  _Question :_
- Checkout your `main` branch and pull the latest changes
- Create a new branch named `ft/service-redesign`
- Add new changes to the `service.html` page
- commit and push them
- create a new PR for your changes
- go back to your `main` branch and add again new changes to your `service.html` page, you can add different changes but make sure to affect the same part(line of code) as you did in the other PR
- Commit and push those changes
- Now go back to the Github PR you had created for the `ft/service-redesign`branch, you will then see that you have conflicts with the `main` branch
- In your project checkout the `ft/service-redesign`branch
- Compare the `ft/service-redesign`with the `main` branch using git diff and observe the changes
- Using git merge, merge the `main` branch with `ft/service-redesign` branch and commit and push you changes again


 _Git Process :_
.
git checkout main : Switches to the `main` branch.

git pull origin main : Pulls the latest changes from the remote `main` branch to ensure it's up to date.

git checkout -b ft/service-redesign : Creates and switches to a new branch named `ft/service-redesign`.

echo "<p>Redesigned services section goes here.</p>" >> services.html   : Adds new content to `services.html` (simulate the redesign).

.To stage and commit the changes made in `services.html`:
git add services.html
git commit -m "Redesign services section in services.html"


git push -u origin ft/service-redesign : Pushes the new branch to the remote and sets the upstream.
Now we can go to GitHub and create a Pull Request (PR) from `ft/service-redesign` into `main`
.
git checkout main : Switches back to the `main` branch.

echo "<p>Minor update to services section in main branch.</p>" >> services.html  : Adds a different change to the same line or section of `services.html` as the other PR to simulate a conflict.

.Commits the conflicting change on `main`:
git add services.html
git commit -m "Update same part of services.html from main"
git push origin main : Pushes the new changes to the `main` branch.

.Let's now go back to the PR on GitHub for `ft/service-redesign` — it will show a conflict with `main`.

git checkout ft/service-redesign : Switches back to the feature branch.

git diff main : Compares the current branch with `main` to view differences — useful to understand the conflict.

git merge main : Merges the latest changes from `main` into `ft/service-redesign` — this will trigger a merge conflict.


.Manually resolve the merge conflict in `services.html` using your code editor.

.Stages and commits the resolved merge conflict.
git add services.html
git commit -m "Resolve merge conflict between main and ft/service-redesign"

git push : Pushes the updated branch with the conflict resolution back to GitHub.




__END OF THE SECOND BUNDLE__