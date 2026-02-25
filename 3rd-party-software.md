# 3rd-party software

hueshelly currently uses the following primary library:

* [github.com/openhue/openhue-go](https://github.com/openhue/openhue-go) (Hue Bridge API client)

Recent change:

* hueshelly was migrated from older Hue helper libraries to `openhue-go`.
* The old `huego` and `go-playground/validator` dependencies are no longer used.

For the full dependency list (including indirect dependencies), see:

* [go.mod](https://github.com/JWThewes/hueshelly/blob/main/go.mod)
* [go.sum](https://github.com/JWThewes/hueshelly/blob/main/go.sum)
