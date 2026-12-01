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


# Findings

## sbx allows 31 egress channels
Sbx needs some internet access to build itself. The default policy rules for opencode, when using the deny-all policy looks like this:
```bash
  POLICY                                 SOURCE   APPLIES TO        SUMMARY
  6f219454-8378-472f-9e36-d6495bd2ff99   kit      sandbox:oc-test   network: 31 allow
  default-deny-all                       local    all               network: 1 deny
  local-policy                           local    all               filesystem read: 1 allow; filesystem write: 1 allow
```
This means that docker sandboxes still allows 31 specific rules for building up the kit.  

**Working solution**
Make a prebuild image with only one policy rule to allow anthropic api in this case. 

Ran into this issue:
```

  KITS
    ○ ./local-coding-agent/ — building in builder sandbox sbx-kit-builder…
        registry facade path failed (frontend image docker/sandbox-kit:3 is not in the engine store and no host docker can seed it); falling back to archive delivery
        #0 building with "default" instance using docker driver
        #1 [internal] load build definition from local-coding-agent.yaml
        #1 transferring dockerfile: 809B done
        #1 DONE 0.0s
        #2 resolve image config for docker-image://docker.io/docker/sandbox-kit:3
        #2 DONE 0.7s
        #3 docker-image://docker.io/docker/sandbox-kit:3@sha256:fcd2684c83ae7b17dd4b757d8ff1ab207908453cd457e013c21cc574fd6e20cd
        #3 resolve docker.io/docker/sandbox-kit:3@sha256:fcd2684c83ae7b17dd4b757d8ff1ab207908453cd457e013c21cc574fd6e20cd 0.0s done
        #3 CACHED
        #4 [internal] load kit source local-coding-agent.yaml · sandbox-kit 3.0.0-m.14 (7c8b7cd5)
        #4 transferring dockerfile: 1.01kB done
        #4 DONE 0.0s
        #5 [internal] load .dockerignore
        #5 transferring context: 2B done
        #5 DONE 0.0s
        #6 [internal] load guidance context.md
        #6 transferring context: 105B done
        #6 DONE 0.0s
        #7 [internal] load build definition from local-coding-agent.dockerfile
        #7 transferring dockerfile: 198B done
        #7 DONE 0.0s
        #8 [internal] load metadata for docker.io/docker/sandbox-templates:opencode
        #8 DONE 0.4s
        #9 [1/1] FROM docker.io/docker/sandbox-templates:opencode@sha256:7feb9784bc882dbe014888becb65c23e7fb1d1b24169a68d33660fe44476a0b4
        #9 resolve docker.io/docker/sandbox-templates:opencode@sha256:7feb9784bc882dbe014888becb65c23e7fb1d1b24169a68d33660fe44476a0b4 0.0s done
        #9 CACHED
        #10 [kit] stage guidance /usr/share/sandbox/kit/local-coding-agent/context.md
        #10 CACHED
        #11 [kit] stage sources /usr/share/sandbox/kit/local-coding-agent
        #11 DONE 0.0s
        #12 exporting to oci image format
        #12 exporting layers 0.0s done
        #12 exporting manifest sha256:585ef50d7a91ecc9b909112364840cf1f2d02dc3b5c294556a0e0dcfe0dc6b4f done
        #12 exporting config sha256:313e025463106b6869ff409ad5067bbcecb2267933f2b849293945842199712d done
        #12 sending tarball
        #12 sending tarball 13.6s done
        #12 DONE 13.7s
    ✓ ./local-coding-agent/ — built (21s)
        sbx-kit-src:local-coding-agent-7ef33d38f6df
    ✓ workspace — Git repository at /home/ratta/local-coding-agent

  This kit wants to use these credentials:
    anthropic:  API key sent to api.anthropic.com (stored)

  Approve these credentials?
    1. Approve all
    2. Review each
    3. No   start without them
  Choice [1-3, default 3]: 1


  SANDBOX
    Name:       oc-min
    Agent:      local-coding-agent
    Kit:        ./local-coding-agent/
    Workspace:  ~/local-coding-agent (rw)
    Image:      sbx-kit-src:local-coding-agent-7ef33d38f6df
    CPU:        12
    Memory:     7.8 GiB

  IMAGE
    ✓ image — ready
WARN: credential not sent: no binding authorizes this service


^C
  error: cannot create sandbox: decode create stream: context canceled

ratta@fedora:~$ sbx run --clone --name oc-min ./local-coding-agent/ ./local-coding-agent/

  KITS
    ✓ ./local-coding-agent/ — cached
        sbx-kit-src:local-coding-agent-7ef33d38f6df
    ✓ sandbox oc-min — attaching to the existing sandbox (workspace /home/ratta/local-coding-agent)

  error: cannot start sandbox: start runtime: request failed: 503 Service Unavailable: sandbox network proxy is not initialized; restart the daemon after restoring proxy credentials and network policy
```