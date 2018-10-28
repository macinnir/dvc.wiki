`dvc` can also be used in Code (e.g. as part of another program) like so. 

```
## Code 
```
import (
    "github.com/macinnir/dvc"
)

func main() {
    d := dvc.DVC{}
    d.Run("path/to/changeset/files", "databaseHost:port", "username", "password")
}
```

```