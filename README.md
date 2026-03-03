# ServiceNow IT Helpdesk Automation

## Overview
This project demonstrates automated incident routing using ServiceNow Scoped Application and Business Rules.

The system automatically assigns incidents to the IT Support Team when the priority is set to Critical.

---

## Features Implemented
- Created a Scoped Application
- Implemented Business Rule (Before Insert)
- Used GlideRecord API for dynamic group lookup
- Automated assignment based on priority
- Version-controlled XML artifacts via GitHub

---

## 🛠 Technologies Used
- ServiceNow (Zurich Release)
- JavaScript (Server-side scripting)
- GlideRecord API
- Business Rules
- GitHub (Version Control)

---

## Automation Logic

When an Incident is created:

- If Priority = 1 (Critical)
- The system automatically assigns it to "IT Support Team"

### Script Snippet

```javascript
(function executeRule(current, previous) {

    if (current.priority == 1) {

        var grp = new GlideRecord('sys_user_group');
        grp.addQuery('name', 'IT Support Team');
        grp.query();

        if (grp.next()) {
            current.assignment_group = grp.sys_id;
        }
    }

})(current, previous);
