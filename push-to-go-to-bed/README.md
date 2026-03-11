# PUrpose

Our sleep schedule is broken.

I'd like to find some way to push STB users to take a break and go to sleep earlier then usual.

# Proposals

## Option 1

Put PC into sleep mode.

Start do that priodically (each 30min) after 11pm (?).

STB user will be able to turn on PC again by push any key on the keyboard.

Use Cron. Because it's easy.

### Advantages

* STB user will be interrupted and noticed this way about sleep time
* Reduce electricity consumption

### Disadvantages

* Your family members is clever/informed enough to recornize manmade changes and ask to disable them

### Limitations

* Not all PC allows to use suspend mode

## Option 2

Freeze and then unfreeze applications used for STB functionality, e.g. browser.

Start do that after 11pm (?).

Use random moment to freeze, random period to wait until unfreezing.

"Freeze period" duration may depend on time - then longer then later.

Use Cron to run by schedule.

Use STOP and RESUME process signals to freeze process.

## Option 3

Use cgroups to decrease resources available for applications used for STB functionality.

Q: is it needed to restart process to apply new cgroups settings?
