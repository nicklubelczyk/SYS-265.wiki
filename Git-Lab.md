In this lab I learned how to use the GIT command and how it functions with the website github.

### New Commands Used:
*  git status: displays the git state of the directory and also the staging area
* git add: adds the changes in the directory to the staging area
* git commit: save your changes to the local repository
* git pull: downloads/updates the repository on the local machine based on the github repository
* git push: upload the current state of the directory to the git repository on github

### How to Make and Upload a SSH Key to Github
1.  ssh-keygen -t ed25519 -C "GITHUB EMAIL" - this generates the key and associates it to your github account
2. Save the key to the default location
3. cat ~/.ssh/id_ed25519.pub - Displays the key
4. Go to github account in web browser
5. click your profile picture and click settings
6. click "Add SSH Key"
7. Enter a title and in the "key" field paste the output from step 3
8. git remote set-url origin git@github.com:"username"/"repository".git - updates the SSH connection from using HTTPS to SSH.
9. You can then connect by running the command "ssh -T git@github.com"