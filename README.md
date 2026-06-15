# Python gRPC Hello World

A simple demonstration of building and running a gRPC service in Python. This project implements a basic "Greeter" service where a client sends a greeting request containing a name, and the server responds with a personalized greeting message.

---

## Project Structure

```text
├── .vscode/               # Editor configurations
├── protos/
│   └── helloworld.proto   # Service and message definitions
├── greeter_server.py      # Server implementation
├── greeter_client.py      # Client implementation
├── helloworld_pb2.py      # Generated serialization code
└── helloworld_pb2_grpc.py # Generated gRPC client/server stubs
```

---

## Setup Instructions

### 1. Prerequisites
Ensure you have Python 3.8+ installed on your system.

### 2. Environment Setup
Activate the pre-existing virtual environment (or create a new one if needed):

```bash
# Activate the existing virtual environment (macOS/Linux)
source venv/bin/activate

# On Windows:
# venv\Scripts\activate
```

### 3. Install Dependencies
If you need to install or update the gRPC packages, run:

```bash
pip install grpcio grpcio-tools
```

---

## Service Definition & Code Generation

The gRPC service is defined in [protos/helloworld.proto](file:///Users/nikunjgupta/Downloads/PROJECTS/gRPC%20project/protos/helloworld.proto). 

If you make changes to `helloworld.proto`, you can regenerate the Python bindings using the `grpc_tools.protoc` compiler:

```bash
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. protos/helloworld.proto
```

This will update:
- `helloworld_pb2.py`: Contains protocol buffer serialization/deserialization code.
- `helloworld_pb2_grpc.py`: Contains the client stub and server interface classes.

---

## Running the Application

### Step 1: Start the Server
Run the gRPC server to start listening for incoming requests:

```bash
python greeter_server.py
```

You should see:
```text
gRPC server listening on port 50051...
```

### Step 2: Run the Client
In a new terminal window (with the virtual environment activated), run the client:

```bash
python greeter_client.py
```

Expected output:
```text
Greeter client received: Hello, Nikunj
```
