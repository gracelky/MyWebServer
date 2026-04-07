COMP 2322 Computer Networking - Project 1
Multi-thread Web Server

Student Name: Leung Ka Yu
Student ID: 24074007D

==========================================
How to Run the Server
==========================================
1. Open terminal
2. cd /Users/gracelky/Desktop/MyWebServer
3. python3 web_server.py
4. Server runs at http://127.0.0.1:8080

==========================================
How to Test
==========================================
Browser tests:
- http://127.0.0.1:8080/          (HTML file - 200 OK)
- http://127.0.0.1:8080/test.txt  (Text file - 200 OK)
- http://127.0.0.1:8080/photo.jpg (Image file - 200 OK)
- http://127.0.0.1:8080/test_folder (Directory - 403 Forbidden)
- http://127.0.0.1:8080/abc123    (Missing file - 404 Not Found)

Terminal tests:
- HEAD command: curl -I http://127.0.0.1:8080/
- 304 Not Modified: 
  curl -v -H "If-Modified-Since: [Last-Modified time]" http://127.0.0.1:8080/test.txt

==========================================
Features Implemented
==========================================
- Multi-threaded request handling
- GET and HEAD methods
- HTTP status codes: 200, 400, 403, 404, 304
- Text and image file support
- Last-Modified and If-Modified-Since headers
- Persistent (keep-alive) and non-persistent (close) connections
- Request logging (server.log)

==========================================
Log File Format
==========================================
client_ip - - [timestamp] "requested_file" status_code

Example:
127.0.0.1 - - [2026-04-07 17:50:08] "/" 200

==========================================
GitHub Repository
==========================================
https://github.com/gracelky/MyWebServer

==========================================
Troubleshooting
==========================================
- Port already in use: Change PORT in web_server.py
- Connection refused: Make sure server is running
- 404 Not Found: Check that files exist in ./www folder
