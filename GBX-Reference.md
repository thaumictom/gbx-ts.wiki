### For *.Map.Gbx
* `authorLogin` String - *ManiaPlanet:* login of the map author, *Trackmania®:* 22 character long base 62 string
* `authorNickname` String - *ManiaPlanet:* nickname with formatting, *Trackmania Turbo & Trackmania®:* Uplay username 
* `authorZone` String - zone of the map author divided with `|`
* `authorVersion` Number - **obsolete** feature, always `0`
* `authorExtraInfo` String - **obsolete** feature, always `""`
* `authorScore` Number - **deprecated** feature, used for TrackMania United Stunts mode, always `0`
>
* `authorTime` Number - Author time in ms
* `goldTime` Number - Gold time in ms
* `silverTime` Number - Silver time in ms
* `bronzeTime` Number - Bronze time in ms
> 
* `mapName` String
* `mapNameD` String - the map name deformatted
* `mapStyle` String - **obsolete** feature, empty
* `mapType` String - usually `"Race"`, `Trackmania\Race` in older versions
> 
* `comments` String - map comments
* `cost` Number - copper size or display cost
* `editorMode` Number - 0: Advanced editor, 1: Simple editor, 2: Advanced editor with ghost blocks
> 
* `nbCheckpoints` Number
* `nbLaps` Number - default is `1`, even if not multilap
* `isMultilap` Boolean
> 
* `decoration`
* `decoration.id` String - Mood
* `decoration.collection` String / Number - Environment, use [this table](https://github.com/ThaumicTom/gbx.js/wiki/GBX-Reference#Collection-IDs) for reference or when this value returns a number
* `decoration.author` String - Author of the environment
> 
* `mapInfo` 
* `mapInfo.id` String - Map UID
* `mapInfo.collection` String / Number - Environment, same as `decoration.collection`, except `Stadium256` is `Stadium®`
* `mapInfo.author` String - Same as `authorLogin`
> 
* `titleUID` String - TMStadium, TMValley, TMCanyon, TMLagoon or SMStorm: offical ManiaPlanet titlepacks, TMCE@nadeolabs or TMTurbo@nadeolabs: Trackmania Turbo, \<Name\>@\<Author\> for custom titlepacks and Trackmania: Trackmania®
> 
* `trackType` Number - 0: Race, 1: Platform, 2: Puzzle, 3: Crazy, 4: Shortcut, 5: Stunts, 6: Script
> 
* `lightmapCacheUID` String - 12 character long base 64 string
* `lightmapVersion` Number - 0: Shadows not calculated, 6: TrackMania Turbo / ManiaPlanet 3 calculation engine version, 7: ManiaPlanet 4+ calculation engine version, 8: Trackmania® calculation engine version
> 
* `locked` Boolean - **obsolete** feature, used by Virtual Skipper to lock the map parameters, always false
* `password` String - **obsolete** feature, empty
> 
* `mapOrigin` - **obsolete** feature, used by TrackMania Original
* `mapOrigin.x` String - always `"0.00"`
* `mapOrigin.y` String - always `"0.00"`
* `mapTarget` - **obsolete** feature, used by TrackMania Original
* `mapTarget.x` String - always `"0.00"`
* `mapTarget.y` String - always `"0.00"`
> 
* `xml` String - the entire readable header data in one string, includes embedded locators for signs or horns
>
If the `thumbnail` option is set, else this will not be available:
* `thumbnail` Uint8Array / String - [read more about when what data type applies](https://github.com/ThaumicTom/gbx.js/wiki/API#Thumbnail), the String type is always a base 64 string
* `thumbnailSize` Number - thumbnail size in bytes

### For *.Replay.Gbx
* `authorLogin` String - *ManiaPlanet:* login of the replay author, *Trackmania®:* 22 character long base 62 string
* `authorNickname` String - *ManiaPlanet:* nickname with formatting, *Trackmania Turbo & Trackmania®:* Uplay username 
* `authorZone` String - zone of the replay author divided with `|`
* `authorVersion` Number - **obsolete** feature, always `0`
* `authorExtraInfo` String - **obsolete** feature, always `""`
>
* `driverLogin` String - same as `authorLogin`
* `driverNickName` String - same as `authorNickname`
>
* `time` Number - Replay time in ms
>
* `mapInfo` 
* `mapInfo.id` String - Map UID
* `mapInfo.collection` String / Number - Environment, same as `decoration.collection`, except Stadium256 is Stadium®
* `mapInfo.author` String - Map author, different to the `authorLogin`
> 
* `titleUID` String - TMStadium, TMValley, TMCanyon, TMLagoon or SMStorm: offical ManiaPlanet titlepacks, TMCE@nadeolabs or TMTurbo@nadeolabs: Trackmania Turbo, \<Name\>@\<Author\> for custom titlepacks and Trackmania: Trackmania®

### Collection IDs
The collection ID specifies the maps environment. Taken from [this table](https://wiki.xaseco.org/wiki/Collection_ID).

| Collection       | Number | Text       | Stored as | Included in gbx.js |
|------------------|--------|------------|-----------|:------------------:|
| Desert           | 0      | Speed      | Text      |                    |
| Snow             | 1      | Alpine     | Text      |                    |
| Rally            | 2      | Rally      | Text      |                    |
| Island           | 3      | Island     | Text      |                    |
| Bay              | 4      | Bay        | Text      |                    |
| Coast            | 5      | Coast      | Text      |                    |
| StadiumMP4       | 6      | Stadium    | Text      |         Yes        |
| Basic            | 7      | Basic      | Text      |                    |
| Plain            | 8      | Plain      | Text      |                    |
| Moon             | 9      | Moon       | Text      |                    |
| Toy              | 10     | Toy        | Text      |                    |
| Valley           | 11     |            | Number    |         Yes        |
| Canyon           | 12     |            | Number    |         Yes        |
| Lagoon           | 13     |            | Number    |         Yes        |
| Deprecated_Arena | 14     |            | Number    |                    |
| TMCommon         | 17     |            | Number    |                    |
| Canyon4          | 18     |            | Number    |                    |
| Canyon256        | 19     |            | Number    |                    |
| Valley4          | 20     |            | Number    |                    |
| Valley256        | 21     |            | Number    |                    |
| Lagoon4          | 22     |            | Number    |                    |
| Lagoon256        | 23     |            | Number    |                    |
| Stadium4         | 24     |            | Number    |                    |
| Stadium256       | 25     |            | Number    |         Yes        |
| Stadium          | 26     |            | Number    |         Yes        |
| History          | 100    |            | Number    |                    |
| Society          | 101    |            | Number    |                    |
| Galaxy           | 102    |            | Number    |                    |
| Gothic           | 200    |            | Number    |                    |
| Paris            | 201    |            | Number    |                    |
| Storm            | 202    |            | Number    |                    |
| Cryo             | 203    |            | Number    |                    |
| Meteor           | 204    |            | Number    |                    |
| Meteor4          | 205    |            | Number    |                    |
| Meteor256        | 206    |            | Number    |                    |
| SMCommon         | 299    |            | Number    |                    |
| Vehicles         | 10000  |            | Text      |                    |
| Orbital          | 10001  |            | Number    |                    |
| Actors           | 10002  |            | Number    |                    |
| Common           | 10003  |            | Number    |         Yes        |
| _Unassigned      | -1     | Unassigned | Text      |                    |
