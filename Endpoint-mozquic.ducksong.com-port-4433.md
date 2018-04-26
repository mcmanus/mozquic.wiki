There is an instance of the server running on a VM at mozquic.ducksong.com (ipv4 only) port 4433 and port 4434 available for public testing. Send mcmanus feedback - please. I hope this is useful.

It should give you a verifiable cert chain on stream 0 for mozquic.ducksong.com . This requires a 3 packet server plaintext flight to give the whole chain - a great opportunity for using multiple packet ack ranges!

It negotiates either ff00000b (-11) or f123f0c5. In general, the latter codepoint will be used for 'whatever we want to test aligned with the client in the github' but ietf-draft codepoints like -11 are meant to line up with the drafts and interop with all clients.

Transport parameters are validated if sent (and are always sent by the server) but it does not yet throw an error if the client does not send them.

The server should provide alpn information (hq-11) and it uses draft -28 of TLS 1.3 (via NSS).

Port 4434 does source address validation via HelloRetryRequest and Server Stateless Retry Packets during the handshake. 4433 does not do that.

Shortly after the handshake is complete the server will send you a 1472 byte packet with a ping frame and some padding. If you ack that, the server will realize it can use a bigger MTU and future packets will reflect that.

The server will reply, HTTP/0.9 style, to requests of the form "GET URI\r\n" (you may or may not also send a quic stream fin at that point). It has responses for /index.html, /main.js, and /main.jpg (213665 bytes long). The server stop after you get to stream id 128, but parallelism below that point is fine. (that's a limitation of the endpoint, not the library).

There is also a basic protocol where you can send random data (other than GET) on any non-0 streams.. and when you send the 3 bytes FIN the server will send you a message and then close the stream. It will also then send you a CLOSE for the connection after closing the stream.

If your client cause a connection close the server will PING the client roughly every 30seconds. If it does not receive a valid protected packet in the following ~2 seconds (presumably an ACK to the ping) then it will close the connection.

It will send you a stateless reset if you send a packet after the CLOSE is complete.

It will honor the client's flow control sent in the transport parameters (if you sent them - if not, it uses large defaults). It will expect you to honor the flow control windows it announces (though its default credits are so large that you won't trip over them accidentally). It also implements stream id flow control, but as this server doesn't initiate any streams you'll need to download the library to play with that.


