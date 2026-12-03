Here is a complete SKILL.md with a body added under your frontmatter. It's the simple, no-script version.
markdown
```bash
---
name: vm-deployment-tfvars
description: Create a new tfvars file for a VM in the LXD homelab repo. Use when the user wants to deploy, create or spin up a new VM (for example "I need dev03"), even if they don't mention tfvars.
allowed-tools: Read, Write, Bash
---

## Context
- Files live at terraform/env/ENV/VM_NAME.tfvars, where ENV is dev or prod.
- The Gitea workflows find the VM by this exact filename.
- Defaults: image ubuntu-26.04-vm, os_type ubuntu-vm, network lxdbr0,
  storage_pool default, disk_size 10GiB, cpu_count 2, memory_size 2GiB.
- Never put secrets, vm_name or environment in the file. Those come from
  TF_VAR_* variables and the workflow inputs.

## Steps
1. Ask for the environment (dev or prod) and the VM name. Offer the defaults
   above for the other values, and skip anything the user already gave.
2. Read the existing files in terraform/env/ENV/. If VM_NAME.tfvars exists,
   ask before overwriting.
3. Confirm the values with the user.
4. Write terraform/env/ENV/VM_NAME.tfvars with image, os_type, network,
   storage_pool, disk_size, cpu_count (unquoted number) and memory_size.
5. Tell the user the instance name (ENV-os_type-VM_NAME) and the next steps:
   PR, Terraform Plan, Apply, then Ansible Deploy.

## Pointers
- If the user asks for a non-default image or network, read
  references/lxd-images.md first.
- To validate and write the file with the script instead of by hand, run:
  python scripts/generate_tfvars.py --env dev --vm-name dev03
- If a plan fails on the LXD provider, read the provider docs at
  https://registry.terraform.io/providers/terraform-lxd/lxd/latest/docs

```
Yes. The body is ordinary Markdown with no required syntax. The -, 1. and : characters have no special meaning to Claude. They're only formatting, and they make your steps and pointers easy to read:
1. Numbered lists (1., 2.) for steps in order.
2. Dash bullets for unordered facts or pointer lists.
3. Code blocks for exact commands, like the script call in the tfvars skill.
4. Headings (##) for grouping, if you want them.

The Context section gives facts and the Steps section gives actions. The Pointers section is optional, and you'd include it only if you actually add those files. As written, the references/lxd-images.md pointer would fail until that file exists, so delete the line if you don't have it. I used ENV and VM_NAME placeholders in the body, though angle brackets would also be fine there.

