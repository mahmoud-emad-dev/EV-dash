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

![The Operations Manager's view](../media/showcase/full/06-role-manager.webp)

## Operations Employee

![The Operations Employee's view](../media/showcase/full/07-role-employee.webp)

## Maintenance Engineer

![The Maintenance Engineer's view](../media/showcase/full/08-role-engineer.webp)

## Client

![The client's view of their own sites](../media/showcase/full/09-role-client.webp)

## Monitor boards

Full-screen boards show the same data on a wall screen or in the field.

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="../media/showcase/gallery/monitor-manager.webp"><img src="../media/showcase/gallery/monitor-manager.webp" width="100%" alt="Manager board: Network performance at a glance"></a><br>
      <b>Manager board</b><br>Network performance at a glance
    </td>
    <td width="50%" valign="top">
      <a href="../media/showcase/gallery/monitor-operations.webp"><img src="../media/showcase/gallery/monitor-operations.webp" width="100%" alt="Operations board: The network map with a brief of what needs attention"></a><br>
      <b>Operations board</b><br>The network map with a brief of what needs attention
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="../media/showcase/gallery/monitor-field.webp"><img src="../media/showcase/gallery/monitor-field.webp" width="100%" alt="Field board: Field jobs, technicians and the map"></a><br>
      <b>Field board</b><br>Field jobs, technicians and the map
    </td>
    <td width="50%" valign="top">
      <a href="../media/showcase/gallery/monitor-client.webp"><img src="../media/showcase/gallery/monitor-client.webp" width="100%" alt="Client board: Service status at the client's own sites"></a><br>
      <b>Client board</b><br>Service status at the client's own sites
    </td>
  </tr>
</table>

[← Back to the overview](../README.md)
