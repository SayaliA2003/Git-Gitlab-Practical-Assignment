# Git and Gitlab practical Assignment 
## Main Task: GitHub & GitLab Collaboration & Workflow Setup
You are part of a DevOps team working on two different platforms – GitHub and 
GitLab. Your team wants to ensure smooth development, proper access control, 
and repository mirroring between the two platforms.

## Part 1: GitHub Tasks
### Subtask 1: Repository Setup
- Create **two repositories** on GitHub:
  - One **public**
  - One **private**

![alt text](<Screenshot (2).png>)

![alt text](<Screenshot (3).png>)
### Subtask 2: Local Development
- Clone both repos on your **local machine** using **HTTPS**.

![alt text](clone.png)
- In the private repo:
  - Create a branch called 
```dev``` .
  - Add a few files (e.g., 
```index.html``` ,```readme.md``` ) and make at least two commits. 

![alt text](<dev commit index.png>)
  - Push the 
```dev``` branch to GitHub.

![alt text](<dev push.png>)
### Subtask 3: Collaboration Workflow
- On GitHub, **create a Pull Request PR** to merge ```dev``` into 
```main``` .

![alt text](<pull re creaete.png>)

![alt text](<merge pull.png>)
- Review and merge the PR.

![alt text](<merge confirm.png>)
- Verify that changes are reflected in the 
```main``` branch after merging.

![alt text](<merge success.png>)
## Part 2: GitLab Tasks
### Subtask 4: GitLab Repository Setup
- Create a **private** repository on GitLab.

![alt text](<gitlab clioone.png>)
- Clone it on your local machine using **SSH** (not HTTPS).
- Create a simple project structure (e.g., 
```src/app.py``` , ```docs/guide.md``` ).

![alt text](<Screenshot (12).png>)
### Subtask 5: Repository Mirroring
- Create a **mirror setup**:
  - Set the **GitHub private repo as the mirror** of your GitLab repo.

![alt text](<Screenshot (14).png>)
  - Push some changes to GitLab and verify if the changes reflect in GitHub 
automatically.
  - (Optional: configure the mirror using Git remote push URL or GitLab CI if 
needed)

![alt text](<Screenshot (13).png>)

![alt text](<Screenshot (15).png>)