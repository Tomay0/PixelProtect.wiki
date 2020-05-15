# Protection homes

A protection home is a location that you or any members of the protection can teleport to. The default home is called "home" and is set to where you are standing when you first create your protection.

## Teleporting to a home

```/pr home <protection name>```
```/pr home <protection name> <home name>```

If you don't type a home name, then you will be teleported to the default home. If you want to teleport to the home named "farm" in your base called "MyBase", you would type ```/pr home MyBase farm```

## Setting a home

```/pr sethome <protection name>```
```/pr sethome <protection name> <home name>```

If you don't type a home name, then the default home will be updated.

The number of extra homes you are allowed to set depends on the size of your protection by blocks claimed. If you try to set a home, you may be told how many blocks you need to claim to be able to set another home. You can use ```/pr expand``` to expand your protection accordingly.

## Deleting a home

```/pr delhome <protection name> <home name>```

You cannot delete the default home.

## Listing homes

```/pr homes```
```/pr homes <protection name>```

```/pr homes``` shows you all protections you can teleport to.

If you type ```/pr homes <protection name>``` then it gives you a list of homes within a protection you can teleport to.