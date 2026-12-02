# EX01 Developing a Simple Webserver
## Date:02 December 2026

## AIM: To develop a simple webserver to serve html pages and display the list of protocols in the TCP/IP protocol suite.


## DESIGN STEPS:
### Step 1: 
Create an HTML file.

### Step 2:
Write the heading "TCP/IP Protocol Suite".

### Step 3:
Display the list of TCP/IP protocols.

### Step 4:
Create a Python web server using the HTTP server module.

### Step 5:
Run the server on localhost.

### Step 6:
Open the browser and enter the server address.

### Step 7:
Display the HTML page in the browser.

## PROGRAM:1. HTML Code – index.html

<!DOCTYPE html>
<html>
<head>
    <title>TCP/IP Protocol Suite</title>
</head>
<body>

    <h1>TCP/IP Protocol Suite</h1>

    <h2>List of Protocols</h2>

    <ul>
        <li>HTTP</li>
        <li>HTTPS</li>
        <li>FTP</li>
        <li>SMTP</li>
        <li>TCP</li>
        <li>UDP</li>
        <li>IP</li>
        <li>DNS</li>
        <li>DHCP</li>
    </ul>

</body>
</html>



2. Python Web Server Code – server.py
import http.serverimport socketserverPORT = 8000handler = http.server.SimpleHTTPRequestHandlerwith socketserver.TCPServer(("", PORT), handler) as server:    print("Server running at http://localhost:8000")    server.serve_forever()



PROCEDURE
1. Save both files in the same folder.
2. Open Command Prompt in that folder.
3. Run the command:
python server.py


4. Open Google Chrome.
5. Enter http://localhost:8000/index.html.


## OUTPUT:TCP/IP Protocol Suite
List of Protocols
- HTTP
- HTTPS
- FTP
- SMTP
- TCP
- UDP
- IP
- DNS
- DHCP


## RESULT:
The program for implementing simple webserver is executed successfully.
