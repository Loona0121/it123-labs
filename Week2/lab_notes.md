# Week 2 Lab Notes

## Windows Server VM
- Created VM: Windows_Server (Windows Server 2022 type in VirtualBox, installed 2025 Evaluation ISO)
- RAM: 4096 MB, CPU: 2 cores, Disk: 50 GB (VDI, Dynamically allocated)
- Network: NAT
- Installed with Desktop Experience (GUI)
- Snapshot taken: "Clean Install – Windows Server"

## Ubuntu Server VM
- Created VM: Ubuntu_Server
- RAM: 2048 MB, CPU: 2 cores, Disk: 30 GB (VDI, Dynamically allocated)
- Network: NAT
- Installed OpenSSH Server
- Snapshot taken: "Clean Install – Ubuntu Server"

## Issues encountered
- Ubuntu installer failed once during kernel install
- Ubuntu blocks "admin" as a reserved username during setup — resolved by creating the account after installation instead