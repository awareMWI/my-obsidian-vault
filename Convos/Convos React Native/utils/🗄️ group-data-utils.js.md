This utility file serves as the **Data Access Layer (DAL)** for all local application state related to Convo Groups. Its primary responsibility is managing two distinct types of data stored in `AsyncStorage`: the user's master list of joined groups, and the large cached data required for offline use.

It achieves enhanced stability and readability by integrating with generic storage wrappers (`async-storage-utils`) and file system utilities (`file-download-utils`).

## 🧱 Key Data Structures

This file manages two separate arrays in local storage:

|   |   |   |
|---|---|---|
|**Constant**|**Data Stored**|**Purpose**|
|`CONSTANTS.CONVO_GROUPS_IDS`|Array of small objects: `[{id: '102', downloadTimestamp: '...'}, ...]`|**Master List:** Tracks groups the user has joined and their order (used for sorting the Home Screen display).|
|`CONSTANTS.DOWNLOADED_GROUPS_KEY`|Array of **full, heavy group objects** with nested convos and local file URIs.|**Offline Cache:** The data needed to run the app without network access.|

## ⚙️ Core Persistence Functions

|   |   |   |   |
|---|---|---|---|
|**Function**|**Role**|**Data Key Affected**|**Notes**|
|`getLocalSavedConvoGroupIds`|**Getter:** Retrieves the master list of groups. **Includes migration logic** to convert old array formats (`[1, 2, 3]`) into the new object format.|`CONVO_GROUPS_IDS` (Read/Write on migration)|Ensures the list is always an array of objects for consistent sorting.|
|`setLocalConvoGroupIds`|**Setter:** Saves the new master list of groups (used after joining or leaving a group).|`CONVO_GROUPS_IDS` (Write)||
|`removeIdFromGroupList`|**Specific Removal:** Filters a single group object out of the master list and saves the result.|`CONVO_GROUPS_IDS` (Read/Write)||

## ⬇️ Download and Cache Management

These functions handle the downloading of large files and maintenance of the offline cache.

|   |   |   |   |
|---|---|---|---|
|**Function**|**Role**|**Data Key Affected**|**Notes**|
|`getDownloadedGroups`|Retrieves the array of full group objects from the offline cache.|`DOWNLOADED_GROUPS_KEY` (Read)|Returns `[]` if no groups are downloaded.|
|`downloadGroup`|**Primary Cache Update:** Downloads all images/assets for a group (via `processImagesForGroup`), adds a `downloadedTimestamp`, and saves the updated, full group object to the cache.|`DOWNLOADED_GROUPS_KEY` (Write)|Overwrites the old version of the group if it exists.|
|`removeDownloadedGroup`|**Cache Cleanup:** Removes a single full group object from the cache. Uses type-safe filtering (`String(group.id)`) to prevent ID mismatch errors.|`DOWNLOADED_GROUPS_KEY` (Write)||

## 🛡️ Preload/Setting Flags

|   |   |   |
|---|---|---|
|**Function**|**Role**|**Data Key Affected**|
|`setShouldPreventPreload`|Sets a boolean flag to stop automatic background preloading.|`SHOULD_PREVENT_PRELOAD`|
|`getShouldPreventPreload`|Retrieves the status of the preload prevention flag.|`SHOULD_PREVENT_PRELOAD`|

## 🗑️ Debug/Maintenance

|   |   |
|---|---|
|**Function**|**Role**|
|`clearAllLocalData`|Clears all data from `AsyncStorage`. **(Use with caution!)**|
