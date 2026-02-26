This file defines the primary entry point and dashboard for the user, displaying the list of joined conversation groups in a carousel format. It is responsible for managing the local data synchronization, network status checks, and data presentation logic.

## 🎯 Role and Goal

The primary role of the `HomeScreen` is to:

1. Load the user's saved list of groups (`convo_groups_ids`).
    
2. Sort the groups by the most recently added (`downloadTimestamp`).
    
3. Synchronize the local list with the server, ensuring offline groups are up-to-date.
    
4. Handle UI interactions (selecting a group, leaving a group, downloading/sharing groups).
    

## 🔄 Data Flow (Lifecycle)

The core data flow is handled by the `useEffect` hooks and the central `loadData` function:

1. **Mount/Focus:** The main `useEffect` triggers `loadData` whenever the screen is focused (`useIsFocused`) or the network connection status changes (`isConnected`).
    
2. **`loadData` (Decision Tree):**
    
    - Checks `isConnected`: If offline, it falls back to `handleNoConnection` (loads cached groups).
        
    - Checks `hasIds`: If no groups are saved, it calls `handleNoGroups` (resets state).
        
    - **Main Path:** Calls `fetchGroups` with the local ID list (`convoGroupsIds`).
        
3. **`fetchGroups` (Sync & Sort):**
    
    - Sorts the local ID objects by `downloadTimestamp` (newest first).
        
    - Calls API (`useGetConvoGroups`) with the sorted IDs.
        
    - Re-sorts the server's response (`data`) to match the requested order (`finalSortedGroups`).
        
    - Iterates through `finalSortedGroups` and calls `shouldRedownloadGroup` to update local cache if needed.
        
    - Updates the display via `setGroups(finalSortedGroups)`.
        

## 🔑 Key Functions

|   |   |   |
|---|---|---|
|**Function**|**Purpose**|**Data Affected**|
|`loadData` (Callback)|Orchestrates the entire data retrieval process, handling network status and initialization flow.|`groups`|
|`fetchGroups`|Fetches group data from the server, ensures correct **newest-first sorting**, and manages local cache updates (`downloadGroup`).|`groups`, `AsyncStorage` (cache)|
|`leaveGroup`|**Removes the active group.** Filters the ID list (`convoGroupsIds`) and removes the full data from the downloaded cache (`removeDownloadedGroup`).|`AsyncStorage` (`convo_groups_ids`, `downloaded_groups`)|
|`handleDownloadGroup`|Initiates the download of the `currentActiveGroup` and updates the local cache.|`AsyncStorage` (cache)|
|`removeCurrentDownloadedGroup`|Removes the offline data for the current group without removing it from the user's joined list.|`AsyncStorage` (cache)|

## ⚙️ State Variables

|   |   |
|---|---|
|**State**|**Role**|
|`groups`|Array of full group objects currently displayed in the carousel.|
|`activeSlideIndex`|Index of the group currently visible and active in the carousel.|
|`downloading`|Boolean flag to show loading spinner on the download button.|
|`isCurrentGroupDownloaded`|Boolean indicating if the active group is present in the local cache.|
|`currentActiveGroup` (Memoized)|The full group object being viewed (derived from `groups[activeSlideIndex]`).|

## 🔗 Dependencies

The component relies heavily on several custom hooks and utilities:

- **Networking:** `useNetInfo`, `useGetConvoGroups`, `useTrackConvoGroup`
    
- **Navigation:** `useNavigation`, `useIsFocused`
    
- **Local Storage/Cache:** All utilities imported from `group-data-utils` (`getLocalSavedConvoGroupIds`, `downloadGroup`, `removeDownloadedGroup`, etc.)
    
- **UI Components:** `GroupCarousel`, `CarouselHeader`, `BottomCardController`
