## For *.Map.Gbx
<table>
<thead>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th colspan="2">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">authorLogin</td>
    <td rowspan="3">String</td>
    <td>Maniaplanet</td>
    <td>Login of the map author</td>
  </tr>
  <tr>
    <td>Trackmania Turbo</td>
    <td>24 character long base 64 string</td>
  </tr>
  <tr>
    <td>Trackmania®</td>
    <td>22 character long base 62 string</td>
  </tr>
  <tr>
    <td rowspan="3">authorNickname</td>
    <td rowspan="3">String</td>
    <td>Maniaplanet</td>
    <td>Nickname with formatting</td>
  </tr>
  <tr>
    <td>Trackmania Turbo</td>
    <td rowspan="2">Uplay username</td>
  </tr>
  <tr>
    <td>Trackmania®</td>
  </tr>
  <tr>
    <td>authorZone</td>
    <td>String</td>
    <td colspan="2">Zone of the author divided with |</td>
  </tr>
  <tr>
    <td>authorVersion</td>
    <td>Number</td>
    <td>Obsolete</td>
    <td>Always 0</td>
  </tr>
  <tr>
    <td>authorExtraInfo</td>
    <td>String</td>
    <td>Obsolete</td>
    <td>Empty</td>
  </tr>
  <tr>
    <td>authorScore</td>
    <td>Number</td>
    <td>Deprecated</td>
    <td>For Trackmania United only</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>authorTime</td>
    <td>Number</td>
    <td colspan="2">Author time in ms</td>
  </tr>
  <tr>
    <td>goldTime</td>
    <td>Number</td>
    <td colspan="2">Gold time in ms</td>
  </tr>
  <tr>
    <td>silverTime</td>
    <td>Number</td>
    <td colspan="2">Silver time in ms</td>
  </tr>
  <tr>
    <td>bronzeTime</td>
    <td>Number</td>
    <td colspan="2">Bronze time in ms</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>mapName</td>
    <td>String</td>
    <td colspan="2">Map name</td>
  </tr>
  <tr>
    <td>mapStyle</td>
    <td>String</td>
    <td>Obsolete</td>
    <td>Empty</td>
  </tr>
  <tr>
    <td>mapType</td>
    <td>String</td>
    <td colspan="2">Usually "Race" or "Trackmania\Race" in older versions<br>(better documentation required)</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>comments</td>
    <td>String</td>
    <td colspan="2">Map comments</td>
  </tr>
  <tr>
    <td>cost</td>
    <td>Number</td>
    <td colspan="2">Copper size / Display cost</td>
  </tr>
  <tr>
    <td rowspan="3">editorMode</td>
    <td rowspan="3">Number</td>
    <td>0</td>
    <td>Advanced editor</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Simple editor</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Advanced editor with ghost blocks</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>nbCheckpoints</td>
    <td>Number</td>
    <td colspan="2">Amount of checkpoints</td>
  </tr>
  <tr>
    <td>nbLaps</td>
    <td>Number</td>
    <td colspan="2">Amount of laps</td>
  </tr>
  <tr>
    <td>isMultilap</td>
    <td>Boolean</td>
    <td colspan="2">Whether map is multilap</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>decoration</td>
    <td colspan="3">Object</td>
  </tr>
  <tr>
    <td>decoration.id</td>
    <td>String</td>
    <td colspan="2">Mood of the map but in e.g. Day48 format</td>
  </tr>
  <tr>
    <td rowspan="2">decoration.collection</td>
    <td>String</td>
    <td colspan="2">Map environment</td>
  </tr>
  <tr>
    <td>Number</td>
    <td colspan="2">Not implemented map, use <a href="#collection-ids">this table</a> for reference</td>
  </tr>
  <tr>
    <td>decoration.author</td>
    <td>String</td>
    <td colspan="2">Author of the environment</td>
  </tr>
  <tr>
    <td>mapInfo</td>
    <td colspan="3">Object</td>
  </tr>
  <tr>
    <td>mapInfo.id</td>
    <td>String</td>
    <td colspan="2">Map UID</td>
  </tr>
  <tr>
    <td rowspan="2">mapInfo.collection</td>
    <td>String</td>
    <td colspan="2">Map environment</td>
  </tr>
  <tr>
    <td>Number</td>
    <td colspan="2">Not implemented map, use <a href="#collection-ids">this table</a> for reference</td>
  </tr>
  <tr>
    <td>mapInfo.author</td>
    <td>String</td>
    <td colspan="2">Map author (same as authorLogin)</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>titleUID</td>
    <td>String</td>
    <td colspan="2">TMStadium, TMValley, TMCanyon, TMLagoon or SMStorm: offical ManiaPlanet titlepacks, <br>TMCE@nadeolabs or TMTurbo@nadeolabs: Trackmania Turbo, <br>(name)@(author) for custom titlepacks and Trackmania: Trackmania®</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td rowspan="7">trackType</td>
    <td rowspan="7">Number</td>
    <td>0</td>
    <td>Race</td>
  </tr>
  <tr>
    <td>1</td>
    <td>Platform</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Puzzle</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Crazy</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Shortcut</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Stunts</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Script</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>lightmapCacheUID</td>
    <td>String</td>
    <td colspan="2">12 character long base 64 string</td>
  </tr>
  <tr>
    <td rowspan="4">lightmapVersion</td>
    <td rowspan="4">Number</td>
    <td>0</td>
    <td>Shadows not calculated</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Trackmania Turbo or Maniaplanet 3 calculation engine version</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Maniaplanet 4+ calculation engine version</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Trackmania® calculation engine version</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>locked</td>
    <td>Boolean</td>
    <td>Obsolete</td>
    <td>Virtual Skipper feature to lock the map parameters, always false</td>
  </tr>
  <tr>
    <td>password</td>
    <td>String</td>
    <td>Obsolete</td>
    <td>Empty</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>mapOrigin</td>
    <td colspan="3">Object</td>
  </tr>
  <tr>
    <td>mapOrigin.x</td>
    <td rowspan="2">String</td>
    <td rowspan="2">Obsolete</td>
    <td rowspan="2">Trackmania Original feature, always "0.00"</td>
  </tr>
  <tr>
    <td>mapOrigin.y</td>
  </tr>
  <tr>
    <td>mapTarget</td>
    <td colspan="3">Object</td>
  </tr>
  <tr>
    <td>mapTarget.x</td>
    <td rowspan="2">String</td>
    <td rowspan="2">Obsolete</td>
    <td rowspan="2">Trackmania Original feature, always "0.00"</td>
  </tr>
  <tr>
    <td>mapTarget.y</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>xml</td>
    <td>String</td>
    <td colspan="2">The entire readable header data in one string, includes embedded locators for signs or horns</td>
  </tr>
</tbody>
</table>

### gbx.js exclusive data points

<table>
<tbody>
  <tr>
    <td>mapNameD</td>
    <td>String</td>
    <td colspan="2">Map name deformatted</td>
  </tr>
  <tr>
    <td>isSimpleEdtior</td>
    <td>Boolean</td>
    <td colspan="2">Whether map was built in Simple Editor</td>
  </tr>
  <tr>
    <td>hasGhostBlocks</td>
    <td>Boolean</td>
    <td colspan="2">Whether map has Ghost Blocks</td>
  </tr>
  <tr>
    <td rowspan="2">thumbnail</td>
    <td>Uint8Array</td>
    <td>(thumbnail: true)</td>
    <td>Thumbnail stored as Uint8Array</td>
  </tr>
  <tr>
    <td>String</td>
    <td>(thumbnail: "base64")</td>
    <td>Thumbnail stored as base 64 string</td>
  </tr>
  <tr>
    <td>thumbnailSize</td>
    <td>Number</td>
    <td colspan="2">Requires thumbnail option to not be false, thumbnail size in bytes</td>
  </tr>
</tbody>
</table>

## For *.Replay.Gbx
<table>
<thead>
  <tr>
    <th>Name</th>
    <th>Type</th>
    <th colspan="2">Description</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="3">authorLogin</td>
    <td rowspan="3">String</td>
    <td>Maniaplanet</td>
    <td>Login of the map author</td>
  </tr>
  <tr>
    <td>Trackmania Turbo</td>
    <td>24 character long base 64 string</td>
  </tr>
  <tr>
    <td>Trackmania®</td>
    <td>22 character long base 62 string</td>
  </tr>
  <tr>
    <td rowspan="3">authorNickname</td>
    <td rowspan="3">String<br></td>
    <td>Maniaplanet<br></td>
    <td>Nickname with formatting</td>
  </tr>
  <tr>
    <td>Trackmania Turbo</td>
    <td rowspan="2">Uplay username</td>
  </tr>
  <tr>
    <td>Trackmania®</td>
  </tr>
  <tr>
    <td>authorZone</td>
    <td>String</td>
    <td colspan="2">Zone of the author divided with |</td>
  </tr>
  <tr>
    <td>authorVersion</td>
    <td>Number</td>
    <td>Obsolete</td>
    <td>always 0</td>
  </tr>
  <tr>
    <td>authorExtraInfo</td>
    <td>String</td>
    <td>Obsolete</td>
    <td>always ""</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>driverLogin</td>
    <td>String</td>
    <td colspan="2">Realistically, same as `authorLogin`</td>
  </tr>
  <tr>
    <td>driverNickname</td>
    <td>String</td>
    <td colspan="2">Realistically, same as `authorNickname`</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>time</td>
    <td>Number</td>
    <td colspan="2">Replay time in ms</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>mapInfo</td>
    <td colspan="3">Object</td>
  </tr>
  <tr>
    <td>mapInfo.id</td>
    <td>String</td>
    <td colspan="2">Map UID</td>
  </tr>
  <tr>
    <td rowspan="2">mapInfo.collection</td>
    <td>String</td>
    <td colspan="2">Map environment</td>
  </tr>
  <tr>
    <td>Number</td>
    <td colspan="2">Map environment</td>
  </tr>
  <tr>
    <td>mapInfo.author</td>
    <td>String</td>
    <td colspan="2">Map author (same as authorLogin)</td>
  </tr>
  <tr>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>titleUID</td>
    <td>String</td>
    <td colspan="2">TMStadium, TMValley, TMCanyon, TMLagoon or SMStorm: offical ManiaPlanet titlepacks,<br>TMCE@nadeolabs or TMTurbo@nadeolabs: Trackmania Turbo,<br>(name)@(author) for custom titlepacks and Trackmania: Trackmania®</td>
  </tr>
</tbody>
</table>

## Collection IDs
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
