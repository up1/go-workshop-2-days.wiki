## Package management with Go
* go get
* [Govendor](https://github.com/kardianos/govendor)
* [Go dep](https://github.com/golang/dep)
* [Glide](https://github.com/Masterminds/glide)
* Go module

### Go get + vendor (1.6+)
```
$go get github.com/gin-gonic/gin
downloaded into folder /src/github.com/gin-gonic/gin

$go test ./...  #Error

```

Solution
1. Create folder `vendor` in /src
2. Copy and cut folder github.com to folder vendor 


