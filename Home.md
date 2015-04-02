`
<h1>Dijkstra Interface</h1>
<p>(Page under construction)</p>
<h2>Description</h2>
<p>This interface contains class components that, together, allow the computation of the shortest path between them to be determined.</p>
<h2>Interface Components</h2>
<ul>
	<li><b>Attributes</b>
    <table>
  <tbody>
    <tr>
      <th>Accessibility</th>
      <th>Data Type</th>
      <th>Name</th>
      <th>Description</th>
    </tr>
    <tr>
    	<td>public</td>
        <td>long</td>
        <td>NEXT_ID</td>
        <td>Provides an overarching, universal id protocol so that Node class components will be unique.</td>
    </tr>
  </tbody>
</table>
  </li>
	<li><b>Classes</b>
    <table>
  <tbody>
    <tr>
      	<th>Name</th>
        <th>Constructors</th>
      	<th>Attributes</th>
     	 <th>Methods</th>
    </tr>
    <tr>
    	<td>Node</td>
        <td>
        	<p>Node(String)</p>
            <p>Node(String str, Object data)</p>
        </td>
        <td>
        	<p>name</p>
            <p>id</p>
            <p>data</p>
            <p>neighbors</p>
            <p>minDistance</p>
            <p>previous</p>
        </td>
    	<td>
        	<p>getObject()</p>
            <p>updateObject(Object data)</p>
            <p>toString()</p>
            <p>stringNeighbors()</p>
            <p>compareTo(Node nd)</p>
            <p>addNeighbor(Node nd, double weight)</p>
        </td>
    </tr>
  </tbody>
</table>
    </li>
</ul>
`
