# Working in a collaborative GIT environment (oh no! not a merge conflict🥲)

## Intro:
Working on frontend/backend applications collaboratively requires an efficient version control to ensure integration of code changes from multiple contributors. During the projects we have been using Github, to store our code and also work on collaborative projects. 
We had also a weekly nerd from Chanel Mepschen, she told us how they use git (ofcourse it can be used differently) and how they work together on git. This made me more interested in this subject, because before i started the minor, I did not know how to use git the correct way and have grown since then. 
In this article i will display the best practices for working with Git in a team setting, allowing users to choose between GitHub Desktop or the command-line interface (CLI) (The terminal) for their Git operations. 

## Understanding Git:
Github is a powerful version control system designed to track changes in code repositories. It allows multiple developers to work on a project  without having conflicts. Git uses a distributed model, enabling each contributor to maintain a local copy of the project, commit changes, and synchronize those changes with the central repository. This distributed approach promotes flexibility, scalability and collaboration.

## Choosing the Git Interface:
When working with Git, you have the option to use either GitHub Desktop or the command-line interface (CLI)(The terminal). 
I myself use Github Desktop, because i find it easier. I only use CLI for complicated tasks, like force push to a remote branch (a bad practice btw, don't do this!). 

Here is an overview:

1. GitHub Desktop:
   - GitHub Desktop provides a graphical user interface (GUI) that simplifies Git workflows.
   - It offers a more visual and beginner-friendly approach to managing Git repositories.
   - GitHub Desktop allows you to perform most common Git operations without using the command line.

2. Command-line Interface (Terminal):
   - The command-line interface provides a text-based interface for interacting with Git.
   - It offers more control and flexibility, allowing advanced users to perform complex Git operations.
   - Using the command-line interface requires familiarity with Git commands.

## Collaborative projects:
To effectively collaborate on frontend/backend applications with Git, It can be quite tricky, so i provided the following Best practices.

Here is an overview:

1. Branching Strategy:
   - Create feature branches for each task or feature.
   - Use descriptive branch names and follow a naming convention (e.g., feature/my-feature-name).
   - Avoid working directly on the main branch (e.g., "master" or "main") to prevent conflicts.

2. Pull Requests:
   - Use pull requests to propose and discuss changes before merging them into the main branch.
   - Assign reviewers to provide feedback and ensure code quality.
   - Resolve conflicts and address feedback through discussions within the pull request.

3. Regular Commits:
   - Make frequent, granular commits with descriptive commit messages.
   - Commit related changes together to maintain a logical progression of the project.
   - Avoid committing large, unrelated changes in a single commit.

4. Collaboration and Code Review:
   - Regularly communicate with team members to coordinate efforts.
   - Review each other's code to catch errors, improve code quality, and share knowledge.
   - Utilize the chosen Git interface (GitHub Desktop or CLI) for collaboration features, such as commenting on code lines.

## Example Workflow (CLI):
Using the CLI for common workflows. 

Here is an overview:

1. Clone the Repository:
   - Open the terminal and navigate to the desired directory.
   - Use the command: `git clone <repository-url>` to clone the remote repository to your local machine.

2. Create a New Branch:
   - Change to the repository's directory using: `cd <repository-name>`.
   - Create a new branch using: `git checkout -b <branch-name>`.

3. Make Changes and Commit:
   - Open your preferred code editor and make necessary code modifications.
   - Save the changes and return to the terminal.
   - Use `git status` to view the modified files.
   - Add the changes to the staging area with: `git add <file-name>` or `git add .` to add all changes.
   - Commit the changes with a descriptive message using: `git commit -m "Commit message"`.

4. Push and Open a Pull Request:
   - Push the local branch to the remote repository using: `git push origin <branch-name>`.
   - On the GitHub website, navigate to the repository and your branch.
   - Click "Compare & pull request" to open a pull request.
   - Add a title, description, and assign reviewers, then click "Create pull request".

5. Address Feedback and Merge Changes:
   - Reviewers will provide feedback and discuss changes within the pull request.
   - Make necessary updates, commit changes, and push them to the branch.
   - Once the changes are approved, click "Merge pull request" to merge them into the main branch.

## Conclusion:
Git is a safe environment for developing collaborative frontend/backend application. Whether you choose to use GitHub Desktop or the command-line interface (CLI), Git offers a powerful set of tools to manage code changes and stimulate teamwork. By following best practices such as effective branching strategies, pull requests, regular commits, and collaborative code review, teams can achieve easy integration of code and efficient version control. Hopefully i could provide you enough information about the Git environment, now stop reading and get to coding!



## Sources 
- https://www.sitepoint.com/getting-started-git-team-environment/
- https://github.com/readme/guides/configure-git-environment
- https://www.freecodecamp.org/news/how-to-use-git-and-github-in-a-team-like-a-pro/