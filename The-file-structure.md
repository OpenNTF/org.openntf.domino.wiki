(Still in progress)
# The file structure

With the time, the ODA grows bigger and gets bloated. Everything was put in the ODA-Jar which leads into a very monolithic core. There are 'forbidden' references to *.impl classes and so on.

So It's time to separate things and create more independent parts

## Directory: /

## Directory: /ci-setup

## Directory: /thirdparty

## Directory: /domino

### Subdirectory: /domino/commons
Directory contains common classes, not depending on lotus.domino or other closed-source code