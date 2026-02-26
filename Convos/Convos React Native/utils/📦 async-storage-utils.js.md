This file provides a **generic, reliable interface** for interacting with `AsyncStorage` across the application. It acts as a necessary abstraction layer to ensure consistent data formatting (JSON parsing/stringifying) and robust error handling for every storage operation.

By centralizing the storage logic here, the rest of the application (like `group-data-utils.js`) can focus solely on business logic without worrying about repetitive `try...catch` blocks or `JSON.parse` failures.

## 🛡️ Core Wrapper Functions

|   |   |   |
|---|---|---|
|**Function**|**Role**|**Details**|
|`getStoredItem(key)`|**Safe Retrieval & Parsing**|Retrieves a string from `AsyncStorage` and attempts to parse it as JSON. Returns the parsed data (Object/Array), the raw string (if parsing fails), or `null` (if key is empty or error occurs).|
|`setStoredItem(key, value)`|**Safe Serialization & Storage**|Automatically converts the `value` (Object/Array) into a JSON string using `JSON.stringify` before storing it. Handles and logs errors during the set operation.|

## 🌟 Benefits of this Utility

- **Error Prevention:** Eliminates repeated `try...catch` blocks throughout the codebase for simple read/write operations.
    
- **JSON Handling:** Guarantees that all complex data (Objects, Arrays) are correctly serialized before saving and deserialized immediately after retrieval.
    
- **Data Integrity:** Includes basic data validation within `getStoredItem` to handle cases where stored data might be corrupted (e.g., if it's not valid JSON).