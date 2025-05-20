# Things to note before you start

##  Door could only be placed at `blocked` plug / gate.

* By `blocked`, it means the 2 adjacent zones are not connected, but there's a blocked plug / gate between them.
* You'll need to ensure this. Otherwise, LevelGen will cry.

## Door Interaction

To interact with (open, close, unlock, lock) door added by this plugin, use warden events at the bottom of this page.

## Setup your `ComplexResourceSetDatablock` properly

Make sure the following fields (gate-related prefab) are field with proper value (you could just copy-paste from other dbs).
```
"SmallSecurityGates": [...],
"SmallApexGates": [...],
"SmallBulkheadGates": [...],
"SmallMainPathBulkheadGates": [...],

// and similar fields for Medium, Large gate
```

# Correct the generated `Template.json`

In the generated template file, look for `CustomText: null`, and replace `null` with 0, empty string or an actual message string.

# Template With detailed explanation:
```
{
    "MainLevelLayout": 0,
    "Definitions": [
        {
            // Name of the door, used to interact via warden event
            // Make sure each added door has a unique name
            "WorldEventObjectFilter": "FC1", 
            "DimensionIndex": "Reality",

            // Specify where you want to add the new door,
            // Door direction: From -> To
            "From": {
                "Layer": "MainLayer",
                "LocalIndex": "Zone_2",
                "AreaIndex": 0 // 0 -> area_a, 1 -> area_b etc...
            },

            // if there're multiple doors (either built or blocked) connecting the 2 areas, 
            // you'll need to specify which door exactly you want to setup as door.
            // You'll need to do some trial-and-error to find the door you want to setup
            "FromDoorIndex": 0,
            "To": {
                "Layer": "MainLayer",
                "LocalIndex": "Zone_3",
                "AreaIndex": 0
            },

            // Door setting,
            // Mostly same as in LevelLayoutDataBlock
            "Setting": {
                "EventsOnEnter": [],
                "EventsOnApproachDoor": [],
                "EventsOnUnlockDoor": [],
                "EventsOnOpenDoor": [],
                "EventsOnDoorScanStart": [],
                "EventsOnDoorScanDone": [],
                "ProgressionPuzzleToEnter": {
                    "PuzzleType": 3,
                    "CustomText": "HEllO IM LOCKED",
                    "PlacementCount": 1,
                    "ZonePlacementData": [
                        {
                            // Yes, you can place keycard across dimension / layer
                            "DimensionIndex": "Reality",
                            "LayerType": "MainLayer",
                            "LocalIndex": "Zone_0",
                            "Weights": {
                                "Start": 0,
                                "Middle": 1,
                                "End": 0
                            }
                        }
                    ]
                },
                "ChainedPuzzleToEnter": 14,
                "IsCheckpointDoor": false,
                "PlayScannerVoiceAudio": true,

                // Acceptable value:
                // Security: normal sec-door
                // Apex: apex door
                // Bulkhead: old bulkhead door (as in pre-R6)
                // Bulkhead_Main: new main bulkhead door introduced in R6
                "SecurityGateToEnter": "Bulkhead",
                
                // bloody door setting
                "ActiveEnemyWave": {
                    "HasActiveEnemyWave": true,
                    "EnemyGroupInfrontOfDoor": 31,
                    "EnemyGroupInArea": 32,
                    "EnemyGroupsInArea": 1
                }
            }
        }
    ]
}
```

# Warden events to interact with the door
```
{
  // Acceptable value of "Type"
  // 900 - open 
  // 901 - unlock
  // 902 - close
  // 903 - lock
  "Type": 900, 
  "WorldEventObjectFilter": "FC-1" // name of the door
} 
```