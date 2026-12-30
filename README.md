# Jira Service Management – Queue and SLA Configuration

## Project Overview

In this lab, I configured a custom ticket queue and Service Level Agreements (SLAs) within Jira Service Management to establish a structured approach to ticket organization, prioritization, and service performance monitoring.

This lab builds upon the [Jira Environment and Portal Setup](https://github.com/joshuagabaldon/Jira-Environment-and-Portal-Setup) project.

---

## Environments and Technologies Used

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original-wordmark.svg" width="50" />

- Jira Service Management (Cloud)
- Jira Query Language (JQL)
- IT Service Management (ITSM)
- Service Level Agreements (SLAs)

## Lab Objectives

- Create a custom queue for unassigned support tickets.
- Configure JQL filtering and sorting criteria.
- Customize queue columns for ticket visibility.
- Establish priority-based response and resolution targets.
- Configure SLA timer conditions.
- Validate SLA functionality through simulated support requests.

---

## 1. Custom Ticket Queue Configuration

I created a custom queue named **Unassigned Tickets** within the IT Help Desk service space to centralize incoming requests that have not yet been assigned to a technician.

Using Jira Query Language (JQL), I configured the following filtering criteria:

```sql
assignee IS EMPTY AND resolution IS EMPTY ORDER BY created ASC
```

| JQL Expression | Function |
|---|---|
| `assignee IS EMPTY` | Displays tickets without an assigned technician. |
| `resolution IS EMPTY` | Excludes tickets with a recorded resolution. |
| `ORDER BY created ASC` | Displays the oldest tickets first. |

This configuration helps technicians identify unattended requests and manage incoming workloads.

![Custom Queue Configuration](screenshots/01-queue-jql.png)

*Figure 1 — Creating the Unassigned Tickets queue using JQL.*

---

## 2. Queue Column Customization

I customized the queue columns to provide technicians with relevant information during ticket triage.

The configured columns included:

| Category | Columns |
|---|---|
| Ticket Identification | Issue Type, Key, Summary |
| User Information | Reporter, Assignee |
| Ticket Management | Status, Created, Priority |
| SLA Monitoring | Time to Resolution, Time to First Response |

Adding SLA and priority columns allows technicians to review service deadlines directly from the queue.

![Queue Columns](screenshots/02-queue-columns.png)

*Figure 2 — Configuring ticket visibility and SLA monitoring columns.*

---

## 3. Queue Validation

To verify the custom queue, I submitted a support request through the customer portal using a separate test account.

I accessed the technician interface and confirmed that the incoming request appeared in the Unassigned Tickets queue.

| Ticket Information | Details |
|---|---|
| Ticket ID | HELP-1 |
| Reporter | Alex Morgan |
| Summary | Unable to access websites on Windows 11 workstation |
| Assignee | Unassigned |
| Status | Waiting for support |

![Queue Validation](screenshots/03-unassigned-queue.png)

*Figure 3 — Successfully receiving an unassigned customer request.*

---

## 4. SLA Configuration — Time to First Response

I configured priority-based SLA goals to establish expected response times for incoming support requests.

Within the Service Level Agreements settings, I configured the **Time to First Response** metric using individual JQL conditions for each priority level.

The following condition was used for the Highest priority:

```sql
priority = Highest
```

I assigned a 15-minute response target using the default 24/7 calendar.

![Highest Priority SLA](screenshots/04-first-response-highest.png)

*Figure 4 — Configuring the Highest priority first-response target.*

I continued configuring response targets for the remaining priority levels.

![Response Priorities](screenshots/05-first-response-priorities.png)

*Figure 5 — Configuring additional priority-based response targets.*

---

## 5. SLA Configuration — Time to Resolution

I configured the **Time to Resolution** metric to establish deadlines for resolving support requests based on their assigned priority.

Separate resolution targets were established to account for differences in incident urgency and operational impact.

![Resolution Targets](screenshots/06-resolution-highest-to-medium.png)

*Figure 6 — Configuring Highest, High, and Medium resolution targets.*

![Additional Resolution Targets](screenshots/07-resolution-low-and-lowest.png)

*Figure 7 — Configuring Low and Lowest resolution targets.*

### Configured SLA Targets

| Priority | First Response | Resolution |
|---|---:|---:|
| 🔴 Highest | 15 Minutes | 2 Hours |
| 🟠 High | 30 Minutes | 4 Hours |
| 🟡 Medium | 1 Hour | 8 Hours |
| 🔵 Low | 4 Hours | 24 Hours |
| ⚪ Lowest | 8 Hours | 48 Hours |
| All Remaining Work Items | 1 Hour | 8 Hours |

**Calendar:** 24/7 Calendar (Default)

These service targets were established specifically for the simulated IT help desk environment.

---

## 6. SLA Timer Conditions

I reviewed and configured the conditions that determine when Jira begins and finishes measuring elapsed service time.

| Condition | Configuration |
|---|---|
| Start Counting | Issue Created |
| Pause Counting | No condition configured |
| Finish Counting | Entered Status: Completed |

![SLA Conditions](screenshots/08-sla-conditions.png)

*Figure 8 — Configuring SLA start and finish conditions.*

Establishing timer conditions allows Jira to track elapsed service time throughout the ticket lifecycle.

---

## 7. SLA Monitoring and Validation

### Active Ticket Monitoring

I accessed the SLA panel within a support ticket to verify that the configured response and resolution targets were being displayed.

![Active SLA Timer](screenshots/09-active-sla-timer.png)

*Figure 9 — Monitoring an active resolution countdown and completed first-response goal.*

| Metric | Observed Result |
|---|---|
| First-Response Target | 1 Hour |
| First-Response Status | Met |
| Resolution Target | 8 Hours |
| Remaining Resolution Time | 7 Hours, 53 Minutes |
| Resolution Timer | Active |

The first-response goal was successfully met while the resolution countdown remained active.

### Resolution Verification

After resolving the support request, I reviewed the SLA panel to verify the final service performance results.

![Resolved SLA Results](screenshots/10-resolved-sla-results.png)

*Figure 10 — Verifying successful completion of both SLA targets.*

The resolved ticket displayed green check marks for both SLA metrics, with 7 hours and 49 minutes remaining on the resolution target.

---

## Validation Results

| Configuration | Result |
|---|---|
| Custom Ticket Queue | ✅ Verified |
| JQL Filtering | ✅ Incoming ticket displayed |
| Priority-Based SLA Goals | ✅ Configured |
| First-Response Tracking | ✅ Verified |
| Resolution Countdown | ✅ Verified |
| SLA Completion | ✅ Both targets met |

---

## Skills Demonstrated

- Jira Service Management Administration
- Jira Query Language (JQL)
- Custom Queue Configuration
- Ticket Triage and Prioritization
- SLA Configuration and Monitoring
- Service Performance Validation
- Technical Documentation

---

## Conclusion

In this lab, I successfully configured a custom ticket queue and priority-based Service Level Agreements within Jira Service Management. Using JQL, I organized incoming support requests, established response and resolution targets, and validated SLA tracking through simulated support tickets.

This project strengthened my understanding of how IT support teams prioritize incidents, manage workloads, maintain service accountability, and monitor ticket deadlines.

These configurations establish the foundation for ticket lifecycle management, incident resolution, and escalation workflows.

---

## Related Projects

- [Jira Environment and Portal Setup](https://github.com/joshuagabaldon/Jira-Environment-and-Portal-Setup)
- [Active Directory Home Lab](https://github.com/joshuagabaldon/JoshTech-Active-Directory-Lab)
