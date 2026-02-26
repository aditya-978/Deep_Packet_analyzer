DPI Engine – Deep Packet Inspection System
Overview

This project implements a Deep Packet Inspection (DPI) Engine in C++.
It analyzes network traffic from a PCAP file, classifies application traffic (e.g., YouTube, Facebook, DNS, HTTPS), and applies blocking rules based on IP, domain, or application type.

The engine works at the packet level, extracts protocol headers, performs flow tracking using the 5-tuple, and inspects TLS handshakes to extract SNI (Server Name Indication) for HTTPS classification.

What This Project Does

Reads packets from a PCAP file

Parses Ethernet, IP, TCP, and UDP headers

Tracks flows using 5-tuple:

Source IP

Destination IP

Source Port

Destination Port

Protocol

Extracts domain names from:

TLS Client Hello (SNI)

HTTP Host headers

Classifies traffic into applications

Applies blocking rules:

Block by IP

Block by domain

Block by application

Writes allowed packets to a new output PCAP file

Generates a traffic statistics report

Versions Included
1. Single-threaded Version

File: main_working.cpp

Easy to understand

Suitable for small PCAP files

Good for learning packet flow

2. Multi-threaded Version

File: dpi_mt.cpp

Uses:

Reader thread

Load balancer threads

Fast path processing threads

Output writer thread

Designed for higher performance and scalability

How It Works (Simplified Flow)

Read packet from PCAP

Parse protocol headers

Identify flow (5-tuple)

Extract SNI (if HTTPS)

Classify application

Check blocking rules

Forward or drop packet

Update statistics

Build Instructions
Requirements

C++17 compatible compiler

Linux/macOS/WSL (or Windows with MinGW)

No external libraries required

Build – Simple Version
g++ -std=c++17 -O2 -I include -o dpi_simple \
    src/main_working.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
Build – Multi-threaded Version
g++ -std=c++17 -pthread -O2 -I include -o dpi_engine \
    src/dpi_mt.cpp \
    src/pcap_reader.cpp \
    src/packet_parser.cpp \
    src/sni_extractor.cpp \
    src/types.cpp
Running the Engine

Basic usage:

./dpi_engine input.pcap output.pcap

With blocking rules:

./dpi_engine input.pcap output.pcap \
    --block-app YouTube \
    --block-ip 192.168.1.50 \
    --block-domain facebook

Configure threads (multi-threaded version only):

./dpi_engine input.pcap output.pcap --lbs 2 --fps 2
How Classification Works

Currently, classification is rule-based:

Extract SNI from TLS handshake

Match domain string

Map to predefined application types

Example:

www.youtube.com → YouTube

www.facebook.com → Facebook

This approach works but depends on visible domain information.

Future Enhancement: ML-Based Traffic Classification

The next upgrade planned for this engine is Machine Learning-based classification.

Instead of relying only on SNI string matching, the engine can classify traffic using flow-level behavioral features such as:

Packet count

Total bytes

Average packet size

Flow duration

Inter-arrival times

Upstream/Downstream ratio

TLS metadata

Proposed ML Integration Flow

Extract statistical features from each flow

Feed features into trained ML model

Predict:

Application type

Traffic category

Malicious/benign behavior

Apply rule engine based on prediction confidence

This allows:

Classification even when SNI is encrypted (TLS 1.3 ECH)

Detection of unknown or obfuscated traffic

Behavioral anomaly detection

Possible models:

Random Forest

Gradient Boosting

XGBoost

Neural Networks

LSTM for sequence modeling

Future Scope

This project can be extended into:

Real-time live packet capture (libpcap integration)

Intrusion Detection System (IDS)

Intrusion Prevention System (IPS)

QUIC / HTTP3 support

Bandwidth throttling instead of hard blocking

Persistent rule management system

Web dashboard for live statistics

Distributed DPI processing

ML-powered anomaly detection

Traffic fingerprinting engine

Educational Value

This project demonstrates:

Network protocol parsing

Flow tracking

TLS handshake inspection

Multi-threaded system design

Producer-consumer architecture

Stateful packet processing

It is suitable for:

Network security research

Systems programming practice

Cybersecurity experimentation

Performance optimization studies

ML-based traffic analysis research

Author Notes

This project is built as a modular DPI engine that can evolve into an intelligent traffic analysis platform.

Further enhancements and ML integration are planned.