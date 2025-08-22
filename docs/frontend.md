# Frontend Documentation

## Overview

The frontend is an Angular application (version 17) that provides a web interface for the CustomPBX project. It allows users to manage and monitor the FreeSWITCH server, including users, domains, gateways, dialplan, and more.

## Architecture

The frontend is built using the following technologies:

*   **Angular:** The core framework for building the application.
*   **Angular Material:** A UI component library for building a consistent and responsive user interface.
*   **NgRx:** A state management library for managing the application's state in a predictable and scalable way.
*   **Chart.js:** A charting library for displaying data visualizations.
*   **WebSockets:** For real-time communication with the backend.

## Features

The frontend provides a wide range of features, including:

*   **Dashboard:** A dashboard for monitoring the system's status.
*   **Directory Management:** Manage users, domains, groups, and gateways.
*   **Dialplan Management:** Manage dialplan contexts and extensions.
*   **Configuration:** Configure various FreeSWITCH modules, including Sofia, Callcenter, ACL, and many others.
*   **Call Detail Records (CDRs):** View and search for call detail records.
*   **Web Phone:** A built-in web phone for making and receiving calls.
*   **FreeSWITCH CLI:** A web-based FreeSWITCH command-line interface.
*   **Monitoring:** Monitor users, channels, and other system metrics.
*   **Logging:** View and search for system logs.
*   **HEP/VoIP Analysis:** A tool for analyzing and displaying Homer Encapsulation Protocol (HEP) data.

## Components

The application is organized into a large number of components, each responsible for a specific feature. The main components are:

*   **`AppComponent`**: The root component of the application.
*   **`LoginComponent`**: Handles user authentication.
*   **`DashboardComponent`**: The main dashboard.
*   **`HeaderComponent`**: The main header of the application.
*   **`SidenavComponent`**: The main sidenav of the application.
*   **`DirectoryComponent`**: The parent component for directory management.
*   **`DialplanComponent`**: The parent component for dialplan management.
*   **`ConfigurationComponent`**: The parent component for configuration management.
*   **`CdrComponent`**: The component for viewing CDRs.
*   **`PhoneComponent`**: The web phone component.
*   **`FsCliComponent`**: The FreeSWITCH CLI component.
*   **`HepComponent`**: The HEP analysis component.
