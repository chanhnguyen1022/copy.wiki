<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
	pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>AJAX based CRUD operations using jTable in Servlet and
	JSP</title>
<!-- Include one of jTable styles. -->
<link href="jtable.css" rel="stylesheet" type="text/css" />
<link href="jquery-ui-1.10.3.custom.css" rel="stylesheet"
	type="text/css" />
<!-- Include jTable script file. -->
<script src="jquery-1.8.2.js" type="text/javascript"></script>
<script src="jquery-ui-1.10.3.custom.js" type="text/javascript"></script>
<script src="jquery.jtable.js" type="text/javascript"></script>
<script type="text/javascript">
    $(document).ready(function () {
        $('#PersonTableContainer').jtable({
            title: '',
            actions: {
                listAction: 'CRUDController?action=list',
                createAction:'CRUDController?action=create',
                updateAction: 'CRUDController?action=update',
                deleteAction: 'CRUDController?action=delete'
            },
            fields: {
                userid: {
                	title:'Customer_Id',
                    key: true,
                    list: true,
                    create:true
                },
                customerName: {
                    title: 'Customer Name',
                    width: '30%',
                    edit:false
                },
                sex: {
                    title: 'Sex',
                    width: '10%',
                    edit:true
                },
                birthDay: {
                    title: 'BirthDay',
                    width: '20%',
                    edit: true
                },
                address: {
                    title: 'Address',
                    width: '40%',
                    edit:true
                }
            }
        });
        $('#PersonTableContainer').jtable('load');
    });
</script>
</head>
<body>
	<div
		style="width: 60%; margin-right: 20%; margin-left: 20%; text-align: center;">
		<h1 align="left" style="color: red;">Training</h1>
		<hr>
		<div id="center">
			<h3 align="left"">Login > Search Customer</h3>
			<div id="1">
				<table align="left">
					<tr>
						<td align="left"><h4>Wellcome</h4></td>
						<td align="right"><a href="login.jsp">Logout</a></td>
					</tr>
				</table>
			</div>
			<br> <br>
			<p style="border-top: 30px solid; color: blue; width: 100%;"></p>
			<div id="block-buttonPage" align="left">
				<table>
					<tr>
						<td><input type="button" value="<<"></td>
						<td><input type="button" value="<"></td>
						<td>Privous</td>

						<td>Next</td>
						<td><input type="button" value=">"></td>
						<td><input type="button" value=">>"></td>

					</tr>
				</table>
			</div>

			<div id="block-search"
				style="background-color: #F3F781; padding: 1%;">
				<table align="center">
					<tr>
						<td style="size: 20%;">Customer Name</td>
						<td><input type="text""></td>
						<td style="size: 15%;">Sex:</td>
						<td><select style="">
								<option value="Male">Male</option>
								<option value="Female">Female</option>
						</select></td>
						<td style="size: 15%;">BrithDay:</td>
						<td><input type="text"></td>
						<td style="padding: 1%;"></td>
						<td><input type="text""></td>
						<td><input type="button" value="Search"></td>

					</tr>
				</table>
			</div>
			<div id="PersonTableContainer"></div>
			<div id="block_button" style="padding: 2%;">
				<table>
					<td><input type="button" value="Add New"></td>
					<td><input type="button" value="Delete""></td>
				</table>
			</div>
			<div id="footer">
				<hr>
				<label>Copy right@ 2000-2008 FUJINET, All Rights Reserved.</label>
			</div>

		</div>
</body>
</html>