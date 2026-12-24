# Roles

[← Back to the overview](../README.md)

Each role has its own pages, wording and data. The API applies the user's access before the assistant sees anything.

| Role | Main question | What the assistant helps with |
|---|---|---|
| **Operations Manager** | How are we performing, and what should change? | Reports, estimated revenue, site and vendor comparison, day planning |
| **Operations Employee** | What needs attention first? | Open incidents, shared outages, shift handover |
| **Maintenance Engineer** | Why is this failing, and what do I check? | Diagnosis, vendor documents, past cases, prepared commands |
| **Client** | Are my chargers working? | Availability, sessions and energy at their own sites, in plain language |

| Access | Manager | Employee | Engineer | Client |
|---|---|---|---|---|
| Sites | All | All | All | Own sites |
| Fault codes and charger events | Yes | Yes | Yes | No |
| Work orders | All | All | Own | Status only |
| Estimated revenue | Yes | No | No | No |
| Confirm a soft reset | Yes | Yes | Yes | No |
| Confirm a hard reset | Yes | No | No | No |

## Operations Manager

![The Operations Manager's view](../media/screenshots/role-manager.png)

## Operations Employee

![The Operations Employee's view](../media/screenshots/role-employee.png)

## Maintenance Engineer

![The Maintenance Engineer's view](../media/screenshots/role-engineer.png)

## Client

![The client's view of their own sites](../media/screenshots/role-client.png)

## Monitor boards

Full-screen boards show the same data on a wall screen or in the field.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="../media/screenshots/monitor-manager.png"><img src="../media/screenshots/monitor-manager.png" width="100%" alt="Manager board: Network performance at a glance"></a><br>
      <b>Manager board</b><br>Network performance at a glance
    </td>
    <td width="50%" valign="top">
      <a href="../media/screenshots/monitor-field.png"><img src="../media/screenshots/monitor-field.png" width="100%" alt="Field board: Jobs and chargers in the field"></a><br>
      <b>Field board</b><br>Jobs and chargers in the field
    </td>
  </tr>
</table>

[← Back to the overview](../README.md)
