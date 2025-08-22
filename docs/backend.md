# Backend Documentation

## Overview

The backend is a Go application that serves as the API server for the CustomPBX project. It is responsible for communicating with the FreeSWITCH server, handling business logic, and providing a web interface and API for the frontend.

## Architecture

The backend is built using the `chi` router and is organized into several packages:

*   **`main`**: The entry point of the application. It initializes the database connection, caches, and other services, and starts the HTTP servers.
*   **`apps`**: Contains application-specific logic.
*   **`cache`**, **`pbxcache`**, **`webcache`**, **`daemonCache`**, **`nocache`**: Various caching layers for different parts of the application.
*   **`cfg`**: Handles configuration management.
*   **`cweb`**: Contains the embedded frontend code.
*   **`db`**: Manages the database connection and queries.
*   **`fsesl`**: Handles the connection to the FreeSWITCH Event Socket Layer (ESL).
*   **`hepHandler`**: Listens for and processes HEP (Homer Encapsulation Protocol) packets.
*   **`metrics`**: Collects and exposes application metrics.
*   **`web`**: Implements the web server, including the API, WebSocket, and static file serving.
*   **`xmlcurl`**: Implements the `mod_xml_curl` handler for FreeSWITCH.

## Services

The backend exposes several services:

*   **Web Server:** Serves the Angular frontend and other static assets. It is available on the port specified in the configuration (default: 8080).
*   **API:** A RESTful API for the frontend to interact with the backend. The endpoint is `/api/v1`.
*   **WebSocket:** A WebSocket connection for real-time communication with the frontend. The endpoint is `/ws`.
*   **XML-RPC:** An XML-RPC server for FreeSWITCH's `mod_xml_curl`. This is used by FreeSWITCH to fetch configuration and dialplan information.
*   **STUN/TURN Server:** A STUN/TURN server for WebRTC clients.
