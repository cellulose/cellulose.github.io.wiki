## Cellulose Release "Friends"

The friends release of cellulose is intended to make cellulose and bakeware available to a small group of contributors.   If you are interested, please send am message to one of the project owners.

This release __will__:

+ enable remote debugging over a network using pry and iex
+ enable remote firmware updates over a network
+ get bake solid for internal and friendly work
+ get bake tool setup for others to use from website
+ support unix (ubuntu, at least) and mac
+ bake needs to not hang the way it currently does
+ bake should not download images unless successful
+ bake should not download image files at all unless requested
+ bake clean should remove project  
+ bake clean oven should create a new sdk
+ be able to bake rpns (cr1a and ng1a) firmware for production
+ scavenge (via mru) projects that need scavenging for bake
+ document custom configuration directory for nerves
+ proper raspberry pi 2 configuration 
+ piface 2 config (on raspberry pi 2) 

This release will __not__:

- ensure security of the bake environment between members
- scavenge automatically (projects need to be scavenged occasionally)
- move to container build model
