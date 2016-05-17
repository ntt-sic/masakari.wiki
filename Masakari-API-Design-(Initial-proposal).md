

<table>
  <tr>
    <th colspan="3"></th>
    <th>Parameter</th>
    <th>Style</th>
    <th>Type</th>
    <th>Description</th>
  </tr>
  <tr>
    <td colspan="7">Failover Segments</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/segments</td>
    <td>Create a Segment to define failover boundary</td>
    <td>name</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Name of the segment</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>description(Optional)</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Description of the segment</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>recovery_method</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Set the failover method. Available modes are 1. Auto (use nova scheduler to select the host), 2. RH ( use ReservedHost), 3. AutoPrioritize (First use Auto, if fails then use RH), 4. RHPrioritize (First use RH, if fails then use Auto)</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/segments</td>
    <td>List of segments ids.</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/segments/{id}</td>
    <td>Show details for a segments</td>
    <td>id</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>id of the segment</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>/segments/{id}</td>
    <td>Update the segment</td>
    <td>name</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Name of the segment</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>description(Optional)</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Description of the segment</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>recovery_method</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Set the failover method. Available modes are 1. Auto (use nova scheduler to select the host), 2. RH ( use ReservedHost), 3. AutoPrioritize (First use Auto, if fails then use RH), 4. RHPrioritize (First use RH, if fails then use Auto)</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/segments/{id}</td>
    <td>Delete a segment</td>
    <td>id</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>id of the segment</td>
  </tr>
  <tr>
    <td colspan="7">Hosts</td>
  </tr>
  <tr>
    <td>POST</td>
    <td>/hosts</td>
    <td>Add host</td>
    <td>name</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Name of the host</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>type</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>Cluster type</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>controll_attributes</td>
    <td>plain</td>
    <td>xsd:dict</td>
    <td>Atrributes to controll the cluster status of the host. Depend on the cluster type.</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/hosts</td>
    <td>List of hosts ids</td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/hosts/{id}</td>
    <td>Show details for a Host</td>
    <td>id</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>id of the host</td>
  </tr>
  <tr>
    <td>PUT</td>
    <td>/hosts/{id}</td>
    <td>Update host</td>
    <td>reserved</td>
    <td>plain</td>
    <td>xsd:boolean</td>
    <td>Whether the host is a reserved host or not</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>on_maintenance</td>
    <td>plain</td>
    <td>xsd:boolean</td>
    <td>Set host to maintenance mode</td>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td></td>
    <td>failover_segment_id</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>id of the failover segment</td>
  </tr>
  <tr>
    <td>DELETE</td>
    <td>/hosts/{id}</td>
    <td>Delete a Host</td>
    <td>id</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>id of the host</td>
  </tr>
  <tr>
    <td colspan="7">Event History</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/events</td>
    <td>List of notifications</td>
    <td>q</td>
    <td>query</td>
    <td>xsd:list</td>
    <td>Filters the response by one or more arguments.For example: ?q.field=Foo&amp;q.value=my_text.This could be a uuid of a VM, host name, time duration,..etc</td>
  </tr>
  <tr>
    <td>GET</td>
    <td>/events/{notification_id}</td>
    <td>Show details for a notification</td>
    <td>notification_id</td>
    <td>plain</td>
    <td>xsd:string</td>
    <td>ID of the notification</td>
  </tr>
</table>