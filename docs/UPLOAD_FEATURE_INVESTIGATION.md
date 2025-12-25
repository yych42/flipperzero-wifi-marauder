# WiFi Upload Feature Investigation Report

## Executive Summary

This document outlines the changes required to add a "WiFi Upload" feature to the Flipper Zero WiFi Marauder app. The feature will allow users to connect to a mobile hotspot and upload captured PCAP/PMKID files to a remote server for Hashcat processing.

**Key Finding**: The Flipper Zero itself has **no WiFi capability**. All WiFi operations (including the upload) must be performed by the ESP32 Marauder dev board. This means firmware changes to the ESP32 are **required**.

---

## 1. Repository Changes (Flipper Zero FAP)

### 1.1 Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    FLIPPER ZERO (FAP)                            │
│  - User Interface (menus, text input, console)                  │
│  - File storage (SD card: /ext/apps_data/marauder/pcaps/)       │
│  - UART communication with ESP32 @ 115200 baud                  │
│  - NO WiFi capability                                            │
└─────────────────────────────────────────────────────────────────┘
                              │ UART
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ESP32 MARAUDER BOARD                          │
│  - WiFi operations (scan, sniff, attack, join)                  │
│  - PCAP data capture and streaming                              │
│  - Command execution                                             │
│  - ** UPLOAD FUNCTIONALITY MUST BE ADDED HERE **                │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 New Files to Create

| File | Purpose |
|------|---------|
| `scenes/wifi_marauder_scene_upload_options.c` | Upload menu scene (select file, enter hotspot credentials, server URL) |
| `scenes/wifi_marauder_scene_upload_progress.c` | Upload progress/status display |
| `wifi_marauder_upload.c/h` | Upload configuration and helper functions |

### 1.3 Files to Modify

| File | Changes Required |
|------|------------------|
| `wifi_marauder_app_i.h:30` | Increment `NUM_MENU_ITEMS` from 31 to 32+ |
| `wifi_marauder_app_i.h:54-118` | Add upload-related fields to `WifiMarauderApp` struct |
| `scenes/wifi_marauder_scene_start.c:27-246` | Add new "Upload Capture" menu item |
| `scenes/wifi_marauder_scene_config.h` | Add new scene enums |
| `wifi_marauder_custom_event.h` | Add upload-related event types |
| `application.fam` | Update version number |

### 1.4 App Structure Additions

```c
// New fields for WifiMarauderApp struct (wifi_marauder_app_i.h)
struct WifiMarauderApp {
    // ... existing fields ...

    // Upload feature
    char upload_hotspot_ssid[64];
    char upload_hotspot_password[64];
    char upload_server_url[256];
    char upload_api_key[128];
    char* selected_pcap_file;
    bool upload_in_progress;
};
```

### 1.5 New Menu Item Structure

```c
// Add to items[] array in wifi_marauder_scene_start.c
{"Upload Capture",
 {"select file", "configure", "saved hotspot"},
 3,
 {"upload -f", "upload -c", "upload -s"},
 INPUT_ARGS,
 FOCUS_CONSOLE_END,
 NO_TIP},
```

### 1.6 User Flow Design

```
Main Menu
    └── "Upload Capture"
            ├── "Select File" → File browser (pcaps folder)
            ├── "Configure" → Settings submenu
            │       ├── Hotspot SSID (text input)
            │       ├── Hotspot Password (text input)
            │       ├── Server URL (text input)
            │       └── API Key (text input)
            └── "Upload Now" → Progress scene
                    ├── Connecting to hotspot...
                    ├── Uploading file...
                    ├── Processing...
                    └── Result (success/hash found/error)
```

### 1.7 Configuration Storage

Create new settings files:
```
/ext/apps_data/marauder/upload_config.json
```

Example content:
```json
{
    "hotspot_ssid": "iPhone-Hotspot",
    "hotspot_password": "password123",
    "server_url": "https://hashcat-api.example.com",
    "api_key": "your-api-key"
}
```

---

## 2. ESP32 Marauder Firmware Changes

### 2.1 Required New Commands

The ESP32 Marauder firmware needs new CLI commands. These must be implemented in the **ESP32Marauder** repository (https://github.com/justcallmekoko/ESP32Marauder).

| Command | Description |
|---------|-------------|
| `upload -f <filename> -u <url> -k <apikey>` | Upload file from ESP32 SD/SPIFFS to server |
| `upload -c <ssid> <password> <url> <apikey>` | Configure upload settings |
| `upload -s` | Use saved upload configuration |
| `upload -t` | Test connection to server |

### 2.2 Firmware Implementation Requirements

#### New Files (in ESP32Marauder):
```
WiFiUpload.cpp / WiFiUpload.h
```

#### Implementation Steps:

1. **WiFi Client Mode**: Use ESP32's WiFi.begin() to connect to hotspot
2. **HTTP Client**: Use HTTPClient library for POST requests
3. **File Reading**: Read PCAP from SPIFFS/SD
4. **Multipart Upload**: Send file as multipart/form-data
5. **Response Parsing**: Handle JSON response from server

#### Sample Pseudocode:
```cpp
class WiFiUpload {
public:
    bool connectToHotspot(const char* ssid, const char* password);
    bool uploadFile(const char* filepath, const char* url, const char* apiKey);
    String getLastResponse();

private:
    HTTPClient http;
    WiFiClient client;
};

// Command handler
void CommandLine::handleUpload(String args) {
    if (args.startsWith("-f ")) {
        // Parse filename, url, apikey
        WiFiUpload uploader;
        if (uploader.connectToHotspot(ssid, password)) {
            if (uploader.uploadFile(filename, url, apiKey)) {
                Serial.println(uploader.getLastResponse());
            }
        }
    }
}
```

### 2.3 Data Flow for Upload

```
1. FAP sends: "upload -f sniffpmkid_0.pcap -u https://api.example.com/upload -k abc123\n"
          │
          ▼ UART
2. ESP32 receives command, parses arguments

3. ESP32 connects to hotspot (already configured or from command)

4. ESP32 reads PCAP file from internal storage
   Note: File must first be transferred from Flipper SD to ESP32
   OR use a new command flow where Flipper streams the file

5. ESP32 sends HTTP POST with file

6. ESP32 receives response, sends to Flipper:
   "[UPLOAD/OK] Hash cracked: password123\n"
   or
   "[UPLOAD/PENDING] Job ID: abc123, check status at...\n"
   or
   "[UPLOAD/ERROR] Connection failed\n"
```

### 2.4 Alternative: Stream File from Flipper

Since PCAP files are stored on Flipper's SD card, we need a way to get them to the ESP32:

**Option A: File Transfer Protocol**
- New command: `receive -f <filename> -s <size>`
- FAP reads file and streams via UART
- ESP32 saves to SPIFFS, then uploads

**Option B: Direct Streaming Upload**
- ESP32 connects to WiFi and opens HTTP connection
- FAP streams file content via UART
- ESP32 forwards directly to HTTP POST body
- More memory-efficient, no local storage needed

Recommended: **Option B** for memory efficiency.

---

## 3. Server-Side API Design

### 3.1 API Endpoints

#### POST /api/v1/upload
Upload a PCAP file for processing.

**Request:**
```http
POST /api/v1/upload HTTP/1.1
Host: hashcat-api.example.com
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary
Authorization: Bearer <api_key>

------WebKitFormBoundary
Content-Disposition: form-data; name="file"; filename="sniffpmkid_0.pcap"
Content-Type: application/octet-stream

<binary pcap data>
------WebKitFormBoundary
Content-Disposition: form-data; name="capture_type"

pmkid
------WebKitFormBoundary--
```

**Response (Success):**
```json
{
    "status": "accepted",
    "job_id": "job_abc123xyz",
    "message": "File uploaded successfully",
    "estimated_time": "5-30 minutes depending on complexity",
    "status_url": "/api/v1/jobs/job_abc123xyz"
}
```

**Response (Error):**
```json
{
    "status": "error",
    "error_code": "INVALID_PCAP",
    "message": "No valid PMKID found in capture file"
}
```

#### GET /api/v1/jobs/{job_id}
Check status of a processing job.

**Response (Processing):**
```json
{
    "status": "processing",
    "job_id": "job_abc123xyz",
    "progress": 45,
    "started_at": "2025-01-15T10:30:00Z",
    "message": "Testing passwords from wordlist..."
}
```

**Response (Completed - Success):**
```json
{
    "status": "completed",
    "job_id": "job_abc123xyz",
    "result": "cracked",
    "network_ssid": "TargetNetwork",
    "password": "password123",
    "completed_at": "2025-01-15T10:35:42Z",
    "attempts": 1453267
}
```

**Response (Completed - Not Found):**
```json
{
    "status": "completed",
    "job_id": "job_abc123xyz",
    "result": "not_found",
    "network_ssid": "TargetNetwork",
    "message": "Password not found in wordlist",
    "completed_at": "2025-01-15T11:30:00Z",
    "attempts": 14344391
}
```

#### POST /api/v1/auth/validate
Validate API key (for connection testing).

**Request:**
```json
{
    "api_key": "your-api-key"
}
```

**Response:**
```json
{
    "valid": true,
    "remaining_credits": 100,
    "plan": "basic"
}
```

### 3.2 Simplified Response for ESP32

For constrained devices, provide a compact response format:

```
GET /api/v1/jobs/{job_id}?format=compact
```

**Response:**
```
OK:cracked:password123
```
or
```
PENDING:45:testing wordlist
```
or
```
ERROR:not_found
```

### 3.3 Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `AUTH_FAILED` | 401 | Invalid or missing API key |
| `RATE_LIMITED` | 429 | Too many requests |
| `INVALID_PCAP` | 400 | File is not a valid PCAP |
| `NO_PMKID` | 400 | No PMKID hash found in capture |
| `FILE_TOO_LARGE` | 413 | File exceeds size limit |
| `SERVER_ERROR` | 500 | Internal server error |
| `QUOTA_EXCEEDED` | 402 | User credits exhausted |

### 3.4 Server Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      API Gateway                                 │
│  - Rate limiting                                                │
│  - API key validation                                           │
│  - Request routing                                              │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Upload Service                              │
│  - Validate PCAP format                                         │
│  - Extract PMKID/handshake                                      │
│  - Queue job for processing                                     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Job Queue (Redis/RabbitMQ)                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Worker Service                              │
│  - Pull jobs from queue                                         │
│  - Run Hashcat with GPU acceleration                            │
│  - Update job status                                            │
│  - Store results                                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Database (PostgreSQL)                       │
│  - Jobs table                                                   │
│  - Users/API keys table                                         │
│  - Results table                                                │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Implementation Phases

### Phase 1: Server Setup
1. Create REST API with upload endpoint
2. Implement PCAP validation
3. Set up Hashcat worker queue
4. Create job status endpoint

### Phase 2: ESP32 Firmware
1. Fork ESP32Marauder repository
2. Add WiFi client connection command
3. Implement HTTP upload functionality
4. Add UART streaming protocol for file transfer
5. Handle upload responses

### Phase 3: Flipper FAP
1. Add upload menu item
2. Create configuration scene (hotspot, server URL, API key)
3. Implement file browser for PCAP selection
4. Add upload progress scene
5. Implement UART file streaming to ESP32
6. Parse and display upload results

### Phase 4: Integration & Testing
1. End-to-end testing with real hotspot
2. Error handling and retry logic
3. UI polish and user feedback

---

## 5. Security Considerations

1. **API Key Storage**: Store encrypted on Flipper SD, not in plaintext
2. **HTTPS Required**: Server must use TLS for all communication
3. **Rate Limiting**: Prevent abuse of the cracking service
4. **Data Retention**: Auto-delete uploaded files after processing
5. **Authentication**: Consider OAuth or API key with per-user quotas

---

## 6. Files Reference

### Key Existing Files:

| File | Purpose | Relevant Lines |
|------|---------|----------------|
| `wifi_marauder_app_i.h` | App struct, folder paths | 35-46, 54-118 |
| `scenes/wifi_marauder_scene_start.c` | Main menu definition | 27-246 |
| `scenes/wifi_marauder_scene_sniffpmkid_options.c` | PMKID submenu | 1-117 |
| `scenes/wifi_marauder_scene_console_output.c` | Command output, file saving | 74-211 |
| `wifi_marauder_uart.c` | UART communication | 43-137 |
| `file/sequential_file.c` | File naming for captures | 1-46 |

### PCAP Storage Location:
```
/ext/apps_data/marauder/pcaps/
├── sniffpmkid_0.pcap
├── sniffpmkid_1.pcap
├── sniffbeacon_0.pcap
└── ...
```

---

## 7. Existing "Join WiFi" Capability

The existing "Join WiFi" command (menu item 6 at line 64-70 of `wifi_marauder_scene_start.c`) demonstrates that the ESP32 Marauder firmware already supports connecting to WiFi networks:

```c
{"Join WiFi",
 {"new", "saved"},
 2,
 {"join -a <index> -p <password>", "join -s"},
 INPUT_ARGS,
 FOCUS_CONSOLE_END,
 NO_TIP},
```

This can be leveraged for the upload feature - we just need to add the HTTP POST capability to the firmware.

---

## 8. Conclusion

Implementing this feature requires coordinated changes across three components:

| Component | Effort | Complexity |
|-----------|--------|------------|
| Server API | Medium | Low-Medium |
| ESP32 Firmware | High | Medium-High |
| Flipper FAP | Medium | Medium |

The most significant work is in the ESP32 firmware, as it requires adding HTTP client functionality and a file transfer protocol. The Flipper FAP changes are relatively straightforward since the UI patterns already exist (similar to PMKID options submenu).
