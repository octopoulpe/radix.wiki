### Cycle d'un artefact :
```
SCM -> POOL -> DRAWER |-> HAND (L/R) |-> BADGUY |-> SCM
                      |              |-> PLAYER |
                      |
                      |-> STASH -> DRAWER
```

***

### Hand -> (Player|Badguy) phase :
1. APPLY artifact.effect to Player|Badguy
2. GIVE artifact.cycleCost/badguy.distanceFromPlayer CYCLES to badguys
3. DECREMENT artifact.durability
4. RECYCLE artifact IF artifact.durability has dropped to 0

***
