Route -app/components/ConvosSlides/addConvoGroup.sj

---
The `AddConvoGroup` component is a core screen in the application responsible for providing the user interface and logic to **manually add a new group** to their saved list by entering a unique group code. It integrates network communication (API), local storage (`AsyncStorage`), and form validation.

---
## 🏗️ Functional Sections

| Section                     | Role                                                                                                                  | Key Functionality                                                                                                                                                                           |
| :-------------------------- | :-------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Initialization & Hooks**  | Sets up the component's state and access to external APIs/services.                                                   | Manages the **`groupCodeInput`** text. Accesses **navigation** (`useNavigation`), **route parameters** (`useRoute`), API calls (`useGetConvoGroup`), and **network status** (`useNetInfo`). |
| **Auto-Load (`useEffect`)** | Handles automatic processing of a group code if it's passed into the screen upon navigation.                          | Automatically calls `loadData()` if a `groupCode` is present in the route parameters AND the device is **connected** to the internet.                                                       |
| **`loadData` Function**     | The central asynchronous function that validates the input, performs API checks, and handles saving to local storage. | Checks for group existence, prevents duplicates, saves the group with a **`downloadTimestamp`**, and updates local storage.                                                                 |
| **User Interface (UI)**     | Renders the visual elements necessary for user interaction.                                                           | Displays the **`<TextInput>`** field and uses the reusable **`<BottomCard>`** for the "Add" button and instructional text.                                                                  |

---
## 🧠 Core Logic: The `loadData` Flow
The `loadData` function ensures a group is valid and not already saved before adding it to the user's local list.
1.  **Load Local Data:** It first calls `getLocalSavedConvoGroupIds()` to retrieve the array of already saved groups. This function is robust and guarantees the data is returned in the **new array-of-objects format** (`[{id, timestamp}, ...]`), handling any legacy data format conversion internally.
2.  **Validation:** It checks if the `groupCode` is empty and displays an alert if it is.
3.  **API Check:** It calls `getConvoGroup(groupCode)` to hit the server and confirm that the group code corresponds to an existing group.
4.  **Duplicate Prevention:**
    * It uses the fetched group's ID (`incomingId`).
    * It calls `groupDataArray.find((groupObject) => groupObject.id === incomingId)` to check if that ID exists in the local array of objects.
    * If found, it alerts the user and halts the process.
5.  **Successful Save:** If the group exists and is not a duplicate:
    * A new object `{id: newGroupId, downloadTimestamp: new Date().toISOString()}` is created.
    * This object is added to the front of the `groupDataArray`.
    * The entire updated array is saved to `AsyncStorage` via `setLocalConvoGroupIds()`.
    * The user is navigated back to the previous screen.
This structure ensures data integrity and a smooth user experience when adding new groups.
