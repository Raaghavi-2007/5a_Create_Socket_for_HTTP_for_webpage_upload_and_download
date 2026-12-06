# 5a_Create_Socket_for_HTTP_for_webpage_upload_and_download
## AIM :
To write a PYTHON program for socket for HTTP for web page upload and download.
## ALGORITHM:
1.Start the program.
<BR>
2.Get the frame size from the user.
<BR>
3.To create the frame based on the user request.
<BR>
4.To send frames to server from the client side.
<BR>
5.If your frames reach the server it will send ACK signal to client otherwise it will send NACK signal to client.
<BR>
6.Stop the program.
<BR>
## PROGRAM:
### Server Program:
```
import socket

s = socket.socket()
s.bind(("localhost", 8081))
s.listen(1)

print("Server running...")

while True:
    c, addr = s.accept()
    request = c.recv(1024).decode()
    print("Request received")

    if "GET" in request:
        f = open("index.html", "r")
        data = f.read()
        f.close()

        response = "HTTP/1.1 200 OK\n\n" + data
        c.send(response.encode())

    elif "POST" in request:
        data = request.split("\n\n")[1]

        f = open("upload.txt", "w")
        f.write(data)
        f.close()

        c.send("HTTP/1.1 200 OK\n\nFile Uploaded".encode())

    c.close()
```
### Client Program:
```
import socket

s = socket.socket()
s.connect(("localhost", 8081))

ch = input("1.Download 2.Upload : ")

if ch == "1":
    req = "GET / HTTP/1.1\nHost: localhost\n\n"
    s.send(req.encode())

    data = s.recv(4096)
    print(data.decode())

else:
    msg = input("Enter data to upload: ")

    req = "POST / HTTP/1.1\nHost: localhost\n\n" + msg
    s.send(req.encode())

    data = s.recv(1024)
    print(data.decode())

s.close()
```
### index.html:
```
<html>
<body>
<h1>Welcome to My Webpage!</h1>
<p>File Downloaded Successfully.</p>
</body>
</html>
```
## OUTPUT:
### index.html:
<img width="1920" height="1080" alt="Screenshot (240)" src="https://github.com/user-attachments/assets/214680f2-377b-4274-a064-ef1ae86711fe" />

### Server Output:
<img width="1920" height="1080" alt="Screenshot (241)" src="https://github.com/user-attachments/assets/7f997959-3238-4492-88b4-efa7fba26d23" />

### Client Output:
<img width="1920" height="1080" alt="Screenshot (242)" src="https://github.com/user-attachments/assets/4ec8aae6-267f-40f4-8842-0b11321024ef" />

## RESULT:
Thus, the socket for HTTP for web page upload and download created and Executed.
