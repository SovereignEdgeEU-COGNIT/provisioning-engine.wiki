## How to use the Client Tool

```
client.rb [get|post|put|delete] <URI> <JSON file path (for POST and PUT only)>
```

For example

```
./client.rb post http://localhost:1337/serverless-runtimes runtime_spec.json
```

Example runtime specifications 

Minimal

```json
{
  "SERVERLESS_RUNTIME": {
    "FAAS": {
      "FLAVOUR": "nature"
    },
    "SCHEDULING": {},
    "DEVICE_INFO": {}
  }
}
```


FaaS + DaaS + Custom VM requirements + Name

```json
{
  "SERVERLESS_RUNTIME": {
    "NAME": "Example Serverless Runtime",
    "FAAS": {
      "CPU": 1,
      "MEMORY": 128,
      "DISK_SIZE": 1024,
      "FLAVOUR": "nature"
    },
    "DAAS": {
      "CPU": 1,
      "MEMORY": 128,
      "DISK_SIZE": 1024,
      "FLAVOUR": "s3"
    },
    "SCHEDULING": {},
    "DEVICE_INFO": {}
  }
}
```

## REST API endpoints

| Action                      | Method | Endpoint                      | Request Body                                         | Response                                      |
|-----------------------------|--------|-------------------------------|------------------------------------------------------|-----------------------------------------------|
| Create Serverless Runtime   | POST   | /serverless-runtimes          | JSON representation of the serverless-runtime object | Status code 201 (Created) with the created serverless-runtime object |
| Retrieve Serverless Runtime | GET    | /serverless-runtimes/{id}     | -                                                    | Status code 200 (OK) with the serverless-runtime object               |
| Update Serverless Runtime   | PUT    | /serverless-runtimes/{id}     | JSON representation of the updated serverless-runtime object | Status code 200 (OK) with the updated serverless-runtime object       |
| Delete Serverless Runtime   | DELETE | /serverless-runtimes/{id}     | -                                                    | Status code 204 (No Content) if successful                             |

### Examples

For the creation and update calls you must pass a schema compatible json

```json
{
  "type": "object",
  "properties": {
    "SERVERLESS_RUNTIME": {
      "type": "object",
      "properties": {
        "NAME": {
          "type": "string"
        },
        "FAAS": {
          "type": "object",
          "properties": {
            "CPU": {
              "type": "integer"
            },
            "MEMORY": {
              "type": "integer"
            },
            "DISK_SIZE": {
              "type": "integer"
            },
            "FLAVOUR": {
              "type": "string"
            }
          },
          "required": ["FLAVOUR"]
        },
        "DAAS": {
          "type": "object",
          "properties": {
            "CPU": {
              "type": "integer"
            },
            "MEMORY": {
              "type": "integer"
            },
            "DISK_SIZE": {
              "type": "integer"
            },
            "FLAVOUR": {
              "type": "string"
            }
          },
          "required": ["FLAVOUR"]
        },
        "SCHEDULING": {
          "type": "object",
          "properties": {
            "POLICY": {
              "type": "string"
            },
            "REQUIREMENTS": {
              "type": "string"
            }
          }
        },
        "DEVICE_INFO": {
          "type": "object",
          "properties": {
            "LATENCY_TO_PE": {
              "type": "integer"
            },
            "GEOGRAPHIC_LOCATION": {
              "type": "string"
            }
          }
        }
      },
      "required": ["FAAS"]
    }
  }
}

```

#### Create minimal runtime

```
./src/client/client.rb post http://localhost:1337/serverless-runtimes ./tests/example_runtime_definition.json                    
{
  "DOCUMENT": {
    "ID": "87",
    "UID": "0",
    "GID": "0",
    "UNAME": "oneadmin",
    "GNAME": "oneadmin",
    "NAME": "nature_0a151b1a-c7ec-446d-a657-7b855e24cc75",
    "TYPE": "1337",
    "PERMISSIONS": {
      "OWNER_U": "1",
      "OWNER_M": "1",
      "OWNER_A": "0",
      "GROUP_U": "0",
      "GROUP_M": "0",
      "GROUP_A": "0",
      "OTHER_U": "0",
      "OTHER_M": "0",
      "OTHER_A": "0"
    },
    "TEMPLATE": {
      "BODY": {
        "FAAS": {
          "FLAVOUR": "nature",
          "ENDPOINT": "http://localhost:1339",
          "VM_ID": "120",
          "STATE": "PENDING",
          "CPU": "1",
          "MEMORY": "128",
          "DISK_SIZE": "256"
        },
        "SCHEDULING": {
        },
        "DEVICE_INFO": {
        },
        "SERVICE_ID": "86",
        "registration_time": 1693271442
      }
    }
  }
}
```

#### Create complex runtime

```
./src/client/client.rb post http://localhost:1337/serverless-runtimes ./tests/example_runtime_definition.json                    
{
  "DOCUMENT": {
    "ID": "89",
    "UID": "0",
    "GID": "0",
    "UNAME": "oneadmin",
    "GNAME": "oneadmin",
    "NAME": "Example Serverless Runtime",
    "TYPE": "1337",
    "PERMISSIONS": {
      "OWNER_U": "1",
      "OWNER_M": "1",
      "OWNER_A": "0",
      "GROUP_U": "0",
      "GROUP_M": "0",
      "GROUP_A": "0",
      "OTHER_U": "0",
      "OTHER_M": "0",
      "OTHER_A": "0"
    },
    "TEMPLATE": {
      "BODY": {
        "NAME": "Example Serverless Runtime",
        "FAAS": {
          "CPU": "1",
          "MEMORY": "128",
          "DISK_SIZE": "256",
          "FLAVOUR": "nature",
          "ENDPOINT": "http://localhost:1339",
          "VM_ID": "121",
          "STATE": "PENDING"
        },
        "DAAS": {
          "CPU": "1",
          "MEMORY": "128",
          "DISK_SIZE": "256",
          "FLAVOUR": "s3",
          "ENDPOINT": "http://localhost:1339",
          "VM_ID": "122",
          "STATE": "PENDING"
        },
        "SCHEDULING": {
        },
        "DEVICE_INFO": {
        },
        "SERVICE_ID": "88",
        "registration_time": 1693271524
      }
    }
  }
}
```

#### Get runtime information

```
./src/client/client.rb get http://localhost:1337/serverless-runtimes/89                                                          
{
  "DOCUMENT": {
    "ID": "89",
    "UID": "0",
    "GID": "0",
    "UNAME": "oneadmin",
    "GNAME": "oneadmin",
    "NAME": "Example Serverless Runtime",
    "TYPE": "1337",
    "PERMISSIONS": {
      "OWNER_U": "1",
      "OWNER_M": "1",
      "OWNER_A": "0",
      "GROUP_U": "0",
      "GROUP_M": "0",
      "GROUP_A": "0",
      "OTHER_U": "0",
      "OTHER_M": "0",
      "OTHER_A": "0"
    },
    "TEMPLATE": {
      "BODY": {
        "NAME": "Example Serverless Runtime",
        "FAAS": {
          "CPU": "1",
          "MEMORY": "128",
          "DISK_SIZE": "256",
          "FLAVOUR": "nature",
          "ENDPOINT": "http://localhost:1339",
          "VM_ID": "121",
          "STATE": "PENDING"
        },
        "DAAS": {
          "CPU": "1",
          "MEMORY": "128",
          "DISK_SIZE": "256",
          "FLAVOUR": "s3",
          "ENDPOINT": "http://localhost:1339",
          "VM_ID": "122",
          "STATE": "PENDING"
        },
        "SCHEDULING": {
        },
        "DEVICE_INFO": {
        },
        "SERVICE_ID": "88",
        "registration_time": 1693271524
      }
    }
  }
}
```