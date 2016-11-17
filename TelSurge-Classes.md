# Surgery

## Description:
A Surgery is the root object in TelSurge. Each party (device) has a copy of the Surgery in which they are participating. Clients send a data packet to the master containing a copy of their Surgery object and the master merges it with its own. Similarly, the master will send each client a copy of its Surgery object and each client will merge it with its own. This keeps every copy of the Surgery up-to-date.

## Properties:
#### [[OmniPosition|OmniPosition]] _InControlPosition_
The OmniPosition of the user that is currently in control of the robot.
#### [[User|User]] _Master_
The user that is setup to be master in the surgery. This is set when the "Initialize" button is pressed with the "Set as Master" checkbox checked. There can only be one master in a surgery.
#### List([[User|User]]) _ConnectedClients_
The list of users connected in the surgery other than the master.
#### [[User|User]] _UserInControl_
The user that is currently in control of the robot.

## Functions
#### [[Surgery|Surgery]] _Surgery()_
Creates a new Surgery object. Defaults ConnectedClients to an empty list.
#### void _Merge(Surgery, IsInControl, IsMaster)_
Handles merging a received Surgery object with its own. This keeps all copies of a Surgery up-to-date across all connected devices.