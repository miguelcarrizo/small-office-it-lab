# 04 · Process management on Linux and Windows

**Goal:** find out what is running, what is using resources, and how to stop a process safely. These are the first checks when a user reports "my computer is slow".

← [Back to README](../README.md)

---

## Ubuntu

| Task | Command | What I observed |
|---|---|---|
| List every process | `ps aux` | User, PID, %CPU, %MEM, state and command, including root and kernel threads. |
| Show the process tree | `pstree` | `systemd` is the root process; services such as NetworkManager, cron, cups and gdm3 hang from it. |
| Live monitoring | `top` | 222 tasks: 1 running, 220 sleeping, **1 zombie**. `gnome-shell` was the top consumer. |
| Processes of one user | `ps -u miguel-carrizo -f` | UID, PID, PPID, start time, CPU time and command of each process of my session. |
| Top CPU consumers of a user | `ps -u miguel-carrizo --sort=-time -o uid,pid,ppid,time,comm \| head -n 10` | `gnome-shell` (PID 2718, PPID 2388) had used the most CPU time: 1 min 47 s. |
| Auto-refreshing view | `watch -n 3 'ps -u miguel-carrizo -f'` | Re-runs the command every 3 seconds. |
| Foreground process | `yes > /dev/null`, then **Ctrl+C** | The process blocks the terminal until SIGINT stops it. |
| Background process | `sleep 5 &` | The shell returns job `[1]` and its PID (5080), and the terminal stays usable. |

![ps -u](../assets/processes/ps-user-processes.png)

**Why this matters in support:** `--sort=-time` together with `head` answers "what is eating the CPU?" in one line. A zombie process has finished but its parent has not collected its exit status yet. One zombie is harmless; a growing number points to a misbehaving parent process.

## Windows 11

| Task | How | What I observed |
|---|---|---|
| Find the biggest memory user | Task Manager → Processes, sort by *Memory* | *Microsoft Defender Antimalware* was first, with 230.9 MB. That is expected: it is the antivirus, and it must not be killed. |
| End a process | Select `Notepad.exe` → *End task* | The app closed immediately and the **unsaved text was lost**. |

![End task](../assets/processes/windows-end-task.png)

**Lesson for user support:** *End task* is the last resort, not the first step. Before killing an application that has stopped responding, ask the user whether there is unsaved work, and give the app a moment to recover.

Command-line equivalents (reference, not used in the lab): `Get-Process | Sort-Object WorkingSet64 -Descending | Select-Object -First 5` and `Stop-Process -Name notepad`.
