## Case 2: Clout Defender / CloutHaus (KC7) · 19 Dec 2026

**Scenario:** Phishing and social engineering attack on an influencer. Her overshared personal details made a fake collab email believable, and after the compromise hidden inbox rules rerouted her mail.

**What I learned**
- New operator/trick: joins and shaping output:
| distinct "column"
| project "column1", "column2"
| where "column" in ("value1", "value2")
| join kind=inner ("other table") on "column"

- Investigation idea: e.g. "phishing link domain → PassiveDns for its IP → other attacker domains on that IP"

**Time spent:** ~120 min

**Completion certification:**<img width="840" height="648" alt="image" src="https://github.com/user-attachments/assets/313e235b-e26f-4749-871f-ddbc2d468c81" />
