# CustomPBX Documentation

## Overview

CustomPBX is an API server and Web GUI for FreeSwitch, offering a pure FreeSWITCH experience. It can be installed on existing systems, allowing for the import of existing configurations. The system is encapsulated within a single binary file.

## Architecture

The project consists of three main components:

*   **Backend:** A Go application (version 1.24) that serves as the API server. The source code is located in the `src/custompbx` directory.
*   **Frontend:** An Angular application (version 17) that provides the web interface. The source code is located in the `src/cweb-app` directory.
*   **Database:** A PostgreSQL database for data storage.
*   **Telephony:** A FreeSWITCH service for handling real-time communication.

These services are orchestrated using Docker and defined in the `docker-compose.yml` file.

## Getting Started

The recommended way to run the project is by using Docker.

1.  **Prerequisites:** Make sure you have Docker and Docker Compose installed on your system.

2.  **Start the application:** Run the following command in the root directory of the project:

    ```bash
    docker-compose up -d
    ```

3.  **Access the application:** Once the containers are running, you can access the web interface at `https://localhost:8080/cweb`.
