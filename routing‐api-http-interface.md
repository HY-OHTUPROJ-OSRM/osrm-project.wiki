# Node.js API Documentation



## Overview
This documentation provides details about the available HTTP routes for routing-api. These routes facilitate status updates, polygon additions/deletions, and route requests.

All routes should begin with the base url where routing-api is currently running

## Routes

### 1. `/status`

**Description:** Sends status update of road speed change happening in traffic component. Responds with status, progress: percentage and estimate, where percentage informs how far along the process it currently is and estimate returns the expected time of completion.

**Method:** `GET`

**Response Example:**
```json
{
"status":"processing",
"progress":{
"percentage":60,
"estimate":"2024-06-27T13:32:20.729Z"
   }
}
```