# Contributing to this project

## About

Currently this is a group project for a few of us in the 100devs academy. If you're not part of our team then we are currently not accepting outside submissions.

## Workflow

The overview below should help you understand how to work through our project together, but if you have questions don't hesitate to ask quesitons.

### Branches

The following branch structure is the one that should hopefully result in the least amount of headache:

1. The `main` branch is reserved for production ready, stable code that works. This will pull from `dev` once any issues have been worked out and things are stable.

2. The `dev` branch is the place where we merge our different fixes, features and other changes once they're completed. **DO NOT DELETE _dev_ WHEN YOU MERGE INTO _main_!**

3. Create a topic branch based on the `dev` branch to work on whatever specific feature or fix you're taking on. **Delete the topic branch once you have merged it into _dev_**

### Example of git workflow

Since that's a little abstract here's an example to make it more concrete to give you an idea of how that works:

Background: When we initially forked this repository the code was quite old and needed to be updated. In order to get the project to the point that `npm start` actually worked, I needed to update the mongoose dependency so that it was following the latest version available on npm that will actually connect to mongodb.

Here's how I worked through that:

1. Ideally, create an issue on the issue tracker to describe what you're fixing, the issue you're running into or the feature you're adding - see mine as an example: https://github.com/putzhub/100grocs/issues/1 (especially if it's something you're trying to collaborate with others on, but even for yourself it can be helpful for thinking through the problem and showing others how you fixed it.)

2. First, make sure you are on the `dev` branch with `git checkout dev` on the command line (alternatively, check with `git status` which also tells you)

3. Before you start, be sure to `git pull` to make sure you're up to date with all the work people have done! If you have issues let us know in the group chat. This has to be done in `dev` or the branch you're trying to update I believe.

4. Run `git checkout -b [fix/short-name-for-branch]` to create a new branch (you could also use something like `your-name/issue-being-worked-on` too, we don't have to be too strict about the name itself probably). For our example, I ran `git checkout -b fix/outdated-dependencies` which created a new branch based on the current state of `dev`

5. Once you have successfully finished work on your branch and everything works how it should, you can run `git push`. Theoretically you can do this whenever, but if you push it publicly then people might start work on it and it could get messy if you're not trying to deal with that before it's finished. Generally, it's better to wait until a branch is ready to push it.

6. git will give you an error about how there isn't an upstream branch if it's the first time and you can copy the code it displays for creating one in the message it gives.

7. Once you have uploaded your branch using git push, you can created a Pull Request on: https://github.com/putzhub/100grocs/pulls

8. Select `dev` as the base branch (first option) and your branch as the second. Give a description about what it fixes and include the issue number in it if there is one, any lessons you want to save for yourself / share with others. Here's mine as an example: https://github.com/putzhub/100grocs/pull/2

9. GitHub should give you a little "This is safe to merge" message or point out any issues that need to be addressed.

10. If everything is fine then you can merge it, otherwise this is an opportunity to let folks give feedback also if you want to have other people take a look at it.

11. Once you have successfully merged a topic branch (i.e: `fix/outdated-dependencies`) you can delete it. When merging from `dev` into `main` however do _NOT_ delete `dev`.

12. Run  `git fetch -p` to remove any remote branches that have been deleted from your local git repo. That way it just keeps things clean for yourself as we work through more issues / fixes.

13. Repeat the process from step 1 if you have more work you'd like to do.

That's it! It may seem like a lot, but feel free to practice by making a test commit with simple file changes if you feel like that would help you understand the process better.

(If it comes up: NEVER REBASE A BRANCH THAT IS PUBLIC (in case the option comes up, you can rebase a branch that you haven't pushed up yet though if you want))

### Tips

* As a general rule, git messages should answer the question "If approved my commit will..." and sound gramatically correct.

* Feel free to add other tips!