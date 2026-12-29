# Development

```sh
go test ./...
go test -race ./...
go vet ./...
go build ./...
```

Local peer tests use loopback ICE. Browser, TURN, NAT traversal, load, and multi-instance checks need
separate infrastructure and should be reported independently.

Use hosted workflow results for CI status. Loopback tests do not establish browser/codec
interoperability, TURN/TLS, NAT reachability, ingress behavior, or representative deployment load.
