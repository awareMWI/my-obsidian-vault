This utility file is responsible for all interaction with the mobile device's local file system (using `expo-file-system`) and manages the caching of images required for offline viewing of Convo Groups.

It isolates complex file system logic, such as directory management and URL-to-local-path translation, from the main application flow.

## 💾 Core Functions

|   |   |   |
|---|---|---|
|**Function**|**Role**|**Details**|
|`ensureImageDirectory`|**Helper:** Ensures the dedicated image cache directory (`FileSystem.documentDirectory/images`) exists before any download attempt.|Prevents download failures due to missing directories.|
|`downloadImage`|Downloads an image from a remote `imageUrl` and saves it to the local cache directory.|Returns the local `uri` path where the image is stored, replacing the original remote URL in the group data.|
|`processImagesForGroup`|**Primary Processor:** Recursively traverses a full Convo Group object, targeting all `image.url` fields in the main group, convos, and nested slides.|This function is crucial for deep caching. It replaces all remote URLs with local file URIs, preparing the group for safe local storage via `downloadGroup`.|

## 🔗 Internal Structure

- **`IMAGES_DIRECTORY`**: Constant defining the fixed local path where all downloaded assets are stored.
    
- **Deep Traversal**: `processImagesForGroup` ensures that images embedded deep within the group structure (Group Image, Convo Images, and Slide Images) are all processed and saved locally.