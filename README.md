# Jira Service Management – Queue and SLA Configuration

## Project Overview

In this lab, I configured a custom ticket queue and Service Level Agreements (SLAs) within Jira Service Management to simulate how an IT support team organizes, prioritizes, and monitors incoming support requests.

The objective was to establish a structured ticket management environment where technicians can identify unassigned requests, prioritize incidents based on urgency, and monitor response and resolution deadlines.

This project builds upon my previous [Jira Environment and Portal Setup](https://github.com/joshuagabaldon/Jira-Environment-and-Portal-Setup) lab.

---

## Environments and Technologies Used

- Jira Service Management (Cloud)
- Jira Query Language (JQL)
- IT Service Management (ITSM)
- Service Level Agreements (SLAs)
- Ticket Queue Management

## Lab Objectives

- Create a custom queue for unassigned support tickets.
- Configure JQL filters to organize incoming requests.
- Customize queue columns to display relevant ticket information.
- Establish priority-based response and resolution targets.
- Configure SLA start and stop conditions.
- Validate SLA functionality using simulated support tickets.

---

## Table of Contents

- [1. Custom Ticket Queue Configuration](#1-custom-ticket-queue-configuration)
- [2. Queue Column Customization](#2-queue-column-customization)
- [3. Queue Validation](#3-queue-validation)
- [4. Time to First Response](#4-time-to-first-response)
- [5. Time to Resolution](#5-time-to-resolution)
- [6. SLA Conditions](#6-sla-conditions)
- [7. SLA Monitoring and Validation](#7-sla-monitoring-and-validation)
- [8. Skills Demonstrated](#8-skills-demonstrated)

---

## 1. Custom Ticket Queue Configuration

### Creating an Unassigned Tickets Queue

In a help desk environment, incoming support requests must be monitored to ensure that tickets are acknowledged and assigned to available technicians.

I created a custom queue named **Unassigned Tickets** within the IT Help Desk service space. This queue provides technicians with a centralized view of unresolved requests that have not yet been assigned.

### Configuring Jira Query Language (JQL)

I switched from the basic filtering interface to JQL to establish more specific filtering criteria.

The following query was configured:

```sql
assignee IS EMPTY AND resolution IS EMPTY ORDER BY created ASC
```

### JQL Query Breakdown

| JQL Expression | Purpose |
|---|---|
| `assignee IS EMPTY` | Displays tickets that have no assigned technician. |
| `AND` | Requires both filtering conditions to be satisfied. |
| `resolution IS EMPTY` | Excludes tickets that already have a recorded resolution. |
| `ORDER BY created ASC` | Displays the oldest tickets first. |

The service space automatically limits the queue to the IT Help Desk project.

Sorting tickets by creation date allows technicians to identify requests that have been waiting the longest while reviewing their priority and SLA deadlines.

![Custom Queue and JQL Configuration](screenshots/01-queue-jql.png)

*Figure 1 — Configuring the Unassigned Tickets queue using Jira Query Language.*

> **Real-World Application**
>
> A dedicated unassigned queue helps support teams identify unattended requests, distribute workloads, and reduce the likelihood of tickets being overlooked.

---

## 2. Queue Column Customization

After establishing the filtering criteria, I customized the queue columns to provide technicians with relevant information during ticket triage.

The goal was to allow technicians to evaluate incoming requests without opening each ticket individually.

### Configured Queue Columns

| Column | Purpose |
|---|---|
| Issue Type | Identifies the category of work. |
| Key | Provides a unique ticket identifier. |
| Summary | Displays a brief description of the reported issue. |
| Reporter | Identifies the customer who submitted the request. |
| Assignee | Identifies the technician responsible for the ticket. |
| Status | Displays the current stage of the ticket lifecycle. |
| Created | Indicates when the request was submitted. |
| Priority | Identifies the assigned urgency level. |
| Time to Resolution | Displays the applicable resolution SLA information. |
| Time to First Response | Displays the applicable initial response SLA information. |

![Queue Column Configuration](screenshots/02-queue-columns.png)

*Figure 2 — Customizing queue columns to improve ticket visibility and SLA monitoring.*

> **Real-World Application**
>
> A technician beginning their shift can review incoming requests, identify urgent incidents, and determine which tickets require immediate attention.

---

## 3. Queue Validation

To validate the custom queue, I submitted a simulated support request through the customer portal using the test customer account established in the previous lab.

I then returned to the technician interface and opened the Unassigned Tickets queue.

### Test Ticket Information

| Field | Details |
|---|---|
| Ticket ID | HELP-1 |
| Reporter | Alex Morgan |
| Summary | Unable to access websites on Windows 11 workstation |
| Assignee | Unassigned |
| Status | Waiting for support |

The ticket appeared in the custom queue, confirming that the newly submitted request satisfied the configured filtering criteria.

![Unassigned Ticket Verification](screenshots/03-unassigned-queue.png)

*Figure 3 — Verifying that an incoming customer request appears in the Unassigned Tickets queue.*

### Expected Queue Behavior

- Newly submitted, unresolved tickets without an assignee appear in the queue.
- Once assigned to a technician, a ticket no longer satisfies the unassigned filter.
- Tickets with a recorded resolution are excluded.
- Older requests appear before newer requests.

These filtering rules help maintain an organized incoming support queue.

---

## 4. Time to First Response

### Understanding Service Level Agreements

A Service Level Agreement (SLA) establishes measurable service expectations between an IT support team and its customers.

Within this lab, I configured two primary SLA metrics.

| SLA Metric | Description |
|---|---|
| Time to First Response | Measures how long it takes for a customer to receive an initial qualifying response. |
| Time to Resolution | Measures how long it takes to resolve a reported issue according to the configured conditions. |

### Configuring Priority-Based Response Goals

I accessed the Service Level Agreements configuration within Jira Service Management and configured response targets based on ticket priority.

For the Highest priority level, I configured the following JQL condition:

```sql
priority = Highest
```

A **15-minute response target** was established for these requests.

![Highest Priority Response SLA](screenshots/04-first-response-highest.png)

*Figure 4 — Configuring a 15-minute first-response target for Highest priority requests.*

I continued configuring additional response targets for the remaining priority levels.

![First Response Priority Configuration](screenshots/05-first-response-priorities.png)

*Figure 5 — Establishing response targets for High, Medium, Low, and Lowest priority requests.*

### Configured First-Response Targets

| Priority | Response Target | Example Incident |
|---|---|---|
| 🔴 Highest | 15 Minutes | Organization-wide network outage |
| 🟠 High | 30 Minutes | Department unable to access a critical application |
| 🟡 Medium | 1 Hour | Individual workstation connectivity issue |
| 🔵 Low | 4 Hours | Non-urgent printer assistance |
| ⚪ Lowest | 8 Hours | General IT information request |

**SLA Calendar:** 24/7 Calendar (Default)

The 24/7 calendar allows SLA time to accumulate continuously, including weekends and hours outside a traditional business schedule.

The incident examples illustrate potential priority assignments. In a production environment, priority would be determined by organizational policies, business impact, and urgency.

> **Real-World Application**
>
> If an entire department loses network connectivity, the support team should acknowledge the incident more quickly than a routine request for assistance. Priority-based response targets establish different expectations for these situations.

---

## 5. Time to Resolution

After configuring initial response targets, I established resolution goals to measure how long technicians have to restore service or resolve a reported issue.

Resolution targets were configured separately from first-response targets because acknowledging a request and resolving the underlying problem are two different stages of the support process.

### Highest, High, and Medium Priority Configuration

I configured individual JQL conditions for each priority level and assigned the corresponding resolution target.

```sql
priority = Highest
```

```sql
priority = High
```

```sql
priority = Medium
```

![Resolution Targets](screenshots/06-resolution-highest-to-medium.png)

*Figure 6 — Configuring resolution targets of 2, 4, and 8 hours.*

### Low and Lowest Priority Configuration

I continued configuring resolution goals for less urgent support requests.

```sql
priority = Low
```

```sql
priority = Lowest
```

![Low Priority Resolution Targets](screenshots/07-resolution-low-and-lowest.png)

*Figure 7 — Configuring 24-hour and 48-hour resolution targets.*

### Complete SLA Configuration

| Priority | First Response | Resolution |
|---|---:|---:|
| 🔴 Highest | 15 Minutes | 2 Hours |
| 🟠 High | 30 Minutes | 4 Hours |
| 🟡 Medium | 1 Hour | 8 Hours |
| 🔵 Low | 4 Hours | 24 Hours |
| ⚪ Lowest | 8 Hours | 48 Hours |
| All Remaining Work Items | 1 Hour | 8 Hours |

These targets were established specifically for this simulated help desk environment.

### Example Support Scenario

An employee submits a Medium priority ticket at 9:00 AM reporting that their Windows 11 workstation cannot access websites.

Using the configured SLA targets and assuming no timer pauses:

| Event | Deadline |
|---|---|
| Ticket Submitted | 9:00 AM |
| Initial Response Required | 10:00 AM |
| Resolution Required | 5:00 PM |

If the technician cannot resolve the issue within the established timeframe, escalation may be necessary to involve additional technical resources.

---

## 6. SLA Conditions

SLA conditions determine when Jira begins, pauses, and finishes measuring elapsed time.

I reviewed and configured the conditions responsible for tracking the resolution process.

![SLA Conditions](screenshots/08-sla-conditions.png)

*Figure 8 — Reviewing SLA start, pause, and finish conditions.*

### Configured Timer Conditions

| Condition | Configuration | Function |
|---|---|---|
| Start | Issue Created | Begins measuring time when the request is created. |
| Pause | No condition configured | Allows the timer to continue accumulating time. |
| Finish | Entered Status: Completed | Stops the timer when the specified completion status is reached. |

### Why SLA Conditions Matter

Incorrectly configured conditions can cause inaccurate performance reporting.

For example:

- A timer that starts too late may underestimate the customer's waiting time.
- A timer that continues after ticket completion may produce an unnecessary SLA breach.
- A missing pause condition may allow time to accumulate while a technician is waiting for information from a customer.

In a production environment, additional pause conditions could be configured for statuses such as Waiting for Customer, depending on organizational policies.

---

## 7. SLA Monitoring and Validation

### Monitoring an Active Support Ticket

After configuring the SLA goals, I reviewed the SLA panel within a simulated support ticket to verify that Jira was displaying the applicable response and resolution targets.

![Active SLA Monitoring](screenshots/09-active-sla-timer.png)

*Figure 9 — Monitoring an active resolution timer and a completed first-response target.*

### Observed SLA Information

| Metric | Observed Result |
|---|---|
| First-Response Target | 1 Hour |
| First-Response Status | Met |
| Resolution Target | 8 Hours |
| Remaining Resolution Time | 7 Hours, 53 Minutes |
| Resolution Timer | Active |

The SLA panel displayed a green check mark for the first-response goal while the resolution timer continued counting down.

This demonstrates how the two SLA metrics can be tracked independently.

### Verifying SLA Completion

After the support request was resolved, I reviewed the SLA panel again to verify the final results.

![Resolved SLA Verification](screenshots/10-resolved-sla-results.png)

*Figure 10 — Verifying successful SLA completion following ticket resolution.*

### Final Validation Results

| Validation Check | Result |
|---|---|
| Custom queue received an unassigned ticket | ✅ Passed |
| Priority-based SLA goals configured | ✅ Passed |
| First-response target displayed | ✅ Passed |
| Resolution countdown displayed | ✅ Passed |
| First-response target met on test ticket | ✅ Passed |
| Resolution target met on test ticket | ✅ Passed |

The resolved ticket displayed green check marks for both SLA metrics, with **7 hours and 49 minutes remaining** on the resolution target.

This confirmed that the tested support request was handled within its assigned service targets.

---

## 8. Skills Demonstrated

### Jira Administration

- Custom ticket queue configuration
- Jira Query Language (JQL)
- Queue filtering and sorting
- Queue column customization
- SLA goal configuration
- SLA calendar configuration

### IT Service Management

- Incident prioritization
- Ticket triage
- Service level monitoring
- Response and resolution management
- SLA breach prevention
- Support request validation

### Technical Documentation

- Configuration documentation
- Screenshot-based validation
- Technical process documentation
- Simulated help desk scenarios

---

## Conclusion

In this lab, I configured a custom ticket queue and priority-based Service Level Agreements within Jira Service Management.

I used Jira Query Language to organize incoming requests, established response and resolution targets across five priority levels, and verified SLA tracking through simulated support activity.

This project strengthened my understanding of how IT support teams manage workloads, maintain accountability, prioritize incidents, and measure service performance.

These configurations provide the foundation for ticket lifecycle management, incident resolution, and escalation workflows.

---

## Related Projects

- [Jira Environment and Portal Setup](https://github.com/joshuagabaldon/Jira-Environment-and-Portal-Setup)
- [Active Directory Home Lab](https://github.com/joshuagabaldon/JoshTech-Active-Directory-Lab)
- [Windows 11 Domain Join and Authentication](https://github.com/joshuagabaldon/Windows-11-Domain-Join-Authentication)
