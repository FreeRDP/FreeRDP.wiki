This page collects migration notes to port your code from FreeRDP 2 to FreeRDP 3.

# Deprecated fields 
## In `rdpSettings`

* After #8046 replace your usage of `RdpKeyFile` And `RdpKeyContent` by `PrivateKeyFile` and `PrivateKeyContent`

## In `rdpContext`

## In `rdpRdp`

## In `POINTER_COLOR_UPDATE`

`xPos` has been renamed to `hotSpotX` and `yPos` has been renamed to `hotSpotY`;