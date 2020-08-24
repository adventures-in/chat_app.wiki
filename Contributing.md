
## General Notes 
- currently PRs should be on to `test`, with the `build` & `deploy` branches used via a GitHub app
- everyone is a collaborator on the project so can create branches and push to any branch (except `test`, `build` & `deploy`) 
- we are using the [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

## Steps for contributing
1. Select or create an issue and assign yourself.
2. Branch off `test` with a relevant name, push your changes to the branch until you're ready to merge.
3. Create a PR onto `test` and (if not already present) add `fixes #<issue_num>` to the PR comment
4. Request some reviewers (an active contributor is probably best but anyone in the project is fine)
4. When a reviewer approves your PR
   1. Update your branch if needed, using the Update button in GitHub or merging `test` into your branch and resolving any conflicts then pushing it up.
   3. Merge your PR and delete the branch. 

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

