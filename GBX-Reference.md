## Header-data 
From the `metadata` object
* `authorLogin` String
* `authorNickname` String
* `authorZone` String
* `authorVersion` Number
* `authorExtraInfo` String
* `authorScore` Number
>
* `authorTime` Number
* `goldTime` Number
* `silverTime` Number
* `bronzeTime` Number
> 
* `decoration`
* `decoration.id` String 
* `decoration.collection` String 
* `decoration.author` String
> 
* `mapInfo` 
* `mapInfo.id` String
* `mapInfo.collection` String
* `mapInfo.author` String
> 
* `titleUID` String
> 
* `lightmapCacheUID` String
* `lightmapVersion` Number
> 
* `comments` String
* `cost` Number
* `editorMode` Number
> 
* `mapName` String | Map name
* `mapNameD` String | Map name deformatted
* `mapStyle` String
* `mapType` String
> 
* `nbCheckpoints` Number
* `nbLaps` Number
* `isMultilap` Boolean
> 
* `locked` Boolean
* `password` String
> 
* `thumbnail` Uint8Array
* `thumbnailSize` Number
> 
* `trackType` Number | 0: Race, 1: Platform, 2: Puzzle, 3: Crazy, 4: Shortcut, 5: Stunts, 6: Script
> 
* `mapOrigin` 
* `mapOrigin.x` String
* `mapOrigin.y` String
* `mapTarget`
* `mapTarget.x` String
* `mapTarget.y` String
> 
* `xml` String

# Methods
* `readGbx(Uint8Array)`
* `deformat(String)`
* `toBase64(Uint8Array)`