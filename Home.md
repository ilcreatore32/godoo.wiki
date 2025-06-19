# godoo - Go Client for Odoo XML-RPC API

godoo is a robust and type-safe Go client library designed for interacting with Odoo's XML-RPC API. It provides a convenient and idiomatic Go way to perform common Odoo operations such as searching, reading, creating, updating, and deleting records, while also offering flexibility for custom RPC calls.

This library aims to simplify Odoo integration for Go developers by introducing strong typing for Odoo-specific parameters like domains, fields, and record data, minimizing common API interaction errors.

## ✨ Key Features

* Type-Safe Odoo Model Names: Use predefined godoo.Model constants for common Odoo models, enhancing autocompletion and compile-time checks.

* Structured Domain Filters: Construct complex Odoo domain filters using the godoo.Domain type, supporting Odoo's Polish Notation for logical operators (|, &, !).

* Explicit Field Selection: Define fields to retrieve or update using the godoo.Fields type.

* Structured Record Data: Easily declare record data for creation and update operations using the godoo.Data type.

* Comprehensive Options: Pass Odoo-specific context (OdooContext), limits, offsets, and ordering via the godoo.Options struct.

* Context-Aware Operations: Full integration with Go's context.Context for cancellation and timeouts on all RPC calls.

* Error Handling: Provides custom error types for Odoo RPC faults (godoo.OdooRPCError), simplifying error detection and handling.

* Custom RPC Calls: An CallOdoo method allows for direct, flexible interaction with any Odoo model method not covered by standard CRUD operations.

* Concurrent Updates: UpdateMultiple method leverages Go goroutines for efficient concurrent updates of multiple records.

## 🚀 Installation

To integrate godoo into your Go project, use go get:

`go get github.com/ilcreatore32/godoo`

## 📖 Basic Usage

Here's a quick example to get started with godoo, demonstrating a search and read operation using type-safe parameters.

- 1. Set up Environment Variables: Before running your Go application, ensure your Odoo connection details are configured as environment variables (recommended)

```bash
export ODOO_URL="https://your-odoo-instance.com"
export ODOO_DB="your_odoo_database"
export ODOO_USERNAME="your_odoo_user"
export ODOO_PASSWORD="your_odoo_password"
# Optional: Only for development/testing environments (DANGER: DO NOT USE IN PRODUCTION)
export ODOO_SKIP_TLS_VERIFY="true"
```

- 2. Go Code Example

```go
package main

import (
	"context"
	"fmt"
	"log"
	"os"
	"time"

	"github.com/ilcreatore32/godoo"
	"go.uber.org/zap" // Recommended for structured logging
)

func main() {
	// --- Load Odoo connection details ---
	odooURL := os.Getenv("ODOO_URL")
	odooDB := os.Getenv("ODOO_DB")
	odooUsername := os.Getenv("ODOO_USERNAME")
	odooPassword := os.Getenv("ODOO_PASSWORD")
	skipTLSVerify := os.Getenv("ODOO_SKIP_TLS_VERIFY") == "true"

	if odooURL == "" || odooDB == "" || odooUsername == "" || odooPassword == "" {
		log.Fatalf("Error: ODOO_URL, ODOO_DB, ODOO_USERNAME, ODOO_PASSWORD must be set in environment.")
	}

	// --- Configure Logger (using Zap for example) ---
	appLogger, _ := zap.NewDevelopment()
	defer appLogger.Sync() // Flush buffered logs

	// --- Initialize Odoo Client ---
	client, err := godoo.New(
		odooURL, odooDB, odooUsername, odooPassword,
		godoo.WithSkipTLSVerify(skipTLSVerify),
		godoo.WithLoggerEnv(godoo.EnvDevelopment), // Use godoo's logger in dev mode
	)
	if err != nil {
		appLogger.Fatal("Failed to initialize Odoo client", zap.Error(err))
	}

	// --- Create Context with Timeout ---
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
	defer cancel()

	// --- Example: Search for active companies ---
	fmt.Println("--- Searching for Companies ---")
	
	// Define domain using godoo.Domain type
	companyDomain := godoo.Domain{
		[]interface{}{"is_company", "=", true},
		[]interface{}{"active", "=", true},
	}

	companyIDs, err := client.Search(ctx, godoo.ModelResPartner, companyDomain)
	if err != nil {
		appLogger.Error("Error searching for companies", zap.Error(err))
		return
	}
	fmt.Printf("Found %d company IDs: %v\n", len(companyIDs), companyIDs)

	// --- Example: Read details of the first found company ---
	if len(companyIDs) > 0 {
		fmt.Println("\n--- Reading Company Details ---")
		
		// Define fields to retrieve using godoo.Fields type
		companyFields := godoo.Fields{"name", "email", "phone"}
		
		// Define options including Odoo context using godoo.Options and godoo.OdooContext
		readOptions := &godoo.Options{
			Context: godoo.OdooContext{"lang": "en_US"},
		}

		company, err := client.ReadOne(ctx, godoo.ModelResPartner, companyIDs[0], companyFields, readOptions)
		if err != nil {
			appLogger.Error("Error reading company details", zap.Error(err))
			return
		}
		fmt.Printf("Details for company ID %d: Name: %s, Email: %s, Phone: %s\n", 
			companyIDs[0], company["name"], company["email"], company["phone"])
	}

	// --- Example: Create a new partner ---
	fmt.Println("\n--- Creating a New Partner ---")
	newPartnerData := godoo.Data{
		"name":       "Go Client Test Partner",
		"email":      "go.test@example.com",
		"is_company": false,
		"active":     true,
	}
	newPartnerID, err := client.CreateOne(ctx, godoo.ModelResPartner, newPartnerData)
	if err != nil {
		appLogger.Error("Error creating new partner", zap.Error(err))
		return
	}
	fmt.Printf("Successfully created new partner with ID: %d\n", newPartnerID)

	// --- Clean up (delete the created partner) ---
	fmt.Println("\n--- Cleaning up created partner ---")
	deleted, err := client.Delete(ctx, godoo.ModelResPartner, []int64{newPartnerID})
	if err != nil {
		appLogger.Error("Error deleting partner", zap.Error(err))
	} else {
		fmt.Printf("Partner with ID %d deleted successfully: %t\n", newPartnerID, deleted)
	}

	fmt.Println("\nBasic usage example completed.")
}
```