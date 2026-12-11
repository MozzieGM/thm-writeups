# Intro to Docker

**Room:** https://tryhackme.com/room/introtodockerk8pdqk · **Difficulty:** Easy · **Points:** 630 · **Tasks:** 7
**Solved:** 2026-12-11 · **Flags:** redacted by design (see the repo README)

## TL;DR

Concept tasks (`pull`/`run`/`ps`/Dockerfile/Compose/socket) plus one practical task: start the
`webserver` image on port 80 and read the flag through the room's reverse proxy.

## Recon

The practical task gives an Ubuntu VM with pre-built images and a reverse proxy pointing at port 80:

```
docker images
REPOSITORY   TAG      IMAGE ID
webserver    latest   1a2769751f0a
cloudisland  latest   eae73f61ae73
ubuntu       22.04    2dc39ba059dc
```

Hypothesis: the proxy answers on the VM's port 80, so the flag appears as soon as a container
publishes that port.

## Walkthrough

### 1. Prove the port is the missing piece

```
curl -sk -o /dev/null -w "%{http_code}" https://<vm>.reverse-proxy.../
502
```

A `502` from the proxy means "I reached the proxy, but not the VM's port 80" -> publishing is the
missing step, not a network problem.

### 2. Publish the image

```
docker run -d -p 80:80 webserver
eddfc5a85b0b8f0a7cf7ad3d8374de67a78e0d002e180923831f7b0a04c484eb
```

### 3. Read the flag

```
curl -sk https://<vm>.reverse-proxy.../
<html><body><p style='text-align:center'>Congrats! Have a flag: THM{████████████}</p></body></html>
```

## Answers (redacted)

| # | Question | Answer | How it was obtained |
|---|---|---|---|
| 1 | command to download an image | `████` | Docker CLI docs |
| 2 | command to list images | `████` | `docker images` |
| 3 | run interactively | `████` | `docker run -it ... /bin/bash` |
| 4 | run detached | `████` | `docker run -d` |
| 5 | publish port 80 | `████` | `docker run -p 80:80` |
| 6 | Dockerfile instructions | `████` | build files in the task |
| 7 | container already running / flag | `████` | `docker ps` + proxy 200 |

## Lessons

- `502` vs `200` on a reverse proxy is a cheap, reliable oracle for "is the port published?".
- A console that only accepts letters is a real blocker: the fix was injecting keystrokes with the
  host's `SendKeys` (correct VK codes for `-` and `:`), because the automation tool refused
  punctuation. Modifiers do **not** cross that console: `Ctrl+C` arrives as literal text, so never
  run `docker run` without `-d` (the attached process holds the TTY). If it happens, reboot the lab.