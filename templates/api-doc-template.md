# [API Name] - API Documentation

## 📋 **Overview**

[Brief description of API purpose, main functionality, and applicable scenarios.]

## 🎯 **Basic Information**

- **API Version**: v1.0
- **Base URL**: `https://api.example.com/v1`
- **Authentication Method**: Bearer Token
- **Data Format**: JSON
- **Character Encoding**: UTF-8

## 📚 **Table of Contents**

- [Authentication](#authentication)
- [Error Handling](#error-handling)
- [Interface List](#interface-list)
- [Data Models](#data-models)
- [Usage Examples](#usage-examples)
- [SDK Support](#sdk-support)

## 🔐 **Authentication**

### **Get Access Token**

```http
POST /auth/token
Content-Type: application/json

{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "client_credentials"
}
```

**Response Example**:
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

### **Use Access Token**

Include the access token in the request header:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

## ⚠️ **Error Handling**

### **HTTP Status Codes**

| Status Code | Description |
|-------------|-------------|
| 200 | Request successful |
| 201 | Created successfully |
| 400 | Request parameter error |
| 401 | Authentication failed |
| 403 | Insufficient permissions |
| 404 | Resource not found |
| 429 | Request frequency limit exceeded |
| 500 | Internal server error |

### **Error Response Format**

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Error description",
    "details": {
      "field": "Specific error field",
      "reason": "Error reason"
    }
  }
}
```

### **Common Error Codes**

| Error Code | Description | Solution |
|------------|-------------|----------|
| INVALID_PARAMETER | Invalid parameter | Check parameter format and type |
| UNAUTHORIZED | Unauthorized access | Check authentication information |
| RESOURCE_NOT_FOUND | Resource not found | Check resource ID |
| RATE_LIMIT_EXCEEDED | Request frequency limit exceeded | Reduce request frequency |

## 🔧 **Interface List**

### **1. Get Device List**

#### **Interface Information**

- **URL**: `/devices`
- **Method**: `GET`
- **Description**: Get list of all user's smart devices

#### **Request Parameters**

| Parameter Name | Type | Required | Default | Description |
|----------------|------|----------|---------|-------------|
| room_id | string | No | - | Room ID, filter devices in specified room |
| device_type | string | No | - | Device type, such as "light", "ac" |
| status | string | No | - | Device status, such as "online", "offline" |
| page | integer | No | 1 | Page number |
| page_size | integer | No | 20 | Items per page, maximum 100 |

#### **Request Example**

```bash
curl -X GET "https://api.example.com/v1/devices?room_id=living_room&device_type=light" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

#### **Response Example**

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "devices": [
      {
        "id": "device_001",
        "name": "Living Room Main Light",
        "type": "light",
        "room_id": "living_room",
        "status": "online",
        "capabilities": ["on_off", "brightness", "color"],
        "current_state": {
          "power": "on",
          "brightness": 80,
          "color": "#FFFFFF"
        },
        "created_at": "2024-01-01T10:00:00Z",
        "updated_at": "2024-01-01T15:30:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "page_size": 20,
      "total": 1,
      "total_pages": 1
    }
  }
}
```

### **2. Control Device**

#### **Interface Information**

- **URL**: `/devices/{device_id}/control`
- **Method**: `POST`
- **Description**: Control specified device

#### **Path Parameters**

| Parameter Name | Type | Required | Description |
|----------------|------|----------|-------------|
| device_id | string | Yes | Device ID |

#### **Request Body**

```json
{
  "action": "set_brightness",
  "parameters": {
    "brightness": 50
  }
}
```

#### **Request Example**

```bash
curl -X POST "https://api.example.com/v1/devices/device_001/control" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "set_brightness",
    "parameters": {
      "brightness": 50
    }
  }'
```

#### **Response Example**

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "device_id": "device_001",
    "action": "set_brightness",
    "result": "success",
    "timestamp": "2024-01-01T16:00:00Z"
  }
}
```

### **3. Create Scene**

#### **Interface Information**

- **URL**: `/scenes`
- **Method**: `POST`
- **Description**: Create new smart scene

#### **Request Body**

```json
{
  "name": "Home Mode",
  "description": "Automatically turn on lights and adjust temperature when returning home",
  "triggers": [
    {
      "type": "voice",
      "command": "I'm home"
    }
  ],
  "actions": [
    {
      "device_id": "device_001",
      "action": "turn_on",
      "parameters": {}
    },
    {
      "device_id": "device_002",
      "action": "set_temperature",
      "parameters": {
        "temperature": 24
      }
    }
  ]
}
```

#### **Response Example**

```json
{
  "code": 201,
  "message": "scene created successfully",
  "data": {
    "scene_id": "scene_001",
    "name": "Home Mode",
    "status": "active",
    "created_at": "2024-01-01T16:00:00Z"
  }
}
```

## 📊 **Data Models**

### **Device**

```json
{
  "id": "string",
  "name": "string",
  "type": "string",
  "room_id": "string",
  "status": "string",
  "capabilities": ["string"],
  "current_state": "object",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### **Scene**

```json
{
  "id": "string",
  "name": "string",
  "description": "string",
  "triggers": [
    {
      "type": "string",
      "command": "string"
    }
  ],
  "actions": [
    {
      "device_id": "string",
      "action": "string",
      "parameters": "object"
    }
  ],
  "status": "string",
  "created_at": "datetime",
  "updated_at": "datetime"
}
```

### **Room**

```json
{
  "id": "string",
  "name": "string",
  "type": "string",
  "devices": ["string"],
  "created_at": "datetime"
}
```

## 💡 **Usage Examples**

### **Python Example**

```python
import requests
import json

class SmartHomeAPI:
    def __init__(self, base_url, token):
        self.base_url = base_url
        self.headers = {
            'Authorization': f'Bearer {token}',
            'Content-Type': 'application/json'
        }
    
    def get_devices(self, room_id=None):
        """Get device list"""
        params = {}
        if room_id:
            params['room_id'] = room_id
        
        response = requests.get(
            f"{self.base_url}/devices",
            headers=self.headers,
            params=params
        )
        return response.json()
    
    def control_device(self, device_id, action, parameters=None):
        """Control device"""
        data = {
            'action': action,
            'parameters': parameters or {}
        }
        
        response = requests.post(
            f"{self.base_url}/devices/{device_id}/control",
            headers=self.headers,
            json=data
        )
        return response.json()
    
    def create_scene(self, name, description, triggers, actions):
        """Create scene"""
        data = {
            'name': name,
            'description': description,
            'triggers': triggers,
            'actions': actions
        }
        
        response = requests.post(
            f"{self.base_url}/scenes",
            headers=self.headers,
            json=data
        )
        return response.json()

# Usage example
api = SmartHomeAPI('https://api.example.com/v1', 'YOUR_TOKEN')

# Get living room devices
devices = api.get_devices(room_id='living_room')
print(devices)

# Control light brightness
result = api.control_device('device_001', 'set_brightness', {'brightness': 50})
print(result)
```

### **JavaScript Example**

```javascript
class SmartHomeAPI {
    constructor(baseUrl, token) {
        this.baseUrl = baseUrl;
        this.headers = {
            'Authorization': `Bearer ${token}`,
            'Content-Type': 'application/json'
        };
    }
    
    async getDevices(roomId = null) {
        const params = roomId ? `?room_id=${roomId}` : '';
        const response = await fetch(`${this.baseUrl}/devices${params}`, {
            headers: this.headers
        });
        return await response.json();
    }
    
    async controlDevice(deviceId, action, parameters = {}) {
        const response = await fetch(`${this.baseUrl}/devices/${deviceId}/control`, {
            method: 'POST',
            headers: this.headers,
            body: JSON.stringify({
                action: action,
                parameters: parameters
            })
        });
        return await response.json();
    }
}

// Usage example
const api = new SmartHomeAPI('https://api.example.com/v1', 'YOUR_TOKEN');

// Get device list
api.getDevices('living_room').then(devices => {
    console.log(devices);
});

// Control device
api.controlDevice('device_001', 'set_brightness', {brightness: 50}).then(result => {
    console.log(result);
});
```

## 📦 **SDK Support**

### **Official SDKs**

- **Python SDK**: `pip install smart-home-sdk`
- **JavaScript SDK**: `npm install smart-home-sdk`
- **Java SDK**: Maven dependency

### **Third-party SDKs**

- **Node.js**: `npm install smart-home-client`
- **Go**: `go get github.com/example/smart-home-go`
- **C#**: NuGet package `SmartHome.Client`

## 📝 **Update Records**

| Version | Date | Update Content | Description |
|---------|------|----------------|-------------|
| 1.0.0 | 2024-01-01 | Initial version | Basic API interfaces |
| 1.1.0 | 2024-01-15 | Added scene management | Scene creation and management interfaces |
| 1.1.1 | 2024-01-20 | Improved error handling | Added detailed error code descriptions |

---

**API Version**: v1.0.0
**Last Updated**: January 2024
**Maintenance Team**: AI Smart Home Assistant Technical Team 