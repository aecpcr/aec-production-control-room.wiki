# Document Information
<table>
<thead>
<tr>
<th>Document Name:</th> <td>Technical Design Document - Mace/IUK AEC Project Control Room</td></tr>
<tr>
<th>File Name:</th> <td>Technical Design – AEC Control Room.docx</td>
</tr>
<tr>
<th>Version:</th> <td>0.3</td>
</tr>
<tr>
<th>Status:</th> <td>In Progress</td>
</tr>
<tr>
<th>Date Issued:</th> 
</tr>
<tr>
<th>Authors:</th> <td>Luke Allen, James Connolly, Manikandan Periasamy & Alex Beaumont</td>
</tr>
<tr>
<th>Reviewed By:</th> <td>See the Distribution List</td>
</tr>
<tr>
<th>Authorised By:</th> <td>See Approval List</td>
</tr>
</table>

# Published Release History
Version	Date	Author	Approved By	Reason for Change
0.3	01/05/2020	Luke Allen		
0.4	03/06/2020	Luke Allen		
				

# Contents
<h2>
<h3><a href="#Document Introduction">1	Document Introduction	5</a><p>
<a href="#Project overview">1.1	Project overview	5</a> <p>
<a href="#Solutions Architecture"> 1.2	Solutions Architecture	6</a></p>
<p><a href="#Document Purpose">1.3	Document Purpose	7 </a> <p></h3>
</h2>
<h3><a href="#Related Documentation">2 Related Documentation 8</a> <p></h3>

<h3><a href="#Solution Design">3 Solution Design 9</a><p>
<p>
<a href="#Assumptions">3.1	Assumptions	9 </a> <p>
<a href="#Dependencies">3.2	Dependencies	9 </a> <p>
<a href="#Considerations outside the scope of the project">3.3	Considerations outside the scope of the project	10 </a> <p></h3>

<h4><a href="#Logical Application Flows">3.4 Logical Application Flows 11</a> <p></h4>
<p>
<a href="#eviFile - Current State">3.4.1	eviFile - Current State	11 </a> <p></h3>
<h4><a href="#">3.5	Composite Design	11</a> <p>
<a href="#">3.5.1	Communication Protocols	11</a> <p>
<a href="#">3.5.2	3D Repo Systems	12</a> <p>
<a href="#">3.5.3	Mission Room Systems	12</a> <p>
<a href="#">3.5.4	eviFile Systems	12</a> <p>
<a href="#">3.5.5	Frequency and duration	14</a> <p></h4>
<h4><a href="#">3.6	Data Architecture	15</a> <p>
<a href="#">3.6.1	Data Stores	15</a> <p>
<a href="#">3.6.2	Data Quality	15</a> <p>
<a href="#">3.6.3	Information Classification	15</a> <p>
<a href="#">3.6.4	Database naming conventions	15</a> <p>
<a href="#">3.6.5	Data lifecycle	16</a> <p>
<a href="#">3.6.6	Data locations	16</a> <p></h4>
<h4><a href="#">3.7	Key User Stories	16</a> <p></h4>

<h3><a href="#">4	The end to end PPC Process (As-is)	22</a> <p></h3>

<h3><a href="#">5	Security and Access Control	23</a> <p>
<a href="#">5.1	Interface Security	23</a> <p>
<a href="#">5.2	Authentication	23</a> <p>
<a href="#">5.3	Audits, Logs and Monitoring	23</a> <p>
<a href="#">5.4	Access Control	23</a> <p></h3>
<h3><a href="#">6	Build and Deployment	24</a> <p>
<a href="#">6.1.1	Phase 1 – Requirements Discovery	24</a> <p>
<a href="#">6.1.2	Phase 2 – Strategic Prototyping	24</a> <p>
<a href="#">6.1.3	Phase 3 – Blueprinting	25</a> <p>
<a href="#">6.1.4	Phase 4 – Development	26</a> <p>
<a href="#">6.1.5	Phase 5 – Support, Training, and Expansion	29</a> <p></h3>
<a href="#"></a> <p>