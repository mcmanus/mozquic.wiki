There is an instance of the server running on a VM at mozquic.ducksong.com (v4 only) port 4433 available for public testing. Send mcmanus feedback - please. I hope this is useful.

It should give you a verifiable cert chain on stream 0 for mozquic.ducksong.com . This requires a 3 packet server plaintext flight to give the whole chain - a great opportunity for using multiple packet ack ranges!

It negotiates either ff000005 (-05) or f123f0c5. In general, the latter codepoint will be used for 'whatever we want to test aligned with the client in the github' but ietf-draft codepoints like -05 are meant to line up with the drafts and interop with all clients.

The server should provide alpn information and it uses draft -21 of TLS 1.3 (via NSS).

after handshake not a whole lot happens.. but there is a basic protocol where you can send random data on any non-0 streams.. and when you send the 3 bytes FIN the server will send you a message and then close the stream. It will also then send you a CLOSE for the connection after closing the stream.

Soon I'll change this to a HTTP/0.9 style interaction.

If your client does not send "FIN" the server will PING the client roughly every 30seconds. If it does not receive a valid protected packet in the following ~2 seconds (presumably an ACK to the ping) then it will close the connection.
