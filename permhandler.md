# Permhandler

## Overview

This is a cog which helps automate certain complex role hierarchies
It will be receiving further improvements and features as I have time to do so.
 

## Features

Allows for roles to have required roles to be owned (i.e. you can't be an officer if you aren't a member of the alliance to begin with) Note: This feature will be changing slightly soon. Currently there is only one group of roles that are protected, and another that are required to obtain any of those. Later on, this will be adapted to allow for arbitrary hierarchies.

Automatically removes roles from people who gain them when they shouldn't based on settings (see usage)

Can do a retroactive audit of already existing roles upon configuration

Automatically keep locked channels maintained by trusted role list

More to come

## Why would I use this?

There are many reasons you may wish to use this. Here are the two use cases that prompted me to write this:

Maybe you want people to be able to opt into channels, but only if they are already a verified member of your community. 

Maybe you run an alliance server that has tiered access to resources (Public, Member, Officer) and want to not have to manually change all the roles any time a group leaves the alliance. 

## Why not use this?

If either of the below statements sounds accurate, this is probably overkill for your server

You run a private discord where this level of automation is more work than it is worth

Your permissions model is simple enough to be dealt with using simpler solutions

## Usage

### Initial setup

All of the settings for permhandler can be configured prior to enabling any of its functionality. I recommend making use of this to get your settings put together before turning it on.

`[p]permhandle addrole <role>`

This adds a role to the list of trusted roles

`[p]permhandle addprole <role>`

This adds a role to the list of protected roles. Only people who have a trusted role can hold these roles.

`[p]permhandle addchan <channel>`

This adds a channel to a list of channel's whose permissions are modified whenever the trusted role list changes, allowing access to the current trusted role list.

There are also corresponding commands for removing any of the above.
see `[p]help permhandle` for a list

after you have configured your roles and channels, you can activate it with
`[p]permhandle toggleactive`

I suggest using `[p]permnadle audit` (hidden command) on first setup to verify that all of your existing members meet the requirements you just set up

While active, if anyone's roles change, the cog checks to see that they still qualify for all of the roles which they have, and removes any that they do not qualify for anymore.


### Utility functions

`[p]permhandle listrolemembers <role>`
DM's a neatly formatted list of all members of a role

