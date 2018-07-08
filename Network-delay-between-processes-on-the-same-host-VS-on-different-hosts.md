_(Previously I have asked a question on StackExchange sites: https://networkengineering.stackexchange.com/questions/50591 .  
But it seems the question would be marked as off-topic in any sub-site of StackExchange, thus can't find a single site to put it, so I did a bit testing on my own, and kinda get the answer I would like to know.)_

**About the question**
---
There are 2 processes (A and B) communicate via tcp protocol (with reusable connection pool). Originally they are deployed on 2 machine (MA and MB) respectively.  
If they are put on the same machine, will the communication speed up dramatically?

**Testing - design**  
---

* Create a tcp server, that accept tcp connections, for each connection it will read msg in a loop, and will send a reply for each msg.
* Create a tcp client, that connect to a server, and will send msg in a loop, after send each msg, it will expect a reply.

**Ｓource Code**
---

The tcp server/client is written in golang.

**tcp_server_simple.go:**

	// simple tpc - server,
	// refer: https://coderwall.com/p/wohavg/creating-a-simple-tcp-server-in-go
	package main

	import (
		"flag"
		"fmt"
		"net"
		"os"
	)

	const (
		CONN_HOST = "localhost"
		// CONN_HOST = "192.168.0.145" // MA
		// CONN_HOST = "192.168.0.109" // MB
		CONN_PORT = 3333
		CONN_TYPE = "tcp"
		DUMMY_ACK = "ok"
	)

	// read address from command args,
	func readAddress() string {
		// register flags,
		host := flag.String("h", CONN_HOST, "hostname")
		port := flag.Int("p", CONN_PORT, "port")

		// parse flags,
		flag.Parse()

		return fmt.Sprintf("%s:%d", *host, *port)
	}

	func main() {
		// read address from command line,
		address := readAddress()

		// Listen for incoming connections.
		l, err := net.Listen(CONN_TYPE, address)
		if err != nil {
			fmt.Println("Error listening:", err.Error())
			os.Exit(1)
		}
		// Close the listener when the application closes.
		defer l.Close()
		fmt.Println("Listening on " + address)
		for {
			// Listen for an incoming connection.
			conn, err := l.Accept()
			if err != nil {
				fmt.Println("Error accepting: ", err.Error())
				os.Exit(1)
			}
			// Handle connections in a new goroutine.
			go handleRequest(conn)
		}
	}

	// Handles incoming requests.
	func handleRequest(conn net.Conn) {
		// Make a buffer to hold incoming data.
		buf := make([]byte, 1024)

		counter := 0
		// Read the incoming connection into the buffer.
		for {
			_, err := conn.Read(buf)
			if err != nil {
				// Close the connection when you're done with it.
				conn.Close()
				fmt.Println("Error reading:", err.Error())

				break
			}

			counter++
			fmt.Printf("[%d] msg received:\t%s\n", counter, buf)

			// Send a response back to person contacting us.
			conn.Write([]byte("ok\n"))
		}
	}

**tcp_client_simple.go:**

	// simple tpc - client,
	// refer: https://systembash.com/a-simple-go-tcp-server-and-tcp-client

	package main

	import (
		"bufio"
		"flag"
		"fmt"
		"net"
		"os"
		"time"
	)

	const (
		CONN_HOST = "localhost"
		// CONN_HOST = "192.168.0.145"	// MA
		// CONN_HOST = "192.168.0.109" // MB
		CONN_PORT = 3333
		CONN_TYPE = "tcp"
		DUMMY_MSG = "hello"
		MAX_MSG   = 10000
	)

	// read address from command args,
	func readAddress() string {
		// register flags,
		host := flag.String("h", CONN_HOST, "hostname")
		port := flag.Int("p", CONN_PORT, "port")

		// parse flags,
		flag.Parse()

		return fmt.Sprintf("%s:%d", *host, *port)
	}

	func tcpClient() {
		// read address from command line,
		address := readAddress()

		// connect to this socket
		conn, err := net.Dial(CONN_TYPE, address)
		if err != nil {
			fmt.Println("Error connecting: ", err.Error())
			os.Exit(1)
		}

		counter := 0
		tStart := time.Now().UnixNano()
		for counter < MAX_MSG {
			// send msg,
			fmt.Fprintf(conn, DUMMY_MSG)
			counter++
			fmt.Printf("[%d] msg sent:\t%s\n", counter, DUMMY_MSG)

			// listen for reply
			reply, _ := bufio.NewReader(conn).ReadString('\n')
			fmt.Printf("ack:\t%s\n", reply)
		}

		during := (time.Now().UnixNano() - tStart) / 1000000
		fmt.Printf("msg count: %d, during: %d ms, per req: %f ms\n", MAX_MSG, during, float64(during)/MAX_MSG)

		conn.Close()
	}

	func main() {
		tcpClient()
	}

**How to run:**  
* Run server via `go run tcp_server_simple.go` or `go run tcp_server_simple.go -h 192.168.0.145`, _(host default to `localhost`, could specify the host to listen)_
* Run client via `go run tcp_client_simple.go` or `go run tcp_client_simple.go -h 192.168.0.145`, _(host default to `localhost`, could specify the host to connect)_, it will send a batch of msg in a single connection, in ping-pong mode.
* Then the client will print a summary after a connection is done.

Testing - result
---

**Ｉ got 2 laptops:**
* **MA** is quiet new (4 core, 8 threads),
* **MB** is very very old (2 core),

They are in the same local network.

**Testing result:**
* Measure performance on the same host.
    - **MA** -> **MA**  
      msg count: `10000`, during: `517 ms`, per req: `0.051700 ms`
    - **MB** -> **MB**  
      msg count: `10000`, during: `8307 ms`, per req: `0.830700 ms`
* Measure performance on 2 different host.
    - **MA** -> **MB**  
      msg count: `10000`, during: `29542 ms`, per req: `2.954200 ms`
    - **MB** -> **MA**  
      msg count: `10000`, during: `22895 ms`, per req: `2.289500 ms`

**Tips:**  
* `->` means the direction from client to server, e.g `MA -> MB`, means a client on MA connect to the server on MB)

**Summary:**
* Obviously, when running 2 processes on 2 different host, will get additional delay, about `2.2 ms` for each round of ping/pong msg on my laptops in the local network.

TODO
---
* Read msg batch size from command line.
