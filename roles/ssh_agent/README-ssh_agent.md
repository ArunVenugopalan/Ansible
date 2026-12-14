# Example playbook

```
cat > site.yml <<'YAML'
- hosts: all
  gather_facts: false
  pre_tasks:
    - name: Unlock SSH key
      ansible.builtin.import_role:
        name: ssh_agent
        tasks_from: unlock.yml
      delegate_to: localhost
      run_once: true

    - name: Gather facts over the agent-backed connection
      ansible.builtin.setup:
        gather_subset: ["!all", "!min", "distribution"]

  roles: []          # your real roles here

  post_tasks:
    - name: Lock
      ansible.builtin.import_role:
        name: ssh_agent
        tasks_from: lock.yml
      delegate_to: localhost
      run_once: true
YAML
```