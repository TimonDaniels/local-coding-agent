# Local coding agent — working plan (2026-12-01)

**Goal:** colleagues get a preconfigured, sandboxed, fully local Claude Code-style agent in minutes. It can't exfiltrate data, irreversibly destroy data, or touch lab infrastructure.

## Decisions
- **Engine:** existing vLLM compose setup on a designated machine.
- **Harness:** open source only. **OpenCode** is the front-runner. Its permissions are a convenience setting, not a security control.
- **Sandbox:** the outer sandbox is the security control. Front-runner: **Docker Sandboxes (`sbx`)**: microVM, runs OpenCode, runs Docker inside the sandbox. A Docker account is acceptable. Fallback: our own VM. Dev Container dropped: running Docker inside it would require mounting the host's Docker socket, which gives root on the laptop.
- **Network:** fully offline to start: deny-all, only the vLLM host allowed. No web search, no package installs → bake common dependencies into the image; add a package mirror later if needed.
- **Host:** meetlaptops (admin rights, mostly Linux); host-OS agnostic where it's cheap.
- **Git:** users commit and push from the host; no credentials in the sandbox.


# Setup

## Install Docker Sandboxes

### 1) Install docker sandboxes
**For ubuntu 24.04 and higher**:

Follow the instructions from the [docker docs](https://docs.docker.com/ai/sandboxes/install/).

**For other distro's**:

Search [github releases](https://github.com/docker/sbx-releases/releases/tag/v0.49.1) for a release that fits your distribution. Afterdownload, install the package. For example, on Fedora:
```bash
sudo dnf install ./DockerSandboxes-linux-amd64-rockylinux8.rpm
```

### 2) Set the secret
```bash
sbx secret set anthropic
```
When using an anthropic API key, as is the case for this test setup.

### 3) Run the sandbox
```bash
cd ~/test-repo
sbx run --clone --name oc-test opencode .
```
- `run`: creates the sandbox and starts the agent.
- `--clone`: the agent works on its own git clone inside the sandbox instead of your folder, and your host repository is mounted at /run/sandbox/source with read-only access. This helps with data-loss prevention. Without it, the folder is "shared, not copied," so the agent's edits appear in your project as it makes them. 
- `--name oc-test`: a fixed name, so the commands below are easy to use.
- `opencode`: which agent to run.
- `.`: the current directory is the workspace. It must be a git repo for --clone.

**Other mounting modes:**
| Mode | What the agent gets | How changes reach your repo |
|---|---|---|
| **Direct** (default) | Your real folder, `.git` included | They're already there: you see edits live, then commit and push from the host |
| **Clone** (`--clone`) | Its own clone inside the sandbox; your repo read-only | You fetch its commits like from a colleague |
| **Host worktree** | A `git worktree` folder you make; files only, no working git | You commit and push from the host |
| **Mountless** | Nothing; the agent clones the repo itself | The agent pushes to GitLab |

There are [many agent harnesses](https://docs.docker.com/ai/sandboxes/agents/) build in Docker sandboxes.