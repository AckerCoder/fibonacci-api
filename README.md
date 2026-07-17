# Fibonacci API

> A minimal REST API that returns the Fibonacci number for a given index.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Overview

Fibonacci API is a small Express service that receives an index `n` and returns
the Fibonacci value at that position. The value is computed iteratively, building
the sequence up to the requested index, so responses are fast and avoid the deep
recursion that a naive recursive approach would incur.

## Tech Stack

- **Node.js** — runtime
- **Express** (`^4.17.1`) — HTTP server and routing
- **Nodemon** (`^2.0.12`) — development auto-reload (dev dependency)

## Endpoints

### `GET /fibonacci/:index`

Returns the Fibonacci number at the given zero-based index.

| Parameter | Type    | Description                                     |
|-----------|---------|-------------------------------------------------|
| `index`   | integer | Position in the Fibonacci sequence (path param) |

The sequence is seeded as `[0, 1]`, so:

- index `0` → `0`
- index `1` → `1`
- index `3` → `2`
- index `6` → `8`

The response body is the raw JSON number (not wrapped in an object).

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/AckerCoder/fibonacci-api.git
cd fibonacci-api
yarn install
```

## Running the Project

Start the server directly with Node:

```bash
node src
```

Or, for development with auto-reload via the installed Nodemon:

```bash
npx nodemon src
```

The server listens on the port defined by the `PORT` environment variable, or
`8000` by default. On startup it logs:

```
Server is up on port 8000
```

## Usage

Request the Fibonacci value at index `6`:

```bash
curl http://localhost:8000/fibonacci/6
```

Response:

```json
8
```

Another example, index `3`:

```bash
curl http://localhost:8000/fibonacci/3
```

Response:

```json
2
```

## Project Structure

```
fibonacci-api/
├── src/
│   ├── index.js                  # Entry point — starts the HTTP server
│   ├── app.js                    # Express app setup and router wiring
│   ├── routers/
│   │   └── fibonacci.router.js   # GET /fibonacci/:index route
│   └── utils/
│       └── fibonacci.utils.js    # Iterative Fibonacci computation
├── package.json
└── yarn.lock
```

The Fibonacci logic lives in its own dedicated router rather than in the entry
file, so additional routes and functionality can be added later without touching
the server bootstrap.

## Author

Miguel Zegarra — [armando.zegarra@ucsp.edu.pe](mailto:armando.zegarra@ucsp.edu.pe)
