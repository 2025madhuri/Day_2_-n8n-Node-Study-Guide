# n8n Node Reference Table

| Node | Parameters | Settings | What It Does | JSON Input | JSON Output | Key Transformations |
|------|------------|----------|--------------|------------|-------------|---------------------|
| Manual Trigger | None | Manual execution | Starts workflow manually | None | Empty JSON item | Starts workflow execution |
| Edit Fields / Set | Field name, value, data type | Manual mapping | Creates or modifies JSON fields | Empty JSON object | JSON with Restaurant and Price fields | Added custom fields to JSON |

analyzing more nodes from Workflow 3.

| Webhook | HTTP Method, Path, Authentication, Response Mode | Retry handling, Error behavior | Creates API endpoint and receives external requests | HTTP request data | n8n workflow JSON | Converts external HTTP requests into structured workflow data |


| Webhook | HTTP Method, Path, Authentication, Response Mode | Retry handling, Error behavior | Creates API endpoint and receives external requests | HTTP request data | n8n workflow JSON | Converts external HTTP requests into structured workflow data |


| Message a Model | Prompt, Model | Retry handling | Generates AI responses | {} | {"text":"n8n is..."} | Prompt → AI-generated response |

## Message a Model Node

### Input JSON

```json
{}

{
  "text": "n8n is an open-source workflow automation tool..."
}

## Message a Model Node

### Input JSON

```json
{}
```

### Output JSON

```json
{
  "output": {
    "content": [
      {
        "type": "output_text",
        "text": "n8n is an open-source workflow automation tool..."
      }
    ]
  }
}
```

### Transformation

The Message a Model node transformed an input prompt into AI-generated text output using an LLM.

| Message a Model | Prompt, model, response text | Retry handling, error behavior | Sends a prompt to an AI model and returns generated text | Empty JSON or prompt input | AI-generated response JSON | Converts prompt/input into AI text output |

If Condition
| IF | Value1, condition, Value2 | Combine conditions | Routes workflow based on condition | Any JSON | Same JSON routed to true/false branch | Conditional workflow routing |


| HTTP Request | Method, URL, Authentication | Retry handling, SSL, Error behavior | Calls external APIs and retrieves data | Workflow JSON | External API response JSON | Workflow JSON → API request → API response JSON |
## HTTP Request Node

### Input JSON

```json
{
  "text": "n8n is an automation tool..."
}
```

### Output JSON

```json
{
  "userId": 1,
  "id": 1,
  "title": "sample title",
  "body": "sample body"
}
```

### Transformation

The HTTP Request node sent an API request to an external service and converted the API response into workflow JSON data.

webhook
| Webhook | HTTP Method, Path, Authentication | Retry handling, Execute once, Error behavior | Receives external HTTP requests and starts workflows | HTTP request | Workflow JSON | External request → workflow trigger |

## Webhook Node

### Purpose
The Webhook node receives external HTTP requests and triggers the workflow automatically.

### Parameters
- HTTP Method: GET
- Authentication: None
- Response Mode: Immediately

### Transformation
External HTTP requests are converted into workflow JSON data for downstream nodes.

### Real-world Usage
- Website forms
- Restaurant orders
- Payment notifications
- Chatbot triggers
- External API integrations

Mergenode
| Merge | Mode, Number of Inputs | Append mode, Input handling | Combines multiple workflow data streams | Multiple JSON inputs | Combined JSON output | Multiple workflow streams → merged data |
## Merge Node

### Purpose
The Merge node combines multiple workflow data streams into a single output.

### Parameters
- Mode: Append
- Number of Inputs: 2

### Transformation
Multiple JSON inputs are merged together into one workflow output.

### Real-world Usage
- Combining customer and order data
- Merging AI responses with API results
- Joining multiple API responses

Wait node
## Wait Node

### Purpose
The Wait node pauses workflow execution for a specified period before continuing.

### Parameters
- Resume: After Time Interval
- Wait Amount: 5
- Unit: Seconds

### Transformation
The node delays workflow processing but keeps the same JSON data.

### Real-world Usage
- Delayed notifications
- Retry handling
- Scheduled follow-ups
- Rate limiting

Switch Node
| Switch | Rules, Routing conditions | Multiple branch routing | Routes workflow data into multiple paths | Workflow JSON | Routed JSON branch | Multi-condition workflow routing |

## Switch Node

### Purpose
The Switch node routes workflow data into multiple branches based on defined conditions.

### Parameters
- Rules
- Routing Conditions
- Output Branches

### Transformation
The node evaluates workflow data and sends it to different execution paths.

### Real-world Usage
- Order categorization
- Customer segmentation
- Multi-condition routing
- Department-based workflows


code node
| Code | JavaScript code, Language | Execution mode | Executes custom logic and transformations | Workflow JSON | Custom JSON output | Programmatic JSON transformation | 
## Code Node

### Purpose
The Code node executes custom JavaScript logic inside workflows.

### Parameters
- Language: JavaScript
- Custom code editor

### Transformation
Custom code transforms workflow JSON into new structured output.

### Example Output

```json
{
  "restaurant": "Badshah",
  "city": "Munich",
  "price": 10.90
}
```

### Real-world Usage
- Data formatting
- Calculations
- Filtering
- Custom business logic
- AI response cleanup