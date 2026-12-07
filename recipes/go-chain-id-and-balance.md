# Go: read the chain id and a balance

Connect `tenzro-sdk-go` to the Tenzro network and read the chain id and an account balance. Go 1.27 or newer.

```bash
go get github.com/tenzro/tenzro-sdk-go
```

```go
package main

import (
	"context"
	"fmt"

	tenzro "github.com/tenzro/tenzro-sdk-go"
)

func main() {
	c := tenzro.NewClient("https://rpc.tenzro.xyz", tenzro.DefaultChainID)
	ctx := context.Background()
	id, _ := c.GetChainId(ctx)
	bal, _ := c.GetBalance(ctx, "0x0000000000000000000000000000000000000001")
	fmt.Println(id, bal)
}
```

## What was verified

Run on 7 Dec 2026 against `https://rpc.tenzro.xyz` from the SDK source: the SDK's live tests and `go run ./examples/basic` print chain id 13380, the balance and the node state.

Source: [tenzro-sdk-go README](https://github.com/tenzro/tenzro-sdk-go#readme).
