The Adapter is a structure used to store data, designed as an interface in order to be compatible with different implementations (different storage methods).If you want to customize the Adapter, you only need to implement the Adapter interface.

In token-go, the default implementation of the adapter is memory storage.

## Examples

```go
import (
	"fmt"
	tokenGo "github.com/weloe/token-go"
	"log"
	"net/http"
)

var enforcer *tokenGo.Enforcer

func main() {
	var err error
	// use default adapter, the adapter stores data in memory.
	adapter := tokenGo.NewDefaultAdapter()
	enforcer, err = tokenGo.NewEnforcer(adapter)
	// enable logger
	enforcer.EnableLog()
	if err != nil {
		log.Fatal(err)
	}

}
```
