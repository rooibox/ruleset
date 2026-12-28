# Web-App Targets

One card per management web application on the ISP estate. Each card holds the
**app-specific parameters** only — product, how to read the version, admin URL, default
accounts, admin-only functions to probe in WA-3, and the `scenario_id` it maps to. The
shared methodology (WA-0 … WA-5: version → exposure → auth → access-control/"rogue admin"
→ injection → CVE) lives once in [../webapp-profile.md](../webapp-profile.md).

To add a new web app: copy a card, fill in its parameters, add a row below, and reference
it from the relevant [S5](../s5-server-infrastructure/) scenario. The methodology does not
change.

| Target | Application | scenario_id | Default/weak accounts |
|---|---|---|---|
| [genieacs-acs](genieacs-acs.md) | ACS / TR-069 (GenieACS) | 5.8 | often **no auth** on UI/NBI by default |
| [billing](billing.md) | Billing / CRM admin | 5.6, 5.11 | vendor default admin |
| [customer-portal](customer-portal.md) | Subscriber self-service portal | 5.7 | subscriber accounts (IDOR focus) |
| [zabbix-nms](zabbix-nms.md) | NMS web portal (Zabbix) | 5.9, 5.11 | `Admin/zabbix`, `guest` |
| [netbox-docs](netbox-docs.md) | Network documentation / IPAM (NetBox) | 5.12 | demo `admin/admin` |

> All targets are tested on a **staging/lab copy** with an isolated DB and written scope.
> Product names are representative examples of the app classes ISPs commonly deploy.
