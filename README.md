
Wireshark Network Analysis Project

Overview

This project involves packet-level network traffic analysis using Wireshark. The main focus areas are investigation of DNS, TCP, and HTTP protocols, with visualization using Wireshark’s charting tools. The analysis helps unveil network behavior, diagnose issues, and explore practical aspects of cybersecurity.
Environment Setup

    Tool Used: Wireshark 4.4.9 (Windows)

    Capture Interface: Wi-Fi

DNS Analysis

DNS traffic captures show the resolution of domain names and detailed queries and responses. Reviewing DNS packets reveals which domains are accessed and highlights both successful lookups and potential abnormal requests. This process is valuable for understanding network name resolution and detecting suspicious activities.
TCP Analysis

TCP stream analysis includes handshakes (SYN, ACK negotiation), reliable connection management, and error/retransmission detection. By inspecting TCP packets, the study uncovers connection setups, data exchange, connection resets, and detects communication anomalies or failed handshakes, which are vital for troubleshooting applications and monitoring security.
HTTP Analysis

HTTP protocol captures illuminate web data exchange, from request and response details to complete session tracking. This is used to observe visited URLs, query types (GET, POST), and transferred files or data. HTTP inspection helps track browsing activity, investigate traffic flows, and detect policy violations or abnormal web usage.
Charts and Statistics

Wireshark charts (I/O graphs, protocol statistics) are included to visualize overall network traffic activity, packet rates over time, and distribution of protocols. These visual tools quickly identify network spikes, error rates (such as TCP errors), and protocol usage percentages, aiding in efficient network health assessment and anomaly detection.
How to Use

    Open Wireshark and select the appropriate network interface (e.g., Wi-Fi).

    Start capturing packets and apply protocol filters (dns, tcp, http) as required.

    Analyze protocol streams and session details in the packet and details pane.

    Generate charts in Wireshark for traffic visualization.

    Review protocol statistics and I/O graphs for trends and detailed breakdowns.

Purpose

The aim is to gain hands-on expertise in packet analysis, familiarize with core Internet protocols, visualize network dynamics, and prepare for advanced cybersecurity diagnostics.