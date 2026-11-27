# Producer-Consumer Pizzeria

A small Go demonstration of the producer-consumer pattern. The pizzeria runs a
producer goroutine that creates pizza orders and a consumer loop that processes
their results as they arrive.

## How It Works

- The `Producer` owns a data channel for `PizzaOrder` values and a quit channel
  for shutdown requests.
- `pizzeria` acts as the producer. It creates up to `NumberOfPizzas` orders,
  with a random preparation delay for each pizza.
- `makePizza` randomly succeeds or fails an order.
- `main` acts as the consumer. It receives each result, prints the outcome with
  colored terminal output, and requests producer shutdown after all attempts.
- The producer closes both channels after the consumer sends the quit signal.

The application prints a day summary and a rating based on the number of failed
pizzas.

## Requirements

- Go 1.27 or later
- The `github.com/fatih/color` package (managed by Go modules)

## Run the Project

From this directory:

```bash
go run .
```

Alternatively, build and run a standalone executable:

```bash
go build -o pizzeria .
./pizzeria
```

## Example Behavior

The first part of the output looks similar to:

```text
The Pizzeria is open for business
---------------------------------
Received order #1!
Making pizza #1. It will take 3 seconds...
Pizza order #1 is ready!
Order #1 is out for delivery!
```

About one-third of attempts may fail because of ingredients or staff shortages.
The exact delays, failures, and final summary vary on each run.