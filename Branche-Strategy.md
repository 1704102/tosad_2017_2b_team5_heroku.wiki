## Branche Strategy

![](https://i.stack.imgur.com/ZVqYX.png)

# Types of branches

## Main branches

### 1. Master Branche

The master branche holds the application that is ready to be used by the users.
This branche is always present because it is made with the repository.

### 2. Development Branche

This branche has the source code for the application and does not have to be stable enough for release.
If the application in this branche is stable enough for release it wil be merged into the master branche.

## Supporting branches

### 1. Feature branche

The feature branche is merged of the development branche and wil be merged into the development branche if done.
This branche is used to create new features for the development branche and is normally not part of the origin repo.
If the feature is not relevant or a failure the branche kan be deleted without modifying the development branche.

### 2. Release branche

The release branche is used to implement small bugfixes and adjustments before release.
this branche is merged of the development branche and wil be merged back into the developmentbranche if ready.
this branche is usefull because it makes it possible to work further on the development branche while features can be added for later releases.

### 3. Hotfix branche

The hotfix branche is used to fix severe bugs in the master branche.
this branche is merged from the master branche and can be merged back into the master branche but also into the development branche.


