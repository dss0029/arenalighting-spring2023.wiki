# Project Guidelines

This article contains an essential step-by-step process on how to create, organize and maintain the project.

## Table of Contents
1. [Organizing a Unity project](#organizing-a-unity-project)
2. [Software Process](#software-process)
2. [Documentation Guideline](#documentation-guideline)
3. [Merge Guideline](#merge-guideline)
4. [Pull Request (PR) Guideline](#pull-request-pr-guideline)
5. [Release Guideline](#release-guideline)

### Organizing a Unity project

It is important to keep a project organized and consistent. Unity provides a comprehensive article about how to [organize a project](https://unity.com/how-to/organizing-your-project). Please familiarize yourself with this guide, since we follow most of them.

#### Folder Structure
- Art
  * Materials
  * Models
  * Textures
- Camera Data (Subject to change)
- Post Processing (Subject to change)
- Prefabs
- Scenes
- Scripts
- TextMesh Pro (Subject to change)

#### Naming Standards
Filenames and GameObjects should be camel-case. If the name is confusing underscore can be used as a separator.

#### Coding Standards
- Script name must **match** the class name.
- The class name should be in a camel-case style, for example, `RedButtonController`.
- Function names must begin with a capital letter, for example, `Update`.

### Software Process

This is a comprehensive step-by-step guide on how to contribute to the project from an idea to a demonstration. Please make sure to read all the highlighted words.

> 📝 **Pro tip** While doing these steps do not forget to record all your progress & hours spent in the weekly *status report*.

1. Select a user story.
2. Create a new branch from the `main` branch (`git switch -c <branch_name>` on the command line).
3. Brainstorm and plan the implementation.
4. Implement the user story.
5. Document the updates.
6. Create a new pull request.
7. Merge the main with your active branch.
8. Let at least one person review it.
9. Submit & Close PR.
10. Create a release.


### Documentation Guideline

> TODO: Update this section.

This section describes best practices on the documentation part of the project. This current repository contains a tab named `wiki`. There you can find all the necessary documentation related to the project.

Required documentation:
- User's documentation
- Developer's documentation

### Merge Guideline

When you work on a project with multiple team members, you will have to combine your work with the works of others in the `main` branch. To do that, first, you merge updates from the main branch to your active branch. Although, sometimes merge issues may happen. It is not a pleasant experience, however, we made a guide to reduce the hustle.

Before doing a merge, you need to set up the "Smart Merge" tool made by Unity to easily resolve conflicted files.
> TODO: Add docs to set up YAMLMerge with images (the unity guide is outdated).

To merge your branch with another branch use the following commands:
1. Open a console.
2. Navigate to the project folder (.../arenalighting-spring2023).
3. Run the merge command `git merge <branch_name>`, for example, `git merge main` to merge with a main branch.

#### If merge conflicts occur

1. Run the `git mergetool`.
2. Wait till the window is opened.
3. Manually select which updates to keep.
4. Repeat the process for the remaining conflicts.

### Pull Request (PR) Guideline

A pull request is a tool to integrate your work with the production code. Here are important tips to do the PR:
1. Specify a user story as a title. If PR contains multiple user stories title the feature name, and in the description specify the user stories implemented.
2. In the description briefly summarize the updates you made to the project. 
3. Update the `CHANGELOG.md` using the same format.

### Release Guideline

> TODO: Add release guidelines with images.