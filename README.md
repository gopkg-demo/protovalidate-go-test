# protovalidate-go-test

Run `go run .` from the repository root to validate a sample transaction with
Protovalidate for Go. The generated Go files are included, so you can run the
example without installing Buf. The sample prints `validation succeeded`.

[demo.proto](proto/api/demo.proto) defines three rules for `Transaction`:

- The ID must be greater than 999.
- The price must start with `$` or `£` and represent a positive amount.
- The delivery time must be later than the purchase time.

To see a validation error, change `Id` in [main.go](main.go) from `1234` to
`999` and run `go run .` again. The validator reports
`id: value must be greater than 999`.
