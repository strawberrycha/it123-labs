# Week 2 - Ubuntu Server Installation and Configuration

## Overview
Installed and configured an Ubuntu Server 24.04.4 LTS virtual machine using Oracle
VirtualBox. Windows Server installation was waived for this class per instructor.

## VM Specifications
- Name: Ubuntu_Server
- OS: Ubuntu Server 24.04.4 LTS
- RAM: 2048 MB
- CPU: 2 cores
- Storage: 30 GB VDI (dynamically allocated)
- Network: NAT
- Username: admin
- IP Address: 10.0.2.15

## Steps Completed
1. Downloaded Ubuntu Server 24.04.4 LTS ISO
2. Created new VM in VirtualBox with unattended installation
3. Configured hardware (RAM, CPU) and storage (VDI, 30GB)
4. Completed unattended install and verified successful login
5. Verified network configuration using ip a and ping
6. Manually installed and enabled OpenSSH server
7. Took snapshot: "Clean Install - Ubuntu Server"
8. Pushed all files and screenshots to GitHub

## Issues Encountered
1. Ubuntu 26.04 rejected "admin" as a reserved system username during
   unattended install, causing installer to hang. Resolved by switching to
   Ubuntu 24.04.4 LTS.
2. Leftover VM folder from failed attempt caused a naming conflict. Resolved
   by removing the old VM and its files before recreating.
3. OpenSSH server was not installed automatically through the unattended
   setup. Resolved by manually installing and enabling it via apt and
   systemctl.