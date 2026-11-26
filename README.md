# ⚙️ Homelab-as-Code

[![ci](https://github.com/t800lostinhumanity-svg/homelab-as-code/actions/workflows/ci.yml/badge.svg)](https://github.com/t800lostinhumanity-svg/homelab-as-code/actions/workflows/ci.yml) ![Ansible](https://img.shields.io/badge/ansible-core-black) ![License: MIT](https://img.shields.io/badge/license-MIT-green)

**My lab's Linux servers, rebuilt and hardened with one command — then audited automatically.**

Ansible roles that turn a fresh Debian/Ubuntu VM of my [homelab](https://github.com/t800lostinhumanity-svg/homelab-proxmox) into a hardened server, set up the log collector for pfSense with [Log Sentinel](https://github.com/t800lostinhumanity-svg/log-sentinel), and check the result with [Linux Hardening Check](https://github.com/t800lostinhumanity-svg/linux-hardening-check).

> 🇫🇷 Les serveurs Linux de mon lab reconstruits et durcis en une commande, puis audités automatiquement. Version française plus bas.

## Roles

| Role | What it does |
|---|---|
| `common` | updates, base packages, time zone, **automatic security updates**, admin account with SSH key |
| `hardening` | SSH (no root, keys only, 3 tries, `AllowUsers`), kernel parameters (ASLR, redirects, rp_filter…), **nftables firewall with default deny** (SSH only from the management VLAN), fail2ban, auditd, persistent journal, shadow file permissions |
| `log_collector` | rsyslog listener on UDP 514 for pfSense, daily log rotation (30 days), Log Sentinel installed and run **every hour**, critical findings sent to syslog |

Playbooks: `playbooks/site.yml` (apply everything) and `playbooks/verify.yml` (run the hardening audit on every server, fail if the score is below 90).

## Usage

```bash
git clone https://github.com/t800lostinhumanity-svg/homelab-as-code
cd homelab-as-code
cp inventory/hosts.ini.example inventory/hosts.ini   # your servers
# edit playbooks/group_vars/all.yml: admin public key, management network, open ports

ansible-playbook playbooks/site.yml --check --diff   # dry run first
ansible-playbook playbooks/site.yml                  # apply
ansible-playbook playbooks/verify.yml                # audit: score ≥ 90 expected
```

## Safety nets

- The play **refuses to run** while the admin SSH key is still the placeholder, so password login cannot be disabled before a key works.
- `sshd -t` checks the SSH configuration before every reload.
- The firewall file is validated with `nft -c` before it replaces the current one.
- Secrets never go in the repository: use `ansible-vault`.

## Tested

- `ansible-lint` passes with the **production** profile, plus syntax checks.
- The generated nftables ruleset is validated by `nft`.
- **End-to-end in CI**: GitHub Actions applies the roles to its own throwaway Ubuntu runner, then runs `verify.yml` on it.
- Still to do on my side: apply it to my real Proxmox VMs and keep the before/after scores in `docs/`.

## Next

- Terraform with the Proxmox provider to create the VMs themselves
- Windows Server roles (AD DS, DNS, DHCP) with the `microsoft.ad` collection
- Zabbix agent role

---

## 🇫🇷 En français

**Homelab-as-Code** contient les rôles Ansible qui préparent et durcissent les serveurs Linux de mon lab : mises à jour automatiques, SSH par clés uniquement, paramètres du noyau, pare-feu nftables qui bloque tout par défaut, fail2ban, journalisation. Un rôle installe aussi le collecteur de journaux pfSense avec Log Sentinel. Un dernier playbook vérifie le résultat avec Linux Hardening Check. On casse le lab, on relance, tout revient.

**Auteur :** Antoine Ricci — Technicien Systèmes & Réseaux (TSSR) · IA × cybersécurité · [GitHub](https://github.com/t800lostinhumanity-svg) · [LinkedIn](https://www.linkedin.com/in/antoine-ricci-389471452/) · Licence MIT
