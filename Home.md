# Overview

The functionality of Admiral can be understood as the functionalities of 3 different components working together:
- Xenon service
- Agents

## Xenon service

It's a service written in Java and based on VMware's Xenon framework.

## Agents

The Agents are the components installed on each Docker Host managed by the Admiral, that provide the required functionality to manage containers (through Docker API) within that host. An Agent is a small program written in Go and deployed inside the Docker Host itself as yet another container.
