
## General Notes 
- everyone is a collaborator on the project so can create branches and push to any branch (except dev & master) 
- we are using the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

## Steps for contributing
1. select or create an issue and assign yourself 
2. create a branch with a relevant name, push your changes to the branch until you're ready to merge
3. create a PR onto `dev`, add 'fixes/closes #<issue_num>', and request reviewers 
4. check back after a while to see that the CI has run and passed 
5. when a reviewer approves a PR
   1. merge `dev` into your branch and resolve any conflicts
   2. test manually that merged code works as expected 
   3. merge your PR and delete the branch 

## Reviewing a PR

- please suggest changes in the form of a request rather than a command 
- when you approve, leave the PR author to merge 

## Code Reviews 

- [Code Review Etiquette - Medium](https://medium.com/coding-in-simple-english/beginners-guide-to-code-review-etiquette-d5ec3888af2b) 

## A Workflow for VSCode 

1. Go to the [Issues](https://github.com/Adventures-In/chat_app/issues) page and click on an issue you want to work on:

<img width="1071" alt="Screen Shot 2020-06-10 at 8 59 56 pm" src="https://user-images.githubusercontent.com/1059276/84268666-5e4a4f00-ab6b-11ea-8f46-b16a8f33201a.png">

2. Click "assign yourself" 

<img width="1261" alt="Screen Shot 2020-06-10 at 9 05 35 pm" src="https://user-images.githubusercontent.com/1059276/84268678-61ddd600-ab6b-11ea-925b-512776cd389d.png">

3. If you haven't already, install the Github extension 

<img width="434" alt="Screen Shot 2020-06-10 at 10 28 32 pm" src="https://user-images.githubusercontent.com/1059276/84268686-6609f380-ab6b-11ea-9373-67324d69805b.png">

4. Click on the Github extension 

<img width="157" alt="Screen Shot 2020-06-10 at 10 31 28 pm" src="https://user-images.githubusercontent.com/1059276/84268701-6b673e00-ab6b-11ea-9181-e36bfeb9ce54.png">

5. Click My Issues, find the issue just assigned yourself and hit the right arrow to create a branch 

<img width="438" alt="Screen Shot 2020-06-10 at 10 38 04 pm" src="https://user-images.githubusercontent.com/1059276/84268707-70c48880-ab6b-11ea-9c3f-0331c1f5f583.png">

There are a lot of other things the VSCode Github extension can do, see [Working with GitHub Issues in Visual Studio Code](https://code.visualstudio.com/blogs/2020/05/06/github-issues-integration).

Some other ways to work on issues: 
![VSCode Github GIF](https://code.visualstudio.com/assets/blogs/2020/05/06/work-on-issue.gif)

