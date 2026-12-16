GOFMT_FILES?=$$(find . -name '*.go')

default: testacc

# Run acceptance tests
testacc:
	TF_ACC=1 go test ./... -v $(TESTARGS) -timeout 120m -count 1

# See https://golangci-lint.run/
lint:
	golangci-lint run

fmt:
	gofmt -w $(GOFMT_FILES)

vet:
	@echo "go vet ."
	@go vet $$(go list ./...) ; if [ $$? -eq 1 ]; then \
		echo ""; \
		echo "Vet found suspicious constructs. Please check the reported constructs"; \
		echo "and fix them if necessary before submitting the code for review."; \
		exit 1; \
	fi

# Generate copywrite headers
generate:
	cd tools; go generate ./...

.PHONY: lint generate fmt vet testacc
