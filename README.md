# PkgPoison - CTF

Project name: [PkgPoison](https://rsas-book.gitbook.io/rsas-book/projects/my-ctfs/pkgpoison)

Type: Docker-based CTF Machine

Platform: [DockerLabs.es](https://dockerlabs.es/)

Difficulty: Easy

Author: RSA

<img width="612" height="612" alt="image" src="https://github.com/user-attachments/assets/5bb8819b-9dc2-4d50-8174-2f34f7ffe742" />

----

### What this project is?

PkgPoison is a lightweight, containerized CTF-style machine built to be deployed locally with Docker and solved like a real box: enumerate exposed services, find the initial foothold, and chain it into full compromise. The idea is to keep the setup friction low (pull/run, get an IP/port, start hacking), while still providing a realistic flow that feels like a “mini engagement” rather than a toy challenge.

This machine is meant to be a fast, practical training loop: run it locally, solve it, document it, and repeat with variations. It’s also designed to reinforce the exact skills that show up constantly in entry-level


-------------

### SKILLS

Service discovery & web enumeration: mapping what’s exposed, finding the interesting routes/endpoints, and building a clean recon workflow.

Web exploitation fundamentals: focusing on a common, practical weakness path (e.g., authentication abuse / injection-style issues) to move from “web app” to “credentials.”

Credential leverage: turning extracted creds into a real shell (often via SSH or an equivalent remote access path).

Privilege escalation basics: spotting misconfigurations and escalating to root in a way that’s repeatable and teachable.



