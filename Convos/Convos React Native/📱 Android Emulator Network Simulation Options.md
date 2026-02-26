These settings allow you to accurately simulate various mobile network conditions to test the speed, reliability, and data usage of your application.

---
### 1. 🌐 Network Type (Simulates Speed and Latency)

This is the most critical setting for **speed tests** as it dictates the theoretical maximum speed and inherent delays (latency) of the connection.

| Setting       | Simulation                                  | Typical Speed Test Use Case                                                                                                           |
| ------------- | ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Full**      | High-speed, low-latency connection.         | Testing **peak performance** (e.g., initial app launch on Wi-Fi).                                                                     |
| **4G/LTE**    | Modern, high-speed cellular data.           | Testing streaming, high-quality media downloads, and typical responsive UI performance.                                               |
| **3G**        | Older, moderate-speed cellular data.        | Testing performance for users in areas with poor coverage; simulates **slower initial load**.                                         |
| **GPRS/EDGE** | Very slow, high-latency cellular data (2G). | Testing **worst-case scenarios**; ensuring the app handles zero-speed data transfer gracefully without crashing or perpetual loading. |
| **None**      | No network connection.                      | Testing how the app handles going completely **offline** (e.g., displaying cached data, showing "No Connection" messages).            |

---
### 2. 💪 Signal Strength (Simulates Reliability)

This controls the quality of the connection, impacting effective throughput and introducing **packet loss** and **latency**.

| Setting           | Simulation                                                      | Speed Test Use Case                                                                                           |
| ----------------- | --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **Excellent**     | Perfect, stable signal quality.                                 | Baseline test with ideal cellular conditions.                                                                 |
| **Moderate/Weak** | Unstable signal with increased **latency** and **packet loss**. | Testing app resilience; verifying the app handles momentary data loss and retries without premature timeouts. |
| **None**          | No signal, no connection possible.                              | Test connectivity loss behavior.                                                                              |

---
### 3. 💰 Meter Status (Simulates Data Plan)

This controls whether the device treats the connection as having data limits (capped plan) or not (Wi-Fi/unlimited).

| Setting       | Simulation                               | Speed Test Use Case                                                                                                                         |
| ------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Unmetered** | Treated as Wi-Fi or unlimited data.      | Apps may download larger files or high-resolution media automatically.                                                                      |
| **Metered**   | Treated as a limited cellular data plan. | Testing if your app correctly switches to **low-bandwidth mode** (e.g., downloads lower-res images, defers large updates) to conserve data. |

---
### 4. 🔗 Data Status (Connection State)

This controls the device's current data transfer capability state.

|Setting|Simulation|
|---|---|
|**Connected**|Data transfer is enabled (Normal state).|
|**Connecting**|Device is attempting to establish a data connection.|
|**Suspended**|Data transfer is temporarily halted (e.g., background data is restricted).|

---
### 5. 📞 Voice Status

This setting controls voice call capabilities and is generally **irrelevant** for application data speed testing.

|Setting|Simulation|
|---|---|
|**Home**|Normal voice service available.|
|**Roaming**|Voice service available but using a network outside the home provider.|
|**No Service**|No voice calling capability.|

---
## 🧪 Key Testing Scenarios

|Scenario|Network Type|Signal Strength|Meter Status|Focus|
|---|---|---|---|---|
|**Ideal**|Full|Excellent|Unmetered|Peak performance and fastest load times.|
|**Real-World**|4G/LTE|Moderate|Metered|Typical user experience and data saving features.|
|**Edge Case**|GPRS|Weak|Metered|Graceful failure, timeouts, and ensuring app remains responsive.|
|**Offline**|None|None|N/A|Offline data access and recovery from connectivity loss.|

