1. "git config --global user.name ""Your Name"""	Sets your Git username.

2. "git config --global user.email ""email@example.com"""	Sets your Git email.

3. git init- Starts a new Git repository in the current folder so Git can track changes.

4. git add <filename...>
Adds files from your working directory to the index so they can be included in the next commit.

5. git commit -m <message>

Adds files from the index to the object store with a message describing what you changed.

6. git branch	Lists all local branches.

7. git branch feature-login	Creates a new branch.

8. git switch feature-login	Switches to the specified branch.

9. git switch -c feature-login	Creates and switches to a new branch.

10. git add .	Stages Login module changes.

11. "git commit -m ""Add Login module"""	Commits Login module changes.

12. git switch main	Switches to the main branch.

13. git merge feature-login	Merges feature-login into the current branch.

14. git branch -d feature-login	: Deletes the merged local feature branch.

15. git branch -a	Lists local and remote-tracking branches.

16. git branch -vv	Displays branches, tracking information and latest commits.

17. git branch -m new-name	Renames the current branch.

18. git branch -d feature	Deletes a merged branch.

19. git branch -D feature	Force deletes a branch.

20. git remote -v	Displays configured remote repositories.

21. git remote add origin URL	Adds a remote repository.

22. git remote set-url origin URL	Changes an existing remote URL.

23. git remote remove origin	Removes an existing remote.

24. git push -u origin main	Pushes main to GitHub and sets upstream tracking.

25. git push	Pushes subsequent commits to the tracked remote branch.

26. git log	        Displays detailed commit history.

27. git log --oneline	Displays compact commit history.

28. git log --oneline --graph	Displays commit history graphically.

29. git log --oneline --all	Displays commits from all branches.

30. git status	Checks merge conflicts and repository status.

