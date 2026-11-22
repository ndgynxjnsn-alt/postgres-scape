# Docker Swarm, observed by one Alloy per node

Three Ubuntu 26.04 VMs (Vagrant, libvirt) form a Swarm. Each node runs Grafana Alloy as a single-service
compose project (`node/docker-compose.yml`), started by Ansible. It sends to the central Alloy of this project
(`../graf_zahl`, `https://alloy.org`), tenant `fish`.

| Data | Source in `node/config.alloy` | Which |
|---|---|---|
| Node metrics (CPU, memory, disks, network, ...) | `prometheus.exporter.unix` | every node |
| Traces + RED metrics | `beyla.ebpf` | allowlisted services |
| CPU profiles | `pyroscope.ebpf` | allowlisted services |
| Container logs | `loki.source.docker` | allowlisted services |

## Run

```bash
cd swarm
vagrant up                                   # swarm1 (manager), swarm2, swarm3 on 192.168.61.0/24
# the central Alloy must listen where the VMs can reach it: ../.env CENTRAL_BIND_IP=192.168.61.1
(cd .. && docker compose up -d)
ansible-playbook -i inventory.yml site.yml   # Docker, Swarm, Alloy on every node, demo stack
```

Grafana: http://localhost:3001. `192.168.61.1` only exists while the Swarm network is up (after
`vagrant up`). Without the VMs, set `CENTRAL_BIND_IP=127.0.0.1` again, or Traefik can't start.

## Allowlist

`group_vars/all.yml`, `swarm_service_allowlist`: full Swarm service names (`<stack>_<service>`). Change it and
re-run the playbook. Ansible writes it into each node's `.env` as `SERVICE_ALLOWLIST=demo_web|demo_worker`,
and the Alloy config applies it to every signal:

* **Logs, profiles:** the container label `com.docker.swarm.service.name` (Docker discovery).
* **Beyla:** it can't select processes by container, so it instruments every container process, and the
  allowlist filters its output. Beyla names a process after its container: for a Swarm task
  `<service>.<slot>.<task id>`. The part before the first dot must be allowlisted. Alloy then renames the
  service to the Swarm service name (`service.name`, `job`), so it matches the logs and profiles.

The services themselves need nothing. Data of all other containers doesn't leave the node. Beyla still
instruments them, which costs a little CPU.

## Demo stack (`demo/stack.yml`)

| Service | Allowlisted | Shows |
|---|---|---|
| `demo_web` (nginx) | yes | logs, traces (`GET /`, `GET /missing`), RED metrics |
| `demo_worker` (hashing in a loop) | yes | logs, CPU profiles (nginx is too idle to be sampled) |
| `demo_hidden` (nginx) | no | nothing |
| `demo_load` (calls web + hidden, hashes like the worker) | no | nothing, not even its profiles |

## Why not a global Swarm service

eBPF needs the host PID namespace, and Swarm services can't have it
([moby#25303](https://github.com/moby/moby/issues/25303)). So Ansible runs the same compose project on every
node (`/opt/swarm-alloy`).
